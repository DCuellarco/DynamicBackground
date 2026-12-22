# Materia — generador de fondos

Generador local de fondos de pizarra con iluminación radial y textura procedural. No necesita dependencias ni imágenes externas.

Abre `index.html` en un navegador moderno. Ajusta la iluminación, textura y color; genera variaciones o abre la vista previa en pantalla completa. El CSS copiado incluye la clase `.generated-background`, las variables y los SVG integrados: aplica esa clase a un elemento con dimensiones definidas. Si el navegador bloquea el portapapeles, copia manualmente el código seleccionado en el panel.

Los botones SVG y PNG descargan el fondo sin los rótulos de la vista previa, a 1920 × 1080 píxeles. La exportación PNG requiere que el navegador permita dibujar el SVG en un canvas. El aspecto de los modos de mezcla puede variar entre navegadores y aplicaciones SVG.

El grano utiliza una tesela SVG de 192 × 192 píxeles repetida, en lugar de aplicar el filtro a toda la pantalla. Los controles se actualizan como máximo una vez por fotograma; el rendimiento real depende del navegador y del dispositivo.
