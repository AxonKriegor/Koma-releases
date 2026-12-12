# Koma コマ — versiones

Aquí se publican los instaladores de **Koma**: manga, series, lector y herramientas en una sola aplicación para Windows.

## Instalar

1. Abre la [última versión](https://github.com/AxonKriegor/Koma-releases/releases/latest).
2. En «Assets», descarga `Koma-X.Y.Z-setup.exe` y ejecútalo.

Requisitos: Windows 10 1809 o posterior, de 64 bits. Se instala solo para tu usuario, sin permisos de administrador
(salvo dos opciones que lo piden: el permiso de red de Compartir y, mientras la firma sea la propia de Koma, el menú
de Windows 11).

## Actualizar

Koma busca versiones nuevas al iniciar (una vez al día) y en Ajustes › Acerca de › Actualizaciones. «Descargar e
instalar» baja el instalador desde aquí, comprueba que sea el publicado y que esté firmado por el mismo autor, y lo
instala; tus bibliotecas, ajustes y lo leído no se tocan.

## Firma

Por ahora el instalador y los archivos propios de Koma van firmados con un certificado propio de Koma (`CN=Koma`), no
con uno de una autoridad reconocida por Windows; las bibliotecas de terceros, tal cual las publica su autor.

- Windows puede avisar que no conoce al editor o que el archivo no es habitual.
- En equipos con Control inteligente de aplicaciones (Smart App Control), Windows bloquea el instalador.
- Para comprobar que el archivo es el publicado, compara su SHA-256 (`Get-FileHash Koma-X.Y.Z-setup.exe` en
  PowerShell) con el que GitHub muestra junto al archivo en la página de la versión.

Qué se firma y la privacidad están en [Koma-app](https://github.com/AxonKriegor/Koma-app#firma-y-privacidad).

## Código fuente

[Koma-app](https://github.com/AxonKriegor/Koma-app), con licencia MIT.

Desarrollada por Axon Kriegor.
