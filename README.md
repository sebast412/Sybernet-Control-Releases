# Sybernet Control para Windows

Este es el canal de descargas de Sybernet Control para cibercafés. El código fuente se mantiene en un repositorio privado. La computadora principal controla el tiempo, las impresiones y la caja. Cada estación de alquiler o de personal usa un agente conectado por la red local.

[Descargar la última versión](https://github.com/sebast412/Sybernet-Control-Releases/releases/latest) · [Guía de instalación](https://github.com/sebast412/Sybernet-Control-Releases/releases/latest/download/LEEME.md) · [Recuperación](https://github.com/sebast412/Sybernet-Control-Releases/releases/latest/download/RECUPERACION.md)

## Novedades de [1.9.3](https://github.com/sebast412/Sybernet-Control-Releases/releases/tag/v1.9.3)

**La caja puede seguir abierta durante las próximas actualizaciones.** Una vez instalada la 1.9.3, la principal espera una pausa sin alquileres, accesos de personal, impresiones en curso ni actualizaciones de estaciones. Deja pasar al menos 30 segundos desde la última operación y verifica un respaldo antes de reiniciarse. Si hay un cobro mientras prepara la copia, repite la comprobación con un respaldo nuevo. Conserva el turno, el fondo inicial y los movimientos registrados. Se mantiene el horario de cierre.

**El apagado de una PC libre funciona igual para personal y alquiler.** Elija **Apagar** en la tarjeta o en **Equipos → Opciones** y compruebe el número de PC. Si el trabajador todavía tiene el acceso abierto, solo el propietario puede usar **Cerrar acceso y apagar**. Primero confirme que guardó su trabajo. La principal cierra ese acceso sin cobro y solicita a Windows el apagado con 10 segundos de aviso. Si el panel solo confirma el cierre del acceso, revise el equipo antes de repetir. Los alquileres activos quedan protegidos.

## Comprobar el bloqueo desde la versión 1.9.2

El agente comprueba que la ventana de bloqueo responda y trata de recuperarla si se interrumpe. La principal compara el acceso que confirma la estación con la sesión vigente. Actualice ambos programas para recibir esta comprobación.

| Mensaje en el Centro de control | Qué hacer |
| --- | --- |
| **Bloqueo confirmado** | La ventana respondió. Compruebe también la pantalla física al probar la actualización. |
| **Revisar acceso** | La pantalla y la sesión no coinciden. Revise el equipo y la cuenta. |
| **Sin confirmar** | La ventana no ha confirmado su estado. Mantenga la PC fuera del alquiler. |
| **Sin verificar** | El agente anterior requiere una comprobación en persona. Actualícelo desde **Equipos** cuando esté libre. |

Si la PC permite usar el escritorio sin autorización, retírela del alquiler, guarde el trabajo pendiente y protéjala con **Windows + L**. En **Centro de control → Ver incidencias** localice los equipos en revisión. Anote hora, versión y última conexión antes de reiniciar. La comprobación de la ventana no captura imágenes del escritorio.

## Actualizar el local

1. **Desde 1.9.2 o una versión anterior con actualización automática**, la versión instalada todavía espera el cierre habitual de caja para este primer paso. Puede seguir atendiendo mientras se descarga. Al terminar la jornada, guarde el trabajo, termine los alquileres, accesos de personal e impresiones y concilie la caja como de costumbre. Verifique el respaldo con la configuración y la identidad del local. No adelante el cierre.
2. Deje encendida la principal con Internet. Desde 1.9.1 se buscan versiones al arrancar y cada 30 minutos. Las versiones 1.8.0 y 1.9.0 consultan al arrancar y cada seis horas. Para adelantar esa consulta, use **Configuración → Principal → Buscar ahora**. Espere el reinicio y compruebe que figura **1.9.3**. Si el panel aún muestra la versión anterior, recárguelo. Si la principal indica instalación manual o tiene 1.7.2 o anterior, abra [INICIAR-SYBERNET.exe](https://github.com/sebast412/Sybernet-Control-Releases/releases/download/v1.9.3/INICIAR-SYBERNET.exe) una vez en el mostrador.
3. Revise el paquete firmado en **Configuración → Actualización de las PC**. La principal lo distribuye por la red local. En personal compatible, use **Bloquear al salir** al terminar el trabajo y deje la PC encendida y conectada para que se instale la actualización. En alquiler, pruebe primero una PC libre con **Equipos → Autorizar al quedar libre**.
4. Revise en **Caja** el último movimiento y el turno correspondiente al horario. En cada PC compruebe la nueva versión, la conexión, el número, el uso asignado y la pantalla de espera. Compruebe el acceso y la vuelta a la espera al finalizar una sesión, al recuperar la red y al reanudar Windows. Si falla una comprobación, detenga el despliegue en las demás PC de alquiler. Mantenga la prueba supervisada.

### Si Equipos muestra un agente 1.6.4

Ese agente carece del actualizador por red. Después de actualizar la principal, elija **Equipos → Guardar instalador**. Si necesita llevarlo en una USB, el mismo archivo sirve para varias estaciones de la misma arquitectura.

- Para Windows de 64 bits use el [instalador x64](https://github.com/sebast412/Sybernet-Control-Releases/releases/download/v1.9.3/INSTALAR-EN-ESTA-PC-x64.exe).
- Para Windows de 32 bits use el [instalador x86](https://github.com/sebast412/Sybernet-Control-Releases/releases/download/v1.9.3/INSTALAR-EN-ESTA-PC-x86.exe).

Con el escritorio accesible y sin trabajo pendiente, ejecute el archivo en la estación y autorice el cambio en Windows. Compruebe el número de PC que reconoce y elija **Actualizar ahora**. Puede pasar directamente a 1.9.3. Conserve el registro existente. Si pide una nueva alta o no reconoce la PC, deténgase y consulte al técnico. No use el desinstalador para actualizar.

Las estaciones compatibles de personal se actualizan automáticamente por red al quedar libres. Sus impresiones permanecen en **Impresiones → Personal** y quedan fuera de las cuentas de clientes y la caja. Cada estación de alquiler requiere la aprobación del propietario para la versión correspondiente.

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
