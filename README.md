# RetentionPro (RappiRetention)

Panel web para **predecir y reducir la fuga de clientes (churn)** de una plataforma de domicilios tipo Rappi. Calcula un puntaje de retención de 0 a 100 para cada cliente a partir de su comportamiento, lo clasifica por nivel de riesgo y explica qué variables lo causan, para que el equipo priorice a quién contactar.

## Qué hace

- **Puntaje de retención (score):** cada cliente suma puntos según 8 variables. Un puntaje bajo significa mayor probabilidad de abandono.
- **Semáforo de riesgo:**
  - Rojo (0 – 33,3): riesgo alto
  - Amarillo (33,4 – 66,6): riesgo medio
  - Verde (66,7 – 100): riesgo bajo
- **Motivo probable de fuga:** se guarda qué variables pesan más en el riesgo de cada cliente (`Prob_Motivo`).
- **Panel general** (`Prin.php`): visión global de la base de clientes y listas de los clientes de mayor y menor riesgo.
- **Detalle** (`Det.php`): panel con información detallada de retención.
- **Reportes** (`Reportes.php`): listado completo de clientes con sus puntajes.
- **Archivos por riesgo:** cada vez que se calcula, se generan `rojo.txt`, `amarillo.txt` y `verde.txt` con los clientes de cada grupo (CSV).

## Cómo se calcula el puntaje

| Variable | Máx. puntos | Lo que mejora el puntaje |
|---|---|---|
| Valor de compras del mes (COP) | 15 | Compras más altas |
| Días de inactividad | 15 | Menos días sin pedir |
| Frecuencia semanal | 10 | Más pedidos por semana |
| Pedidos del mes | 15 | Más pedidos |
| PQR del mes | 10 | Menos quejas o reclamos |
| PQR abierta | 10 | Ninguna abierta |
| Antigüedad (meses) | 15 | Más antigüedad |
| Cancelaciones del mes | 10 | Menos cancelaciones |

Las reglas están en `Logica.php`. Si una variable queda en el tramo malo, se marca como motivo probable de fuga.

## Tecnologías

- PHP con `mysqli` y sesiones
- MySQL / MariaDB (base `rappi_pro`, tabla `clientes_rappipro`, 31 clientes de ejemplo)
- Tailwind CSS (CDN) y tipografía Inter; el sistema de diseño está en `*DESIGN.md`

## Estructura

```
Index.php        Enrutador: login, dashboard, detalle, reportes, logout
Login.php        Pantalla de acceso
Prin.php         Panel general
Det.php          Detalle de retención
Reportes.php     Reportes
Logica.php       Cálculo del puntaje y generación de los .txt
conexion.php     Conexión a MySQL
clientes_rappipro.sql   Estructura y datos de ejemplo
importar_bd.php  Importador de la base
*DESIGN.md       Guía de diseño (colores, tipografía)
*screen.png      Capturas del panel
```

## Cómo ejecutarlo (XAMPP)

1. Inicia Apache y MySQL en XAMPP (el proyecto usa el puerto MySQL **3307**; ajústalo en `conexion.php` si el tuyo es 3306).
2. Copia la carpeta a `htdocs/RappiRetention`.
3. Crea la base `rappi_pro` e importa `clientes_rappipro.sql` desde phpMyAdmin.
4. Abre `http://localhost/RappiRetention/Index.php`.
5. Inicia sesión con el usuario de prueba definido en `Index.php`.

## Estado y limitaciones

- El acceso usa **un solo usuario fijo escrito en el código** (no hay tabla de usuarios).
- Los datos son de ejemplo (correos ficticios, 31 clientes).
- El puntaje es por reglas fijas, no un modelo de aprendizaje automático.
- Las consultas arman el SQL con texto; conviene migrarlas a consultas preparadas.
