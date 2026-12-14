# Tizli 1.2

Capturá una parte de la pantalla, dibujá encima o grabá una demostración mientras la marcás en vivo. Tizli es una mini app portátil para Windows creada con Codex.

**[Descargar Tizli para Windows x64](https://github.com/bitshift-pixel/Tizli/raw/refs/heads/main/Tizli-1.2-Windows-x64.zip)** · [Guía de uso](Guía.md) · [Código fuente](https://github.com/bitshift-pixel/Tizli/raw/refs/heads/main/Tizli-1.2-fuentes.zip)

![Tizli en acción](editor.png)

## Empezar

1. Descargá el ZIP para Windows y extraelo en una carpeta.
2. Abrí **Tizli.exe**. No requiere instalar la app ni crear una cuenta.
3. Elegí una acción en el menú o usá los atajos globales.

| Atajo | Acción |
| --- | --- |
| Ctrl + Shift + 1 | Capturar un área |
| Ctrl + Shift + 2 | Dibujar en pantalla o volver a interactuar con el escritorio |
| Ctrl + Shift + 3 | Capturar la pantalla completa |
| Ctrl + Shift + 4 | Elegir una zona o el monitor completo para grabar, o detener el video |

También podés fijar capturas sobre otras ventanas, ajustar el tamaño de las anotaciones y ocultar información con el pixelado.

## Requisitos

Windows de 64 bits y .NET Framework 4.8. Para grabar MP4 necesitás [FFmpeg](https://ffmpeg.org/download.html) disponible en el PATH de Windows. No está incluido en el ZIP. Las capturas y las anotaciones funcionan sin FFmpeg.

El ejecutable no tiene firma digital. Windows puede mostrar una advertencia. Podés verificar el SHA-256 de **Tizli.exe** con `Get-FileHash .\Tizli.exe` y compararlo con este valor.

```
42175055865F8808CB04C370CA8BB76DE747E25A8AD1564A90557FF44E336519
```

## Crear tu propia versión

Extraé **Tizli-1.2-fuentes.zip**. Incluye el código C# de la interfaz y las herramientas en `src`, el icono, los scripts de compilación y las pruebas. En Windows PowerShell ejecutá `.\compilar.ps1` desde esa carpeta. Para compilar y correr las pruebas usá `.\compilar.ps1 -Pruebas`.

## Privacidad

Tizli trabaja localmente. La lista de recientes se vacía al salir. Los archivos guardados y el portapapeles de Windows se gestionan por separado. Antes de compartir una grabación, revisá qué ventanas y notificaciones aparecen en ella.
