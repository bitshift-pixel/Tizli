# Tizli 1.2

Abrí **Tizli.exe** con un doble clic. Necesitás Windows de 64 bits con .NET Framework 4.8.

![Inicio de Tizli](inicio.png)

Al pasar el puntero sobre una de las cuatro acciones, se amplía la opción y aparece su ilustración. Al salir, las cuatro vuelven a su tamaño habitual.

## Atajos de inicio

| Atajo | Acción |
| --- | --- |
| Ctrl + Shift + 1 | Capturar un área. Arrastrá y soltá para abrirla en el editor. |
| Ctrl + Shift + 2 | Dibujar sobre el monitor donde está el puntero. Repetí el atajo para interactuar con el escritorio o retomar el dibujo. |
| Ctrl + Shift + 3 | Capturar el monitor donde está el puntero. |
| Ctrl + Shift + 4 | Abrir las opciones de video. Si ya estás grabando, detener y guardar. |

Los atajos están activos mientras Tizli esté abierto. El botón de minimizar oculta la ventana y deja el ícono en la bandeja del sistema, junto al reloj. Para salir por completo, usá la X del inicio o hacé clic derecho en el ícono y elegí **Salir de Tizli**.

### Grabar pantalla

![Elegir el área de grabación](video.png)

1. Presioná **Ctrl + Shift + 4** o seleccioná **Grabar pantalla** en el inicio. Elegí si querés mostrar el puntero en el video.
2. Para grabar una parte, seleccioná **Elegir una zona** y arrastrá sobre el área. El borde rojo marca el encuadre. Para grabar el monitor entero, seleccioná **Pantalla completa**.
3. La cuenta regresiva dura tres segundos. Podés cancelarla con la X antes de empezar.
4. Al comenzar, podés usar el escritorio. Para dibujar sobre el video, seleccioná el lápiz, una flecha, el resaltador u otra herramienta. Volvé al puntero para interactuar con tus ventanas. **Ctrl + Shift + 2** alterna entre el puntero y el dibujo.
5. Usá **Pausa** para preparar el siguiente paso y el triángulo para continuar. La barra se mueve desde los seis puntos del extremo izquierdo.
6. Hacé clic en **Detener** o usá **Ctrl + Shift + 4**. Esperá a que aparezca **Video guardado**. En el inicio podés reproducir el último video o abrir la carpeta.

![Controles durante la grabación](grabando.png)

Los videos se guardan como MP4 con H.264 a 30 fps en la carpeta **Videos\Tizli** de Windows. La grabación incluye lo que se ve en la zona elegida y los trazos que hagas. No incluye audio del sistema ni micrófono. Si querés evitar que aparezcan notificaciones, elegí una zona que no las muestre.

### Capturar

- En el selector, usá la lupa para afinar el punto de inicio. Al arrastrar aparece el tamaño en píxeles.
- Mantené **Ctrl al soltar** para copiar el recorte directamente. **Enter** captura todo el escritorio. **Esc** cancela.
- En el inicio podés elegir una demora de 3, 5 o 10 segundos para preparar un menú. La cuenta regresiva tiene una X para cancelar.
- Activá **Copiar al capturar** en Ajustes si preferís omitir siempre el editor. Recuperá las últimas imágenes en **Recientes**.
- Para editar otra imagen, arrastrala al inicio, usá **Ctrl + O** o pegala con **Ctrl + V**.

### Dibujar encima de una presentación

![Herramientas flotantes](barra.png)

1. Usá **Ctrl + Shift + 2**. La barra se mueve arrastrando los seis puntos de la izquierda.
2. Elegí una herramienta. Con el círculo de color podés elegir tinta y grosor.
3. Para avanzar una diapositiva sin perder las marcas, seleccioná el puntero de la barra. Volvé a elegir el lápiz para seguir dibujando.
4. **B** alterna entre pantalla en vivo, pizarra blanca y pizarra oscura.
5. Usá **Ctrl + C** para copiar o **Ctrl + S** para guardar la pantalla con las anotaciones. La barra queda fuera de la imagen. **Enter** lleva el resultado al editor. **Ctrl + Shift + 1** lo lleva al editor con Recortar seleccionado.

**Esc** termina el dibujo en vivo y descarta los trazos que todavía no copiaste o guardaste. La imagen de fondo se toma al copiar, guardar o pasar al editor. Si necesitás congelar un instante preciso, empezá con una captura.

## Editor

![Ejemplo de anotaciones en Tizli](editor.png)

| Tecla o gesto | Función |
| --- | --- |
| L / H | Lápiz y resaltador. Mantené Shift para una línea recta. |
| A | Flecha. Shift ajusta la dirección en pasos de 45°. |
| R / O | Rectángulo y elipse. Shift iguala los lados. Ctrl rellena la forma. |
| N | Numerar pasos con clics consecutivos. |
| T | Escribir o seleccionar un texto agregado. Enter confirma y Shift + Enter agrega una línea. |
| M / E | Mover una anotación o borrarla. |
| P | Pixelar una zona. Para tapar información sensible, cubrila por completo con un rectángulo sólido y revisá la imagen exportada. |
| X | Recortar. Arrastrá sobre la zona que querés conservar y confirmá con Enter. |
| Ctrl + Z / Ctrl + Y | Deshacer y rehacer. |
| Supr | Limpiar las anotaciones. Se puede deshacer. |
| Rueda / Espacio + arrastrar | Cambiar el zoom y mover la vista. Ctrl + 0 ajusta la vista a la ventana. |
| Ctrl + C / Ctrl + S | Copiar la imagen o guardarla en PNG con su resolución real. |
| Ctrl + F | Fijar o desfijar la imagen. |

### Cambiar el tamaño de letra

Seleccioná **T** y hacé clic sobre un texto que hayas agregado en esta edición. Usá **−** y **+** en la barra o hacé clic en el número de píxeles y mové el deslizador. Podés elegir entre 10 y 180 px. También podés elegir el tamaño antes de escribir.

![Controles de texto](texto.png)

Las letras que ya formaban parte de la captura original o de un PNG guardado son píxeles. Para reemplazarlas, tapalas con un rectángulo relleno y agregá un texto nuevo.

### Desfijar una imagen

Pasá el mouse por encima de la imagen flotante y elegí **Desfijar**, o hacé clic derecho y seleccioná la misma opción. Con el editor original abierto, volvés a él y podés seguir editando las anotaciones. También funciona con doble clic o **Ctrl + F**. Para quitar todas las imágenes flotantes, usá **Ajustes → Desfijar todas las imágenes** o el menú del ícono junto al reloj.

Arrastrá una imagen fijada para moverla y usá la rueda para ajustar su tamaño. **Esc** cierra la ventana flotante.

## Archivos y privacidad

- Tizli trabaja localmente y no requiere una cuenta ni conexión a Internet. Para codificar video usa FFmpeg. Si querés grabar, necesitás tener ffmpeg.exe disponible en el PATH de Windows.
- **Recientes** mantiene hasta cinco imágenes en memoria, con un límite adicional por tamaño. Al salir de la aplicación se vacía. El portapapeles de Windows y los archivos guardados se administran aparte.
- Guardá los resultados que quieras conservar. Al cerrar el editor o confirmar un recorte, las anotaciones quedan integradas en la imagen resultante. Podés deshacer el recorte mientras sigas en esa edición.
- Las preferencias se guardan en %LOCALAPPDATA%\Tizli\settings.txt. Podés desactivar los atajos en Ajustes. La aplicación no se inicia automáticamente con Windows.
- Si creaste el acceso del escritorio, apunta al ejecutable de esta carpeta. Si movés el programa, actualizá el acceso.

El paquete de código fuente incluye la carpeta **src**. Los archivos de desarrollo y las pruebas son opcionales para el uso diario.


