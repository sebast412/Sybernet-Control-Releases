# Sybernet Control — versiones publicadas

Aquí viven los programas de **Sybernet Control**, un sistema de control de
cybercafé. El código fuente es privado; este repositorio existe solo para que
las instalaciones puedan descargar sus actualizaciones.

## Qué hay en cada versión

| Archivo | Dónde va |
|---|---|
| `INICIAR-SYBERNET.exe` | La computadora del mostrador. Una sola. |
| `INSTALAR-EN-ESTA-PC-x64.exe` | Cada computadora que se quiera controlar. |
| `INSTALAR-EN-ESTA-PC-x86.exe` | Igual, para máquinas de 32 bits. |
| `QUITAR-DE-ESTA-PC-x64.exe` | Para sacar una computadora del sistema. |
| `actualizacion.json` | Lo que el mostrador consulta para saber si hay algo nuevo. |

## Por qué estos archivos pueden ser públicos

Porque lo que hace segura una actualización es la **firma**, no el lugar donde
está guardada.

Cada versión se publica junto a un documento firmado con una clave que nunca
sale de manos de quien publica. Ese documento incluye el hash de cada archivo.
Antes de reemplazarse, el programa comprueba la firma y después comprueba que
lo que descargó coincide con el hash firmado.

Cualquiera puede descargar estos archivos. Nadie puede sustituirlos por otros.

## Instalación

Descargue la versión más reciente desde **Releases**, y abra
`INICIAR-SYBERNET.exe` en la computadora del mostrador. Le va a ofrecer
instalarse; el resto lo explica en pantalla.
