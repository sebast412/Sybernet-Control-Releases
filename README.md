# Sybernet Control para Windows

Este es el canal de descargas de Sybernet Control para cibercafés. El código fuente se mantiene en un repositorio privado. La computadora principal controla el tiempo, las impresiones y la caja. Cada estación de alquiler o de personal usa un agente conectado por la red local.

[Descargar la última versión](https://github.com/sebast412/Sybernet-Control-Releases/releases/latest) · [Guía de instalación](https://github.com/sebast412/Sybernet-Control-Releases/releases/latest/download/LEEME.md) · [Recuperación](https://github.com/sebast412/Sybernet-Control-Releases/releases/latest/download/RECUPERACION.md)

## Actualizar desde 1.7.2 o una versión anterior

1. Finalice sesiones, accesos de personal e impresiones. Concilie las cuentas y cierre el turno de caja. Verifique que el respaldo incluya los datos, la configuración y la identidad del local.
2. En el mostrador, abra una vez **INICIAR-SYBERNET.exe** de la nueva versión y acepte actualizar. Compruebe en Configuración la versión instalada, las tarifas y el historial.
3. En **Configuración → Actualización de las PC**, compruebe que estén preparados los instaladores de 32 y 64 bits. La principal los distribuye por la red local.
4. En **Equipos**, el propietario elige **Autorizar al quedar libre** para cada PC de alquiler y versión. Pruebe primero una PC libre. Compruebe que vuelve a conectarse bloqueada y con el mismo número, y pruebe una sesión antes de continuar.
5. Las PC compatibles de personal se programan automáticamente cuando termina el acceso de trabajo. Las estaciones anteriores a 1.7.0 o sin actualizador remoto requieren una instalación local según su arquitectura.

Desde [1.8.0](https://github.com/sebast412/Sybernet-Control-Releases/releases/tag/v1.8.0), la instalación estándar compatible del mostrador puede descargar las versiones siguientes en segundo plano y aplicarlas con la caja cerrada, sin actividad y tras verificar el respaldo. Mantenga el despliegue supervisado y valide los equipos e impresoras del local.

## Archivos de cada entrega

Abra la sección **Assets** de la versión para elegir el programa. Los archivos de código fuente que genera GitHub no contienen los instaladores.

| Archivo | Uso |
| --- | --- |
| `INICIAR-SYBERNET.exe` | Instalar o actualizar la única computadora del mostrador, Windows de 64 bits. |
| `INSTALAR-EN-ESTA-PC-x64.exe` | Instalar o actualizar el agente de una estación de 64 bits. |
| `INSTALAR-EN-ESTA-PC-x86.exe` | Instalar o actualizar el agente de una estación de 32 bits. |
| `QUITAR-DE-ESTA-PC-x64.exe` y `QUITAR-DE-ESTA-PC-x86.exe` | Retirar el agente de una estación según su arquitectura. |
| `RECUPERAR-SYBERNET.exe` | Exportar o restaurar un respaldo cifrado del mostrador de 64 bits. |
| `LEEME.md`, `RECUPERACION.md` y `VERSION.txt` | Consultar los pasos, las precauciones y el número de versión. |
| `actualizacion.json` | Manifiesto firmado que consultan las aplicaciones para comprobar la actualización. |

## Verificación de las actualizaciones

El manifiesto incluye el nombre, la dirección, el tamaño y la huella SHA-256 de cada uno de los seis ejecutables. El mostrador y los agentes verifican la firma con la clave pública incluida en el programa y comparan la descarga con la información firmada. Una copia incompleta o modificada se rechaza.

Si una actualización falla, conserve el respaldo anterior y revise las instrucciones de recuperación antes de intervenir en los datos del local.
