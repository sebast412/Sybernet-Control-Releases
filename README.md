# Sybernet Control para Windows

Este es el canal de descargas de Sybernet Control para cibercafés. El código fuente se mantiene en un repositorio privado. La computadora principal controla el tiempo, las impresiones y la caja. Cada estación de alquiler o de personal usa un agente conectado por la red local.

[Descargar la última versión](https://github.com/sebast412/Sybernet-Control-Releases/releases/latest) · [Guía de instalación](https://github.com/sebast412/Sybernet-Control-Releases/releases/latest/download/LEEME.md) · [Recuperación](https://github.com/sebast412/Sybernet-Control-Releases/releases/latest/download/RECUPERACION.md)

## Novedades de [1.9.0](https://github.com/sebast412/Sybernet-Control-Releases/releases/tag/v1.9.0)

- El mostrador espera a que el servidor local esté disponible antes de abrir el panel. En **Control** puede elegir tarjetas o lista. El borde y la etiqueta de cada PC indican su estado.
- En **Impresiones → Personal** puede consultar por día y por PC las impresiones internas. Estas caras figuran en el uso de la impresora y quedan fuera de las cuentas de clientes, ventas y caja.
- **Encendido por red** permite intentar reactivar una PC de alquiler o de personal desde el mostrador. La principal y el agente deben tener la versión 1.9.0 o una posterior compatible.

## Actualizar el local

1. Finalice sesiones, accesos de personal e impresiones. Concilie las cuentas y cierre la caja. Verifique el respaldo de los datos, la configuración y la identidad del local. Confirme qué equipos están marcados como personal.
2. La principal estándar compatible de 1.8.0 busca la actualización al iniciar y cada seis horas. Para consultar antes, pulse **Buscar ahora** en **Configuración**. La instalación espera el respaldo verificado, la caja cerrada y el local libre. Desde 1.7.2 o anterior, abra una vez **INICIAR-SYBERNET.exe** en el mostrador.
3. Compruebe en **Configuración** la versión instalada. En **Actualización de las PC**, verifique que estén preparados los agentes x86 y x64. La principal los distribuye por la red local.
4. En **Equipos**, el propietario elige **Autorizar al quedar libre** para cada PC de alquiler y versión. Pruebe primero una estación libre. Compruebe que vuelve a conectarse bloqueada y con el mismo número.
5. Las PC de personal compatibles se programan solas y esperan a que terminen el acceso de trabajo y las impresiones. Las estaciones anteriores a 1.7.0 o sin actualizador remoto necesitan el instalador local de su arquitectura.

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
