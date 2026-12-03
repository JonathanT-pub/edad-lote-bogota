# Edad de las construcciones · Bogotá

Mapa que colorea cada construcción de Bogotá según su año, con información pública de Catastro Distrital. Retoma el ejercicio que Dominic Royé publicó en 2019 para las ciudades de España y aplica su método a toda Bogotá.

**Ver el mapa:** https://jonathant-pub.github.io/edad-lote-bogota/

![Bogotá: edad de las construcciones](vista-previa.png)

## Cómo funciona

El mapa muestra la ciudad completa y un círculo que se arrastra con el ratón; lo que queda por fuera se atenúa y las cifras del panel se actualizan con lo que cae dentro. También se puede ver toda la ciudad sin círculo. El resultado se descarga como póster en PNG, al estilo de los mapas de Royé, o como tabla por lote en CSV.

El año de cada construcción es la vetustez que registra Catastro en la tabla Predio, unida a las construcciones por el código del lote. Cuando un lote tiene predios con años distintos se usa el más frecuente, aunque también se puede tomar el más antiguo o el más reciente. Las clases siguen el trabajo original: quince cortes por cuantiles y la paleta Spectral de ColorBrewer sobre fondo negro, calculados para toda la ciudad o solo para el círculo. También hay una opción con periodos fijos para comparar zonas.

Los datos de toda la ciudad se descargaron una sola vez de los servicios de Catastro y están en este repositorio, en `datos-indice.json` y los archivos `datos-N.bin`. Por eso el mapa no consulta a Catastro cuando alguien lo abre. Todo el proceso ocurre en el navegador de quien lo usa, sin servidor propio y sin enviar información a terceros.

## Archivos

- `index.html`: el mapa.
- `datos-indice.json`: fecha de preparación, fuentes, totales y lista de archivos de datos.
- `datos-1.bin`, `datos-2.bin`, …: las construcciones con su año, en un formato comprimido propio (coordenadas a 0,25 m).
- `vista-previa.png`: imagen que muestran los buscadores y las redes al compartir el enlace.

Para actualizar los datos se abre la página de preparación en Chrome, se deja correr y se suben los archivos que genera con los mismos nombres.

## Alcance

La vetustez es el año que Catastro tiene registrado para la construcción de cada predio y, en algunos casos, puede reflejar una ampliación o una actualización del registro más que la obra original. El mapa sirve para leer cómo creció la ciudad, más que para fechar con certeza un edificio en particular.

## Fuentes de datos

Unidad Administrativa Especial de Catastro Distrital (UAECD): construcciones y tabla Predio del Mapa de Referencia, publicados como datos abiertos con licencia Creative Commons Atribución 4.0. Los archivos de datos de este repositorio se derivan de esa información y conservan esa atribución.

## Referencias

- Royé, D. (2019, 1 de noviembre). *Visualize urban growth*. https://dominicroye.github.io/blog/visualize-urban-growth
- Brewer, C. A. *ColorBrewer 2.0*, paleta Spectral. https://colorbrewer2.org
- Leaflet 1.9.4 (licencia BSD-2) y tipografía Montserrat.

## Autor

**Jonathan Tagua**  
Ingeniero Catastral y Geodesta (UDFJC) · Magíster en Planeación Urbana y Regional (PUJ)

© 2026 Jonathan Tagua. El código y el diseño del mapa no se pueden copiar, modificar ni redistribuir sin permiso del autor. Los datos de Catastro Distrital mantienen su propia licencia.
