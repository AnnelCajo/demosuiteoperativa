Suite Operativa OT & Seguimiento de Pieza

Cómo nació esto
En INRELSA (taller metalmecánico que atiende a la minería) notamos algo que se repite en toda la industria: llega una cotización llena de precios, condiciones y textos largos, y alguien en oficina tiene que volver a tipearla a mano para que el taller sepa qué hacer. Además de perder tiempo y arriesgarse a errores, los costos comerciales terminaban circulando por planta donde no hacen falta.
Armé esta suite para resolver eso de raíz. Es un flujo web ligero que abstrae la parte técnica de una cotización, genera una Orden de Trabajo limpia y permite seguir pieza por pieza hasta imprimir la hoja de ruta.

Dato importante: esta versión pública corre en modo demo con datos ficticios guardados en tu local storage. El caso del cilindro hidráulico HDS 250 es ilustrativo; los datos y conexiones reales de la empresa se quedan en privado.

El problema vs. lo que construí
En vez de depender de excels sueltos o papeles que se pierden entre el área comercial y el taller, dividí el trabajo en cuatro módulos conectados:

- Importación con pipeline visual: pensado para recibir cotizaciones en .pdf, .xls o .xlsx, detectar duplicados y mostrar en 4 pasos cómo se limpia y ordena la información.
- Generador de OT limpia: separa cliente, RUC, contacto y referencia principal, dejando fuera precios e impuestos para que planta solo vea lo técnico. Permite descargar la OT lista en Excel.
- Seguimiento en planta por componente: desglosa el servicio pieza por pieza (en la demo viene cargado el HDS 250 con sus 7 componentes). Cada tarjeta muestra su área técnica (bruñido, cromado duro, maquinado, banco de pruebas), avance por subproceso y  sugiere herramientas específicas en un clic.
- Panel de control e impresión A4: resume KPIs, gráficos por área y estado, buscador en el historial, exportación a .xlsx y vista previa lista para imprimir la Hoja de Ruta en formato A4 (210 × 297 mm).

Qué usé por debajo

- HTML5, CSS3 (variables CSS, diseño responsivo y estética glassmorphism) y JavaScript Vanilla (ES6+).
- Canvas 2D para el fondo interactivo de ingeniería con cilindros hidráulicos, bridas y cotas técnicas en movimiento.
- SheetJS (xlsx) para exportar a Excel, PDF.js para lectura de documentos y Chart.js para los gráficos.
- LocalStorage para simular la persistencia en la demo y GitHub Pages para publicarlo.


