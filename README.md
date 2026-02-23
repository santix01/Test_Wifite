# 📡 Auditoría de Seguridad Inalámbrica - PoC (Empresa X)

Este repositorio documenta una Prueba de Concepto (PoC) realizada durante una auditoría de seguridad en una red inalámbrica corporativa ("Empresa X"). El objetivo de este ejercicio fue evaluar la resiliencia de la red frente a ataques automatizados contra protocolos WPA2 y vulnerabilidades en la implementación de WPS.

> ⚠️ **Descargo de responsabilidad legal y ética:** Este proyecto y la información aquí contenida tienen fines estrictamente educativos y de investigación en ciberseguridad. Todo el procedimiento detallado se realizó bajo un entorno controlado o con la debida autorización. No me hago responsable del mal uso de esta información.

## 🛠️ Herramientas Utilizadas

* **Sistema Operativo:** Kali Linux
* **Framework de Auditoría:** `wifite` (Automatización de ataques WEP, WPA, y WPS)
* **Diccionarios:** `rockyou.txt` (Para ataques de fuerza bruta offline sobre handshakes WPA/WPA2)
* **Ataques Específicos:** WPS Pixie-Dust, WPA Handshake Capture

## 📝 Metodología y Procedimiento

El proceso de auditoría se dividió en las siguientes fases:

1. **Reconocimiento (Scanning):** Se utilizó `wifite` para escanear el espectro radioeléctrico e identificar los Puntos de Acceso (APs) cercanos. Se priorizó la identificación de redes que aún mantenían habilitado el protocolo WPS (Wi-Fi Protected Setup).

2. **Selección del Objetivo:**
   Se seleccionó el objetivo corporativo de "Empresa X", el cual presentaba cifrado `WPA2-P` pero con `WPS` habilitado, lo que representaba un vector de ataque viable.

3. **Ejecución del Ataque:**
   * Se lanzó un ataque automatizado contra el objetivo seleccionado.
   * La herramienta probó el vector **WPS Pixie-Dust**, el cual resultó exitoso en la obtención del PIN de WPS en un tiempo reducido (aprox. 5 minutos).
   * Paralelamente/como respaldo, la metodología incluía la captura del Handshake para realizar un ataque de diccionario utilizando la wordlist `rockyou.txt`.

4. **Post-Explotación y Resultados:**
   * Se obtuvo la clave precompartida (PSK / Password) en texto claro.
   * Los resultados y las credenciales comprometidas se almacenaron automáticamente en el archivo `cracked.json` para su posterior análisis.
   * **Validación:** Se comprobó el acceso conectándose exitosamente a la red corporativa utilizando las credenciales obtenidas, demostrando la brecha de seguridad.

## 📸 Evidencia de la Ejecución

A continuación se detalla la salida de la consola durante la fase de post-explotación, donde se evidencia la obtención de la clave PSK y el registro en el archivo de salida:

<img width="1308" height="632" alt="Password" src="https://github.com/user-attachments/assets/517f011b-9f73-4fa9-8931-2079c729ed95" />


## 🛡️ Recomendaciones de Mitigación (Remediación)

Para evitar este tipo de vulnerabilidades en entornos corporativos, se recomienda:
* Deshabilitar **WPS** en todos los enrutadores y puntos de acceso, ya que es vulnerable a ataques de fuerza bruta (Reaver) y Pixie-Dust.
* Implementar seguridad **WPA3** si el hardware lo soporta, o al menos **WPA2-AES** con contraseñas robustas (más de 16 caracteres alfanuméricos) que no se encuentren en diccionarios públicos como `rockyou.txt`.
* Para redes empresariales, se aconseja migrar a una arquitectura **WPA2-Enterprise** (802.1X) con autenticación basada en servidor (RADIUS), en lugar de contraseñas precompartidas (PSK).

---
Generado por Santiago Avendaño López
