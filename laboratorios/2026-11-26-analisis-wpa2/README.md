# Análisis de un intercambio WPA2 con Kali Linux y Wireshark

**Autor:** Jaime Santana · **Fecha de práctica:** 26 de noviembre de 2026  
**Estado:** captura y análisis inicial completados; evaluación de contraseña pendiente.

## Resumen

Realicé una práctica autorizada de observación de tráfico inalámbrico y análisis de un intercambio WPA2 de cuatro mensajes. Utilicé Kali Linux, una Intel Wireless 7260 con controlador iwlwifi, Aircrack-ng y Wireshark. Tras una captura inicial sin paquetes EAPOL reconocibles, identifiqué una secuencia de los mensajes 1, 2, 3 y 4 entre el mismo punto de acceso y el mismo cliente.

El resultado demuestra observación y análisis del protocolo, no recuperación de una contraseña, acceso obtenido ni una vulnerabilidad confirmada.

## Alcance y confidencialidad

El participante declaró contar con autorización para auditar una red específica. La autorización no se verificó documentalmente en este informe. Se usaron los alias RED-AUTORIZADA, AP-A y CLIENTE-A para omitir nombres de la organización, SSID y direcciones MAC reales. Otros puntos de acceso observados quedaron fuera del caso publicado.

Las figuras adjuntas son reconstrucciones educativas basadas en las fotografías aportadas, no capturas originales de Wireshark. No incluyen los archivos de tráfico ni imágenes de la oficina. Una autorización para realizar pruebas no implica autorización para publicar fotografías o información interna identificable.

## Objetivo

Comprender la diferencia entre detectar un punto de acceso, guardar tráfico, observar EAPOL e identificar los cuatro mensajes de un intercambio WPA2. Practicar la selección del BSSID y canal correctos y la conservación de evidencias.

## Entorno

| Componente | Evidencia observada |
|---|---|
| Sistema | Kali Linux, según el participante |
| Adaptador | Intel Wireless 7260 (rev c3) |
| Controlador | iwlwifi |
| Interfaz cliente / monitor | wlan0 / wlan0mon |
| Herramientas | airmon-ng, airodump-ng, Wireshark |
| Seguridad anunciada del objetivo | WPA2, CCMP, PSK |
| Canal del AP analizado | 6 |

## Procedimiento realizado

1. Se consultaron las interfaces y capacidades con `iw dev` e `iw list`. El controlador anunció modo monitor; esto no acredita capacidad de inyección.
2. Se detuvieron servicios que podían interferir mediante `sudo airmon-ng check kill` y se activó el modo monitor con `sudo airmon-ng start wlan0`. Esta preparación puede interrumpir la conectividad del equipo.
3. Se observó el entorno con `sudo airodump-ng wlan0mon`. Se distinguió el nombre de red (SSID) del identificador del AP (BSSID).
4. Se seleccionó un BSSID autorizado y su canal, guardando la captura con un prefijo de archivo. Se comprobó que el mismo SSID aparecía en varios AP y canales; cambiar solo el canal no selecciona otro BSSID.
5. Se abrió la captura guardada en Wireshark y se aplicó el filtro de visualización `eapol`.
6. Se comparó una captura inicial sin EAPOL reconocido con la captura final, que mostraba mensajes de los cuatro pasos entre AP-A y CLIENTE-A.

Las fotografías no permiten determinar cómo se provocaron todas las reconexiones. No se afirma que se haya realizado desautenticación, inyección ni un ataque de diccionario.

## Evidencias seleccionadas

![Comparación entre captura inicial y final](figura_01.svg)

**Figura 1.** En la primera captura se observaron 330 paquetes y cero coincidencias con `eapol`. La captura final mostraba 6.928 paquetes y 34 coincidencias. Los contadores no equivalen al número de handshakes.

![Secuencia de cuatro mensajes observada](figura_02.svg)

**Figura 2.** Transcripción anonimizada de las filas visibles de Wireshark:

| Paquete | Origen | Destino | Interpretación de Wireshark |
|---|---|---|---|
| 817 | AP-A | CLIENTE-A | Message 1 of 4 |
| 819 | CLIENTE-A | AP-A | Message 2 of 4 |
| 821 | AP-A | CLIENTE-A | Message 3 of 4 |
| 824 | CLIENTE-A | AP-A | Message 4 of 4 |

![Diferencia entre SSID, BSSID y canal](figura_03.svg)

**Figura 3.** Modelo conceptual: un mismo SSID puede estar anunciado por varios BSSID en distintos canales. Los alias AP-A/B/C no representan un inventario completo.

## Interpretación

En WPA2-Personal, los cuatro mensajes permiten derivar e instalar claves de sesión a partir de material compartido y valores intercambiados. La contraseña no viaja en texto claro en este intercambio. El mensaje 1 aporta, entre otros campos, el nonce del autenticador; el mensaje 2 aporta el nonce del cliente y un MIC; el mensaje 3 distribuye material de claves protegido y el mensaje 4 confirma esa fase del intercambio.

Las filas visibles son compatibles con una secuencia completa. La correspondencia criptográfica de los mensajes, sus contadores de repetición y la validez del MIC no se verificaron sobre el archivo original en este informe: el análisis disponible se basó en fotografías. Tampoco se verificó acceso posterior a servicios de la red.

## Dificultades y aprendizajes

- **Conservación de archivos:** una primera captura se eliminó con un comodín de `rm`. Se identificó la necesidad de separar sesiones y conservar copias antes de limpiar.
- **Selección del objetivo:** hubo confusión entre dos SSID de la organización. Se corrigió comprobando el BSSID; una red accesible para un empleado no queda automáticamente autorizada para auditoría.
- **Recepción:** se observó otro AP con señal de aproximadamente −84 dBm. Se regresó a un AP con mejor recepción; una señal débil puede producir pérdida de tramas.
- **Momento de captura:** un cliente conectado no implica que se esté autenticando durante la ventana observada.
- **Lectura de resultados:** múltiples mensajes EAPOL o retransmisiones no equivalen a múltiples intercambios completos.

## Resultado y límites

**Completado:** identificación del adaptador, preparación de captura, selección de AP y canal, conservación de una captura final, uso del filtro EAPOL e identificación visual de los mensajes 1–4.

**Pendiente:** revisión del archivo original, comprobación detallada de contadores y retransmisiones, hash y tamaño del archivo, registro de hora/zona y cierre del alcance por escrito. La evaluación de contraseña fue declarada dentro del alcance, pero no se ha ejecutado ni documentado en este caso. No se realizaron aquí pruebas de WPS ni una evaluación integral de la red.

No se asigna severidad ni se declara una vulnerabilidad a partir de la presencia del handshake: es parte del funcionamiento normal del protocolo.

## Mejoras para la siguiente sesión

Crear una carpeta por sesión; mantener una copia de trabajo y otra de respaldo; registrar comandos y errores; calcular SHA-256 del archivo conservado; documentar inicio y fin de la práctica; restaurar el modo cliente y comprobar la conectividad. Registrar los valores reales en un expediente privado, sin inventarlos en la versión pública.

## Texto breve para el portafolio

Práctica autorizada de análisis Wi-Fi con Kali Linux y Wireshark. Identifiqué el adaptador y sus capacidades, seleccioné el AP y canal de trabajo, guardé tráfico y analicé paquetes EAPOL hasta reconocer los cuatro mensajes de un intercambio WPA2. Documenté limitaciones de la evidencia, errores de captura y medidas para conservar archivos, diferenciando una autenticación observable de una vulnerabilidad confirmada.

## Procedencia

El caso se redactó a partir de las fotografías de terminal y Wireshark aportadas por el participante y del procedimiento narrado durante la sesión. No se recibió el archivo `.cap` original. Las figuras son reconstrucciones y no deben presentarse como capturas originales. Los identificadores privados fueron omitidos deliberadamente.
