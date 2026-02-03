# Actividad 4: Accesibilidad (A11y) en Mapas y Listas

## Decisiones de diseño

Implementar un listado de los restaurantes cercanos puede ser de gran utilidad para los usuarios ya que no necesitan seleccionar marcador por marcador para ver qué restaurante es, si no que la lista ya muestra toda la información y al hacer clic, te dirige directamente a la ubicación.

* Sidebar: Ubicado a la derecha, con un diseño moderno, translúcido y adaptable. Incluye scroll independiente si la lista crece.

* Sincronización: Se ha creado una función para dibujar el panel y actualizar los elementos cada vez que se añade un nuevo restaurante en el mapa.

* Interactividad: Al hacer clic en cualquier elemento de la lista, el mapa realiza un FlyTo hacia las coordenadas exactas y abre automáticamente el popup del marcador correspondiente.

* Gestión de Datos: Ahora cada marcador se almacena en un objeto para poder abrir los popups desde la lista lateral.

## Prompts de Gemini Canvas

* "Agrega un recuadro flotante en la parte derecha que contenga una lista con todos los restaurantes de la zona. Debe tener el icono del restaurante, el nombre y la descripción. Al momento de darle clic, el mapa tiene que hacer la animación FlyTo para reacomodar la cámara en ese restaurante. Considera que cuando se agregue un nuevo restaurante en el mapa, esta lista se debe actualizar automáticamente.".
