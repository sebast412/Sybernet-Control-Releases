# Sybernet Control para Windows

Este es el canal de descargas de Sybernet Control para cibercafés. El código fuente se mantiene en un repositorio privado. La computadora principal controla el tiempo, las impresiones y la caja. Cada estación de alquiler o de personal usa un agente conectado por la red local.

[Descargar la última versión](https://github.com/sebast412/Sybernet-Control-Releases/releases/latest) · [Guía de instalación](https://github.com/sebast412/Sybernet-Control-Releases/releases/latest/download/LEEME.md) · [Recuperación](https://github.com/sebast412/Sybernet-Control-Releases/releases/latest/download/RECUPERACION.md)

## Novedades de [1.9.1](https://github.com/sebast412/Sybernet-Control-Releases/releases/tag/v1.9.1)

- La principal descarga la actualización en segundo plano. **Configuración → Principal** indica si está esperando el cierre de caja, un acceso de personal, una sesión, una impresión o una actualización de PC.
- Al encender, la principal puede comprobar de nuevo una descarga completa e instalarla antes de la siguiente apertura automática, incluso sin Internet. Desde 1.9.1, busca versiones al iniciar y cada 30 minutos. Si la consulta falla, reintenta después de dos minutos.
- **Equipos** distingue las PC que necesitan una instalación local por única vez. Las estaciones compatibles de personal se actualizan por red al quedar libres. Cada estación de alquiler requiere autorización del propietario por versión.
- En una estación de personal bloqueada y en reposo, si la memoria sigue escasa, el agente devuelve a Windows la RAM libre que él mismo pueda ceder. Puede recuperar 0 MB. Conserva las aplicaciones, los programas instalados y los archivos de trabajo.
- Las impresiones de personal siguen visibles por día y PC en **Impresiones → Personal** y quedan fuera de las cuentas de clientes, las ventas y la caja.

## Actualizar el local

1. Guarde los trabajos y termine los alquileres, accesos de personal e impresiones. Concilie los cobros, cierre la caja y verifique el respaldo con la configuración y la identidad del local. Confirme qué PC tienen asignado el uso de personal.
2. Deje encendida la principal con Internet. Las versiones 1.8.0 y 1.9.0 buscan al arrancar y cada seis horas. Para adelantar esa consulta, use **Configuración → Principal → Buscar ahora**. Espere el reinicio y compruebe que figura **1.9.1**. Si el panel aún muestra la versión anterior, recárguelo. Si la principal indica instalación manual o tiene 1.7.2 o anterior, abra [INICIAR-SYBERNET.exe](https://github.com/sebast412/Sybernet-Control-Releases/releases/download/v1.9.1/INICIAR-SYBERNET.exe) una vez en el mostrador.
3. Revise el paquete firmado en **Configuración → Actualización de las PC**. La principal lo distribuye por la red local. En personal compatible, use **Bloquear al salir** al terminar la jornada. En alquiler, pruebe primero una PC libre con **Equipos → Autorizar al quedar libre**.
4. En cada PC compruebe la nueva versión, la conexión, el número, el uso asignado y la pantalla de espera. Mantenga la prueba supervisada.

### Si Equipos muestra un agente 1.6.4

Ese agente carece del actualizador por red. Después de actualizar la principal, elija **Equipos → Guardar instalador**. Si necesita llevarlo en una USB, el mismo archivo sirve para varias estaciones de la misma arquitectura.

- Para Windows de 64 bits use el [instalador x64](https://github.com/sebast412/Sybernet-Control-Releases/releases/download/v1.9.1/INSTALAR-EN-ESTA-PC-x64.exe).
- Para Windows de 32 bits use el [instalador x86](https://github.com/sebast412/Sybernet-Control-Releases/releases/download/v1.9.1/INSTALAR-EN-ESTA-PC-x86.exe).

Con el escritorio accesible y sin trabajo pendiente, ejecute el archivo en la estación y autorice el cambio en Windows. Compruebe el número de PC que reconoce y elija **Actualizar ahora**. Puede pasar directamente a 1.9.1. Conserve el registro existente. Si pide una nueva alta o no reconoce la PC, deténgase y consulte al técnico. No use el desinstalador para actualizar.

## Probar el encendido en una PC

1. Elija una PC de prueba que se pueda encender con el botón físico. Déjela libre, bloqueada y conectada por Ethernet a la misma subred privada del mostrador.
2. Con la PC encendida, revise **Equipos → Encendido por red**. Si indica **Por preparar**, el propietario puede autorizar **Preparar en Windows** para esa PC. Anote primero el permiso original de la tarjeta de red. El cambio es persistente y se puede revertir desde Windows.
3. Empiece por la suspensión. Cuando la tarjeta indique **Sin conexión**, pulse **Encender → Enviar señal**. Compruebe que el agente vuelve a conectarse y que aparece la pantalla de espera. El envío no concede tiempo ni genera cargos.
4. Si pasan 90 segundos sin respuesta, revise la alimentación, el cable, el adaptador y las opciones de energía del equipo. El encendido desde apagado depende del hardware y del firmware. Mantenga el piloto supervisado.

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
