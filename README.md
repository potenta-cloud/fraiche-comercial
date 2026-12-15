# Fraiche · Comercial

Aplicativo web de datos comerciales de Perfumes y Esencias Fraiche Ecuador S.A.S.

- Acceso con usuario y contraseña (se crea la primera vez que se abre).
- Se carga un Excel de ventas (.xlsx, .xls o .csv) y muestra indicadores, ventas por mes, por punto de venta (PVF), vendedor, cliente, producto y categoría, con filtros.
- Calendario de ventas por ciudad: eliges un día o un mes y muestra cuánto vendió cada ciudad, con el detalle de sus puntos de venta: Guayaquil (EC01 + EC02 Malecón), Machala (EC03 + EC05 Sucre), Olmedo (EC10 + EC12 Calle Sexta), Quevedo (EC06), Manta (EC07) y Santo Domingo (EC11). Si hay datos de años anteriores, cada mes se compara con el mismo mes del año anterior.
- Al cargar otro archivo se puede combinar con lo ya cargado (para sumar meses o años anteriores) o reemplazarlo.
- Genera un reporte PDF listo para imprimir.
- Los códigos EC01…EC12 se muestran como el nombre de cada PVF.
- Funciona en computadora y celular, y se puede agregar a la pantalla de inicio.

Los datos se guardan solo en el navegador de cada dispositivo; no se envían a ningún servidor.

Es una página estática: `index.html` y sus imágenes. Se publica con GitHub Pages desde la rama `main`.

Realizado por: Marco Zurita
