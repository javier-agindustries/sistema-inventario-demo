# Sistema de Inventario y Punto de Venta

![Next.js 15](https://img.shields.io/badge/Next.js_15-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React 19](https://img.shields.io/badge/React_19-149ECA?style=for-the-badge&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS v4](https://img.shields.io/badge/Tailwind_CSS_v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)

Aplicación web de **inventario y punto de venta para microempresas**, diseñada para funcionar **100 % sin internet**. Incluye control de productos y stock, ventas con lector de código de barras, tickets en PDF, reportes en Excel, cortes de caja, usuarios con roles y respaldos automáticos. Se distribuye además como una **carpeta portátil para Windows** que no requiere instalar Node.js ni conexión a internet.

> **Vitrina del proyecto.** El código fuente es privado; este repositorio público muestra las funcionalidades, capturas y detalles técnicos del sistema. Para una demostración o revisión del código, contacta por GitHub.

---

## Capturas de pantalla

<table>
  <tr>
    <td width="50%"><img src="docs/capturas/01-inicio-de-sesion.png" alt="Inicio de sesión" /></td>
    <td width="50%"><img src="docs/capturas/02-inicio.png" alt="Panel de inicio" /></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><em>Inicio de sesión con recuperación de contraseña sin internet y panel de inicio.</em></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/capturas/03-punto-de-venta.png" alt="Punto de venta con carrito" /></td>
    <td width="50%"><img src="docs/capturas/04-cobro-en-efectivo.png" alt="Cobro en efectivo y cálculo de cambio" /></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><em>Punto de venta: carrito con lector de código de barras y cobro en efectivo con cambio.</em></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/capturas/05-productos.png" alt="Catálogo de productos y stock" /></td>
    <td width="50%"><img src="docs/capturas/06-corte-de-caja.png" alt="Corte de caja manual" /></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><em>Catálogo con alertas de stock mínimo y corte de caja manual.</em></td>
  </tr>
</table>

---

## Funcionalidades principales

### Punto de venta
- Lector de código de barras USB: funciona como teclado, agrega el producto y limpia el campo automáticamente.
- Búsqueda por nombre o código, carrito con cantidades, subtotal y validación de stock disponible.
- Pago en efectivo con cálculo de cambio y montos rápidos.
- Alta rápida de productos desde la misma pantalla de venta cuando un código no existe.
- Al cobrar: descuenta stock, registra el movimiento y abre el ticket en PDF.

### Productos e inventario
- Alta, edición, desactivación y eliminación de productos (código de barras, categoría, unidad, precio, costo, stock y stock mínimo).
- Imagen opcional por producto (JPG, PNG, WebP o GIF): se muestra en el punto de venta y en el catálogo, con vista ampliada al hacer clic.
- Generador de códigos EAN-13 y ajustes de stock con entradas/salidas y bitácora de movimientos.
- Alertas y filtros de stock mínimo.

### Corte de caja manual
- El usuario decide cuándo cortar; las ventas en efectivo quedan pendientes hasta el corte.
- Cálculo del efectivo esperado (ventas pendientes + fondo de caja), captura opcional del efectivo contado y nota.
- Diferencias de caja (sobrante/faltante), historial de cortes y consulta por fecha.

### Reportes
- Ticket PDF por venta (formato térmico de 80 mm).
- Reporte PDF del día con totales por método de pago, productos más vendidos y alertas de stock.
- Exportación a Excel (`.xlsx`) con ventas, detalle por ticket y productos vendidos.
- Consulta de ventas por fecha y detalle de cada ticket.

### Usuarios y seguridad
- Roles **Administrador** y **Empleado** con permisos diferenciados.
- Registro de nuevos usuarios desde el inicio de sesión (entran como empleados).
- Restablecimiento de contraseña por el administrador.
- **Recuperación de contraseña sin internet** mediante código de recuperación por usuario (generado y visible solo para el administrador).
- Eliminación de cuentas conservando el historial de ventas y cortes cuando corresponde.

### Respaldos
- Respaldo automático diario en `.zip` con la base de datos completa y las imágenes de productos (se conservan los últimos 30).
- Respaldos manuales y descarga desde la configuración (solo administrador).
- Instructivo de restauración incluido en cada respaldo.

---

## Tecnologías

| Capa | Herramientas |
| --- | --- |
| Frontend | Next.js 15 (App Router), React 19, TypeScript estricto, Tailwind CSS v4, lucide-react |
| Backend | Server Components, Server Actions y API Routes de Next.js |
| Base de datos | SQLite local con `better-sqlite3` (sin servidor ni internet) |
| Documentos | PDF con `pdfkit` y Excel con `exceljs` |
| Seguridad | `bcryptjs` para contraseñas, sesiones en base de datos con cookie `httpOnly`, límite de intentos, autorización por rol y por usuario en el servidor |
| Respaldos | `jszip` y la API de respaldo en caliente de SQLite |
| Distribución | Node.js incluido, ejecutable portable de Windows con icono propio, acceso directo y script de compilación |
| UI/UX | Diseño mobile-first, navegación inferior en móvil, barra lateral en escritorio, estados de carga y error accesibles |

---

## Aspectos técnicos destacados

- **Offline-first real:** todo el sistema corre en la computadora del negocio; no depende de servicios en la nube ni de internet para vender, consultar o respaldar.
- **Consistencia del dinero:** los precios se guardan en centavos y todos los totales, cambios y cortes se calculan en el servidor.
- **Integridad del inventario:** cada venta descuenta stock dentro de una transacción y registra movimientos para auditoría.
- **Seguridad en el servidor:** cada acción y página verifica la sesión y el rol; los empleados no pueden acceder a configuración, reportes generales ni administrar usuarios.
- **Respaldos consistentes:** se usa la API de backup de SQLite para incluir los cambios pendientes del WAL, junto con las imágenes de productos.
- **Despliegue portátil:** compilación optimizada de Next.js, runtime de Node incluido y lanzador nativo de Windows con icono incrustado, listo para copiarse por USB.
- **Interfaz en español**, pensada para usarse desde el celular o una PC sencilla en el mostrador.

---

## Estado del proyecto

Sistema completo y funcional, desarrollado como solución real para una microempresa (Cristalería Dany) y preparado para instalarse en otros negocios.

## Contacto

- GitHub: [@javier-agindustries](https://github.com/javier-agindustries)
- ¿Te interesa una demo o conocer más del sistema? Escríbeme por GitHub.

---

© 2026 Javier Mixtega. Todos los derechos reservados. El código fuente y la lógica del sistema son privados; este repositorio se publica únicamente como muestra del proyecto.
