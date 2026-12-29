# Sybernet Control para Windows

Este es el canal de descargas de Sybernet Control para cibercafés. El código fuente se mantiene en un repositorio privado. La computadora principal controla el tiempo, las impresiones y la caja. Cada estación de alquiler o de personal usa un agente conectado por la red local.

[Descargar la última versión](https://github.com/sebast412/Sybernet-Control-Releases/releases/latest) · [Guía de instalación](https://github.com/sebast412/Sybernet-Control-Releases/releases/latest/download/LEEME.md) · [Recuperación](https://github.com/sebast412/Sybernet-Control-Releases/releases/latest/download/RECUPERACION.md)

## Novedades de [1.9.4](https://github.com/sebast412/Sybernet-Control-Releases/releases/tag/v1.9.4)

**El administrador y el instalador se abren en su propia ventana de Windows.** Use el acceso **Sybernet Control**. Con WebView2, el panel funciona dentro del programa. La X oculta la ventana y mantiene el servicio activo. Si necesita el navegador, use **Abrir panel anterior**. Los agentes de las estaciones siguen siendo nativos.

- **Ctrl + K** busca tareas en las diez secciones del panel según sus permisos. Escriba «cerrar caja» y elija **Caja** para abrir la sección.
- **Caja → Cerrar caja** está junto al estado del turno. Termine o descarte los borradores y cuente el efectivo, incluido el fondo. Excluya tarjetas y transferencias. El conteo oculta los importes. Pulse **Confirmar cierre** cuando termine. Para un turno que ya cerró por horario, use **Registrar conteo**.
- **Desde la ventana de 1.9.4**, la barra superior muestra la descarga, la espera de una pausa y el respaldo en las siguientes actualizaciones. Tras el reinicio, la consola local que estaba visible vuelve a la sección permitida. La versión anterior controla el primer cambio a 1.9.4.

## Actualizar el local

1. **Guarde el trabajo y compruebe su respaldo**, incluida la identidad del local. Con **1.9.3 puede dejar la caja abierta**. De 1.8.0 a 1.9.2 espere al cierre habitual. En 1.9.1 a 1.9.3 encontrará **Cerrar turno** en **Caja → Movimientos del turno**, debajo de Venta de mostrador.
2. **Deje la principal encendida y conectada a Internet.** Desde 1.9.1 busca versiones al arrancar y cada 30 minutos. Las versiones 1.8.0 y 1.9.0 consultan cada seis horas o al arrancar. **Configuración → Principal → Buscar ahora** adelanta la consulta. Si la principal indica instalación manual o tiene 1.7.2 o anterior, abra [INICIAR-SYBERNET.exe](https://github.com/sebast412/Sybernet-Control-Releases/releases/download/v1.9.4/INICIAR-SYBERNET.exe) una vez en el mostrador al terminar la jornada y cerrar caja.
3. **Espere una pausa.** Termine los alquileres, accesos de personal, impresiones y actualizaciones de estaciones. Desde 1.9.3 se esperan al menos 30 segundos sin operaciones y se verifica un respaldo. Si la ventana queda oculta, abra el acceso del escritorio una vez. Compruebe **1.9.4** en **Configuración → Principal** y el último movimiento en **Caja**.
4. **Revise el paquete** en **Configuración → Actualización de las PC**. La principal entrega los instaladores por la red local. Las estaciones no necesitan descargar de GitHub.

| Tipo de PC | Qué hacer en Equipos |
| --- | --- |
| Personal compatible | Termine el acceso con **Bloquear al salir** y deje la PC conectada. Se actualizará automáticamente al quedar libre. |
| Alquiler | El dueño elige **Autorizar al quedar libre** para cada PC y cada versión. Puede cancelar la autorización mientras esté pendiente. Pruebe primero una PC sin clientes. |
| Agente anterior a 1.7.0, incluido 1.6.4 | Use el instalador una vez en esa PC como se explica a continuación. |

Compruebe la versión, la conexión, el número y el uso asignado. Verifique la pantalla de espera al terminar una sesión, al recuperar la red y al reanudar Windows. Si falla una comprobación, suspenda las demás autorizaciones de alquiler. Mantenga la prueba supervisada.

### Si Equipos muestra un agente 1.6.4

Ese agente carece del actualizador por red. Después de actualizar la principal, elija **Equipos → Guardar instalador**. Si necesita llevarlo en una USB, el mismo archivo sirve para varias estaciones de la misma arquitectura.

- Para Windows de 64 bits use el [instalador x64](https://github.com/sebast412/Sybernet-Control-Releases/releases/download/v1.9.4/INSTALAR-EN-ESTA-PC-x64.exe).
- Para Windows de 32 bits use el [instalador x86](https://github.com/sebast412/Sybernet-Control-Releases/releases/download/v1.9.4/INSTALAR-EN-ESTA-PC-x86.exe).

Con el escritorio accesible y sin trabajo pendiente, ejecute el archivo en la estación y autorice el cambio en Windows. Compruebe el número de PC que reconoce y elija **Actualizar ahora**. Puede pasar directamente a 1.9.4. Conserve el registro existente. Si pide una nueva alta o no reconoce la PC, deténgase y consulte al técnico. No use el desinstalador para actualizar.

## Mantenimiento de alquileres e impresiones

En **Equipos → Mantenimiento automático**, el dueño puede autorizar la limpieza y revisión de instaladores de las PC de alquiler enumeradas. Revise primero la cuenta local estándar exclusiva de clientes. Si el perfil está pendiente, se vinculará la primera cuenta local estándar apta. Informe a los clientes antes de activar estas funciones. El mantenimiento tiene un permiso independiente de la actualización del programa. Las PC nuevas o vinculadas de nuevo requieren otra autorización. Personal y mostrador quedan excluidos.

- Los archivos aptos pasan a cuarentena a los 7 días desde la detección o el último cambio. Se conservan otros 7 días antes de su eliminación.
- Cada instalador reconocido y retenido de Steam o Epic necesita aprobación. Pasadas 24 horas sin aprobación se elimina cuando la PC esté conectada, libre y bloqueada. Impedir la ejecución inmediata requiere reglas de AppLocker verificadas en esa PC.
- En **Impresiones**, revise las caras medidas y los cargos incluidos antes de añadir una impresión a mano. El desglose de color depende de la impresora. Los trabajos de **Impresiones → Personal** quedan fuera de las cuentas de clientes y de caja.

## Comprobar el bloqueo desde la versión 1.9.2

El agente comprueba que la ventana de bloqueo responda y trata de recuperarla si se interrumpe. La principal compara el acceso que confirma la estación con la sesión vigente. Actualice ambos programas para recibir esta comprobación.

| Mensaje en el Centro de control | Qué hacer |
| --- | --- |
| **Bloqueo confirmado** | La ventana respondió. Compruebe también la pantalla física al probar la actualización. |
| **Revisar acceso** | La pantalla y la sesión no coinciden. Revise el equipo y la cuenta. |
| **Sin confirmar** | La ventana no ha confirmado su estado. Mantenga la PC fuera del alquiler. |
| **Sin verificar** | El agente anterior requiere una comprobación en persona. Actualícelo desde **Equipos** cuando esté libre. |

Si la PC permite usar el escritorio sin autorización, retírela del alquiler, guarde el trabajo pendiente y protéjala con **Windows + L**. En **Centro de control → Ver incidencias** localice los equipos en revisión. Anote hora, versión y última conexión antes de reiniciar. La comprobación de la ventana no captura imágenes del escritorio.

## Apagado desde el mostrador

**El apagado de una PC libre funciona igual para personal y alquiler.** Elija **Apagar** en la tarjeta o en **Equipos → Opciones** y compruebe el número de PC. Si el trabajador todavía tiene el acceso abierto, solo el propietario puede usar **Cerrar acceso y apagar**. Primero confirme que guardó su trabajo. La principal cierra ese acceso sin cobro y solicita a Windows el apagado con 10 segundos de aviso. Si el panel solo confirma el cierre del acceso, revise el equipo antes de repetir. Los alquileres activos quedan protegidos.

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
