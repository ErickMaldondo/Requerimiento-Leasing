# REQ-001 — Mantenedor de Paridades
**Módulo:** Administración  
**Submódulo:** Tasas y Paridades  
**Prioridad:** Alta (el sistema no puede crear cotizaciones sin paridades del día)  
**Asignado a:** Colaborador — primer módulo

---

## 1. Contexto del sistema

Este proyecto es **LSComAI**, un sistema de leasing bancario.  
Stack: Angular 21 + Material (puerto 4200) · NestJS API REST (puerto 3000) · Azure SQL Database.

**Regla de oro de arquitectura:**  
La API es solo un mensajero. **Toda la lógica vive en Stored Procedures (SPs)**.  
El frontend llama a un endpoint HTTP → el endpoint llama al SP → devuelve el resultado.  
Nunca calcules nada en el servicio NestJS ni en el componente Angular.

**Para arrancar el proyecto localmente:**
```bash
# Desde la raíz del repo
npm run dev          # levanta API + frontend juntos
```
Requiere archivo `.env` en la raíz con las credenciales de BD (pídelas al líder del proyecto).

---

## 2. Tabla que se mantiene

`p_valor_paridades` — almacena el valor de cada moneda extranjera para una fecha dada.

Columnas relevantes (no hay IDENTITY, el PK lo genera `sp_nuevo_correlativo`):

| Columna       | Tipo    | Descripción                        |
|---------------|---------|------------------------------------|
| cod_paridad   | INT     | PK, generado por sp_nuevo_correlativo |
| cod_moneda    | TINYINT | 2=UF · 3=EUR · 4=USD               |
| fecha         | DATE    | Fecha de la paridad                |
| valor         | FLOAT   | Valor en pesos chilenos (CLP)      |

**Regla de negocio crítica:** No puede existir más de una paridad para la misma moneda en el mismo día (unicidad cod_moneda + fecha).

Las siglas de moneda viven en `p_monedas` (cod_moneda, sigla). Los códigos válidos para paridades son **2, 3 y 4** (UF, EUR, USD respectivamente).

---

## 3. Qué debes crear

### 3.1 Stored Procedure — `sp_paridades`

Archivo: `db/sp/sp_paridades.sql`

El SP recibe un parámetro `@accion CHAR(1)` y opera según su valor:

| Acción | Descripción |
|--------|-------------|
| `L`    | Listar paridades en un rango de fechas |
| `I`    | Insertar una nueva paridad |
| `U`    | Actualizar el valor de una paridad existente |
| `D`    | Eliminar una paridad |

**Parámetros del SP:**

```sql
CREATE PROCEDURE dbo.sp_paridades
    @accion        CHAR(1),
    @cod_paridad   INT           = NULL,   -- requerido en U y D
    @cod_moneda    TINYINT       = NULL,   -- requerido en I
    @fecha         DATE          = NULL,   -- requerido en I; en L es fecha inicio
    @fecha_hasta   DATE          = NULL,   -- requerido en L
    @valor         FLOAT         = NULL    -- requerido en I y U
```

**Acción L (Listar):**
```sql
SELECT
    vp.cod_paridad,
    vp.cod_moneda,
    m.sigla        AS moneda,
    vp.fecha,
    vp.valor
FROM p_valor_paridades vp
JOIN p_monedas m ON m.cod_moneda = vp.cod_moneda
WHERE vp.fecha BETWEEN @fecha AND @fecha_hasta
  AND vp.cod_moneda IN (2, 3, 4)
ORDER BY vp.fecha DESC, vp.cod_moneda;
```
→ Devuelve el recordset directamente (sin columnas `codigo`/`mensaje`).

**Acción I (Insertar):**
- Verificar que no exista ya `(cod_moneda, fecha)` → si existe: `SELECT -1 AS codigo, 'Ya existe paridad para esa moneda en esa fecha.' AS mensaje; RETURN`
- Generar PK: `EXEC sp_nuevo_correlativo 'p_valor_paridades', @cod_paridad OUTPUT`
- Insertar y retornar `SELECT 0 AS codigo, 'OK' AS mensaje`

**Acción U (Actualizar):**
- UPDATE valor WHERE cod_paridad = @cod_paridad
- Retornar `SELECT 0 AS codigo, 'OK' AS mensaje`

**Acción D (Eliminar):**
- DELETE WHERE cod_paridad = @cod_paridad
- Retornar `SELECT 0 AS codigo, 'OK' AS mensaje`

**Estructura base del SP** (seguir siempre este patrón del proyecto):
```sql
USE lscom;
GO

IF EXISTS (SELECT 1 FROM sys.objects WHERE name = 'sp_paridades' AND type = 'P')
    DROP PROCEDURE dbo.sp_paridades;
GO

CREATE PROCEDURE dbo.sp_paridades
    -- parámetros aquí
AS
BEGIN
    SET NOCOUNT ON;
    BEGIN TRY
        -- lógica según @accion
    END TRY
    BEGIN CATCH
        SELECT -99 AS codigo, 'Error inesperado: ' + ERROR_MESSAGE() AS mensaje;
    END CATCH
END
GO
```

---

### 3.2 API — Módulo `administracion`

Debes crear tres archivos nuevos en `api/src/administracion/` y registrar el módulo.

#### `api/src/administracion/administracion.service.ts`

Sigue exactamente el mismo patrón de `api/src/simulacion/simulacion.service.ts`:  
- `await poolConnect` antes de cada query  
- Reintentos: 3 intentos con 5000ms de espera entre ellos  
- `pool.request()` → `.input(...)` → `.execute('sp_paridades')`

```typescript
// Acción L devuelve recordset (array)
// Acciones I, U, D devuelven recordset[0] como { codigo: number, mensaje: string }
```

Interface de parámetros sugerida:
```typescript
export interface ParidadParams {
  accion:       string;
  cod_paridad?: number;
  cod_moneda?:  number;
  fecha?:       string;   // formato YYYY-MM-DD
  fecha_hasta?: string;
  valor?:       number;
}
```

#### `api/src/administracion/administracion.controller.ts`

Un solo endpoint que maneja todas las acciones:

```typescript
@Post('paridades')
async paridades(@Body() body: ParidadParams) { ... }
```

- Para acción `L`: retorna el array directamente.  
- Para acciones `I`, `U`, `D`: si `codigo !== 0` lanzar `HttpException` con el mensaje y status `BAD_REQUEST`.

Decoradores obligatorios (ver patrón en `simulacion.controller.ts`):
```typescript
@ApiTags('administracion')
@ApiBearerAuth()
@Controller('administracion')
```

#### `api/src/administracion/administracion.module.ts`

```typescript
@Module({
  controllers: [AdministracionController],
  providers: [AdministracionService],
})
export class AdministracionModule {}
```

#### Registrar en `api/src/app.module.ts`

Agregar `AdministracionModule` en el array `imports`, justo después de `SimulacionModule`.

---

### 3.3 Frontend — Componente Angular

#### Ruta nueva en `frontend/src/app/app.routes.ts`

Agregar dentro del bloque `children` de `/shell`:

```typescript
{
  path: 'administracion/paridades',
  loadComponent: () =>
    import('./administracion/paridades/paridades')
      .then(m => m.ParidadesComponent)
},
```

#### Menú en `frontend/src/app/shell/shell.html`

Agregar una sección "Administración" con submenú expandible debajo de "Simulaciones". Usar `MatExpansionModule` o simplemente un item de nivel con `expand_more` que muestre el subítem al hacer clic. El subítem enlaza a `/shell/administracion/paridades`.

Ejemplo de estructura en el `<mat-nav-list>`:

```html
<!-- Sección Administración -->
<mat-expansion-panel class="nav-expansion">
  <mat-expansion-panel-header>
    <mat-icon>settings</mat-icon>
    <span>Administración</span>
  </mat-expansion-panel-header>
  <a mat-list-item routerLink="/shell/administracion/paridades" routerLinkActive="active-link">
    <mat-icon matListItemIcon>currency_exchange</mat-icon>
    <span matListItemTitle>Tasas y Paridades</span>
  </a>
</mat-expansion-panel>
```

Si el panel de expansión da complejidad de estilos, una alternativa más simple es agregar el ítem directamente en el `mat-nav-list` como enlace de primer nivel (sin submenú) y el título podría ser "Paridades".

Importar `MatExpansionModule` en `shell.ts` si lo usas.

#### Componente `frontend/src/app/administracion/paridades/`

Archivos a crear: `paridades.ts`, `paridades.html`, `paridades.scss`

**Comportamiento de la pantalla:**

1. **Filtro de rango de fechas** — dos `mat-datepicker`, "Desde" y "Hasta". Al cargar la pantalla, "Desde" se propone como primer día del mes actual y "Hasta" como hoy.

2. **Botón Buscar** — llama al endpoint `POST /api/administracion/paridades` con `{ accion: 'L', fecha: desde, fecha_hasta: hasta }` y carga la tabla.

3. **Tabla de resultados** — columnas: `#` (correlativo visual), Moneda, Fecha, Valor, Acciones (editar / eliminar).

4. **Edición inline o modal** — al hacer clic en el lápiz de una fila, habilitar edición del campo Valor únicamente (moneda y fecha no se pueden cambiar). Al guardar, llamar con `accion: 'U'`.

5. **Eliminar** — pedir confirmación antes de llamar con `accion: 'D'`. Recargar tabla tras eliminar.

6. **Formulario de agregar** — debajo de la tabla, campos:  
   - Moneda: `mat-select` con las opciones UF, EUR, USD (cargar del endpoint `GET /api/lista-valores?codigo=MONEDAS` que ya existe — solo mostrar cod 2, 3 y 4).  
   - Fecha: `mat-datepicker` — valor inicial = **última fecha del rango seleccionado** (`fecha_hasta`).  
   - Valor: `mat-input` tipo number.  
   - Botón "Guardar" → llama con `accion: 'I'`.

7. Tras insertar exitosamente, limpiar el formulario y recargar la tabla.

**Manejo de errores:** Mostrar el mensaje de error del servidor en un `MatSnackBar` o similar.

**Servicio:** Crear `frontend/src/app/core/administracion.service.ts` con método `paridades(body: ParidadParams)` que llame a `POST /api/administracion/paridades`. Inyectarlo en el componente. Seguir el patrón de `simulacion.service.ts` que ya existe.

---

## 4. Flujo completo verificado

```
Usuario abre "Administración > Tasas y Paridades"
  → Componente Angular carga con rango de fechas propuesto
  → Click Buscar → POST /api/administracion/paridades {accion:'L', fecha, fecha_hasta}
  → Controller NestJS → AdministracionService.paridades()
  → pool.request().execute('sp_paridades') con @accion='L'
  → SP consulta p_valor_paridades JOIN p_monedas
  → Tabla poblada en pantalla

Usuario completa formulario y click Guardar
  → POST /api/administracion/paridades {accion:'I', cod_moneda, fecha, valor}
  → SP valida duplicado → si ok, inserta y retorna {codigo:0, mensaje:'OK'}
  → Tabla se recarga
```

---

## 5. Archivos que debes crear o modificar

| Archivo | Acción |
|---------|--------|
| `db/sp/sp_paridades.sql` | CREAR |
| `api/src/administracion/administracion.service.ts` | CREAR |
| `api/src/administracion/administracion.controller.ts` | CREAR |
| `api/src/administracion/administracion.module.ts` | CREAR |
| `api/src/app.module.ts` | MODIFICAR — agregar AdministracionModule |
| `frontend/src/app/administracion/paridades/paridades.ts` | CREAR |
| `frontend/src/app/administracion/paridades/paridades.html` | CREAR |
| `frontend/src/app/administracion/paridades/paridades.scss` | CREAR |
| `frontend/src/app/core/administracion.service.ts` | CREAR |
| `frontend/src/app/app.routes.ts` | MODIFICAR — agregar ruta |
| `frontend/src/app/shell/shell.html` | MODIFICAR — agregar menú |
| `frontend/src/app/shell/shell.ts` | MODIFICAR — importar MatExpansionModule si lo usas |

---

## 6. Referencia de patrones del proyecto

- SP de proceso: devuelve `codigo INT` (0=ok, negativo=error) y `mensaje VARCHAR(500)`
- SP de lista: devuelve columnas directamente (sin codigo/mensaje)
- Sin IDENTITY: usar `EXEC sp_nuevo_correlativo 'nombre_tabla', @id OUTPUT`
- Todos los SP: estructura `IF EXISTS DROP + CREATE`, `USE lscom` al inicio
- API: `pool.request()` con 3 reintentos cada 5000ms (la BD se pausa por inactividad)
- Frontend: standalone components, SCSS, Angular Material, proxy `/api` → `http://localhost:3000`
- El JWT del usuario se agrega automáticamente en todas las peticiones por el `AuthInterceptor`

---

## 7. Cómo probar

1. Ejecutar el SP directamente en Azure SQL (pedir acceso al líder):
   ```sql
   EXEC sp_paridades 'L', @fecha='2026-05-01', @fecha_hasta='2026-05-09'
   EXEC sp_paridades 'I', @cod_moneda=2, @fecha='2026-05-09', @valor=37500
   ```

2. Probar el endpoint con Swagger en `http://localhost:3000/api` (disponible en modo dev).

3. Verificar en la pantalla Angular que:
   - La tabla carga al buscar
   - No permite duplicar moneda+fecha (debe mostrar el error del SP)
   - El campo fecha del formulario propone la fecha final del rango

---

*Requerimiento preparado por el líder técnico. Dudas al canal del proyecto.*
