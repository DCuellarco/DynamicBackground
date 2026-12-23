# DynamicMateria — generador de fondos

**DynamicMateria** es un generador web interactivo de fondos procedurales. Combina una superficie mineral oscura, iluminación radial y tramas configurables mediante CSS y SVG.

> [!TIP]
> ### 🚀 [¡Prueba DynamicMateria en línea!](https://www.dccompanycorp.com/DynamicBackground/)
>
> Explora el generador directamente en tu navegador, sin instalar nada:
> **https://www.dccompanycorp.com/DynamicBackground/**

![Ejemplo de fondo mineral con trama de triángulos low poly generado con DynamicMateria](./assets/trama-low-poly.png)

*Ejemplo de fondo con una trama low poly.*

## Contenido

- [Características](#características)
- [Inicio rápido](#inicio-rápido)
- [Tramas disponibles](#tramas-disponibles)
- [Galería de tramas](#galería-de-tramas)
- [Controles](#controles)
- [Exportación e integración](#exportación-e-integración)
- [Detalles técnicos](#detalles-técnicos)
- [Compatibilidad](#compatibilidad)

## Características

- **Vista previa en vivo:** ajusta el fondo desde una interfaz oscura con controles organizados en pestañas y adaptada a diferentes pantallas.
- **Iluminación radial:** cambia la posición, difusión e intensidad del foco de luz.
- **Textura mineral:** controla la densidad y opacidad del grano y la visibilidad de los microarañazos.
- **Tramas procedurales:** elige entre figuras geométricas, una red, células, círculos con perspectiva o niebla.
- **Texto opcional:** añade hasta 15 caracteres, arrástralos sobre la vista previa y ajusta su posición, tamaño, color y opacidad.
- **Color:** selecciona un color base oscuro y una temperatura neutra, fría o cálida.
- **Variaciones:** genera nuevas combinaciones de luz, textura y color; también varían los ajustes de la trama seleccionada.
- **Exportación:** copia el CSS o descarga el fondo en SVG o PNG.
- **Sin dependencias:** funciona localmente, sin instalación ni imágenes externas para renderizar el fondo.

## Inicio rápido

1. Descarga o clona este repositorio.
2. Abre [`index.html`](./index.html) en un navegador moderno.
3. Usa las pestañas **Luz**, **Textura** y **Color** para ajustar el fondo.
4. En **Trama**, selecciona una opción y modifica sus controles.
5. Si lo deseas, abre **Texto**, activa **Mostrar texto** y ajusta o arrastra el texto sobre la vista previa.
6. Usa **Copiar CSS**, **SVG** o **PNG** para llevar el resultado a tu proyecto.

El botón de pantalla completa de la vista previa permite examinar el fondo sin el resto de la interfaz. Presiona `Esc` para volver a la vista normal.
En pantallas extremadamente bajas puede aparecer desplazamiento para mantener todos los controles accesibles.

## Tramas disponibles

Solo se muestra una trama a la vez. El grano mineral y los microarañazos se mantienen disponibles con cualquiera de ellas.

| Trama | Descripción | Ajustes específicos |
| --- | --- | --- |
| **Sin trama** | Superficie mineral con iluminación y desgaste. | — |
| **Triángulos low poly** | Polígonos triangulares irregulares. | Tamaño, opacidad y color. |
| **Triángulos regulares** | Composición geométrica de triángulos. | Tamaño, opacidad y color. |
| **Hexágonos** | Mosaico de figuras hexagonales. | Tamaño, opacidad y color. |
| **Red de nodos** | Puntos conectados por líneas. | Separación de nodos, opacidad y color. |
| **Células** | Formas orgánicas con contornos difusos. | Tamaño, opacidad y color. |
| **Círculos 3D** | Arcos elípticos con perspectiva visual. | Escala, opacidad y paleta multicolor o de un solo color. |
| **Niebla** | Neblina suave superpuesta al fondo. | Intensidad y posición vertical. |

El tamaño de las figuras y la separación de nodos son relativos al lienzo. Los círculos 3D son una composición estática; la perspectiva es un efecto visual.

## Galería de tramas

Estos ejemplos muestran las opciones disponibles sobre la textura mineral. Los colores y la intensidad se pueden ajustar en el generador.

| Sin trama | Triángulos low poly |
| --- | --- |
| ![Superficie mineral sin trama](./assets/trama-sin-trama.png) | ![Trama de triángulos low poly](./assets/trama-low-poly.png) |
| **Triángulos regulares** | **Hexágonos** |
| ![Trama de triángulos regulares](./assets/trama-triangulos.png) | ![Trama de hexágonos](./assets/trama-hexagonos.png) |
| **Red de nodos** | **Células** |
| ![Trama de red de nodos](./assets/trama-red.png) | ![Trama de células](./assets/trama-celulas.png) |
| **Círculos 3D** | **Niebla** |
| ![Trama de círculos 3D](./assets/trama-circulos-3d.png) | ![Trama de niebla](./assets/trama-niebla.png) |

## Controles

| Sección | Control | Rango |
| --- | --- | --- |
| Iluminación | Posición horizontal y vertical | 0–100 % |
| Iluminación | Difusión | 0–100 % |
| Iluminación | Intensidad | 10–70 % |
| Textura | Densidad del grano | 0,20–1,00 |
| Textura | Opacidad del grano | 2–25 % |
| Textura | Microarañazos | 0–8 % |
| Trama | Tamaño de figuras o separación de nodos | 40–160 unidades relativas |
| Trama | Escala de círculos 3D | 40–160 % |
| Trama | Opacidad o intensidad de niebla | 0–65 % |
| Trama | Posición vertical de la niebla | 0–100 % |
| Texto | Contenido | Hasta 15 caracteres |
| Texto | Posición horizontal y vertical | 0–100 % |
| Texto | Tamaño | 24–240 px en el lienzo de exportación |
| Texto | Opacidad | 0–100 % |

El selector de color base acepta tonos oscuros, neutros o fríos. El color de la trama se puede elegir independientemente cuando la opción seleccionada lo permite.
El texto se puede utilizar con cualquier trama y también se puede posicionar con los controles, sin necesidad de arrastrarlo. Las posiciones indican el centro del texto; cerca de los bordes puede quedar parcialmente fuera del lienzo. Al activar el texto, el fondo se muestra con la proporción 16:9 de la exportación dentro de la vista previa.

## Exportación e integración

### Copiar CSS

1. Configura el fondo y pulsa **Copiar CSS**.
2. Pega el bloque generado en la hoja de estilos de tu proyecto.
3. Aplica la clase `generated-background` a un elemento con dimensiones definidas:

```html
<div class="generated-background"></div>
```

Por ejemplo, puedes darle altura de pantalla completa:

```css
.generated-background {
  min-height: 100vh;
}
```

El bloque generado incluye un color plano de respaldo, variables CSS y los SVG necesarios incrustados como datos. Variables como `--base-color`, `--light-x`, `--light-y`, `--light-radius`, `--light-opacity`, `--grain-opacity` y `--scratch-opacity` permiten ajustar el resultado. La trama seleccionada y sus parámetros se incorporan al SVG generado.
Si el texto está activado y no está vacío, también se incorpora como SVG al CSS copiado y a las exportaciones. Su tamaño y posición son relativos al lienzo y pueden deformarse si cambia su proporción.

Si el navegador no permite el acceso automático al portapapeles, DynamicMateria abre el panel de código y lo selecciona para que puedas copiarlo manualmente.

### Descargar SVG o PNG

| Formato | Archivo | Resultado |
| --- | --- | --- |
| **SVG** | `materia-fondo.svg` | Fondo vectorial con las capas y la trama seleccionada. |
| **PNG** | `materia-fondo.png` | Imagen rasterizada del fondo. |

Ambos se exportan a **1920 × 1080 píxeles**, sin los rótulos de la interfaz de vista previa y con el texto opcional configurado. El PNG se genera mediante un canvas del navegador.

## Detalles técnicos

- Aplicación autónoma en [`index.html`](./index.html), con estilos y JavaScript incrustados.
- Iluminación y viñeta construidas con gradientes CSS.
- Grano generado con `feTurbulence` y una tesela SVG de **192 × 192 píxeles** repetida.
- Tramas y microarañazos generados mediante SVG, sin imágenes externas de mapa de bits.
- Actualizaciones de los controles agrupadas con `requestAnimationFrame`. El rendimiento real depende del navegador y del dispositivo.
- Las imágenes de este README son capturas de ejemplo; la aplicación no las necesita para funcionar.

## Compatibilidad

DynamicMateria está pensado para navegadores modernos con soporte para gradientes CSS, SVG, canvas y modos de mezcla. La apariencia de los modos de mezcla y filtros puede variar entre navegadores y aplicaciones que abren SVG.

El acceso al portapapeles puede requerir un contexto seguro o permisos del navegador. La exportación PNG requiere que el navegador permita dibujar el SVG generado en un canvas.
