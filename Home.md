# Monitoreo IoT de Recursos Hídricos en Sabana Centro — Challenge #3

[![MCU](https://img.shields.io/badge/MCU-ESP32--DevKitC%20V4-blue.svg)](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32/esp32-devkitc/user_guide.html)
[![RTOS](https://img.shields.io/badge/RTOS-FreeRTOS-green.svg)](https://www.freertos.org/)

Wiki del **Equipo 7** para el **Challenge #3** del curso Internet de las Cosas (2026-2), Universidad de La Sabana. Documenta el diseño, la implementación y la validación de un prototipo IoT de bajo costo que monitorea el nivel de agua y variables meteorológicas en un punto de almacenamiento de Sabana Centro (Cundinamarca) y alerta a la comunidad y a las autoridades locales ante condiciones de desabastecimiento.

## Resumen general

El prototipo se construye sobre un **ESP32-DevKitC V4 (ESP32-WROOM-32E)** y mide:

* **Nivel de agua** con un sensor ultrasónico HC-SR04.
* **Temperatura y humedad relativa** con un DHT22.
* **Presión atmosférica** con un BMP180 (I2C).
* **Radiación ultravioleta** con un GUVA-S12SD. Mide solo la banda UV; no equivale a la radiación solar total.

A partir de estas variables el sistema calcula dos magnitudes relacionadas con la evaporación, nombradas según lo que realmente representan:

* **Déficit de presión de vapor (VPD):** indicador de demanda evaporativa en tiempo real (Tetens, FAO-56 ec. 11). Es la magnitud que entra a la lógica de fusión.
* **ET0 (Hargreaves-Samani, FAO-56 ec. 52):** estimación diaria de evaporación potencial de referencia en mm/día, calculada con la radiación extraterrestre de la latitud del sitio y las temperaturas máxima y mínima de las últimas 24 h. Sus limitaciones se documentan en la sección 5.4.

Una lógica de fusión clasifica el riesgo en cuatro estados de alerta (NORMAL, ADVERTENCIA, ALERTA y CRÍTICO) y notifica por tres vías:

* **In situ:** pantalla LCD 20×4 y alarma sonora (buzzer). Las alertas in situ funcionan sin depender de la red.
* **Tablero de control local:** servidor web embebido en el ESP32, conectado a la WLAN de la zona, con valor actual, histórico reciente y desactivación remota de la alarma física, y con acceso restringido a dispositivos autorizados. El control de acceso combina autenticación Digest, token por dispositivo y verificación de subred; está implementado y verificado en SIMULACIÓN, salvo el filtro de subred.
* **Tablero de control global:** el nodo envía sus datos por MQTT a un gateway (Raspberry Pi 5 con Mosquitto), que los guarda en una base de datos SQLite, los procesa y los publica en Ubidots, consultable desde cualquier parte de Colombia con inicio de sesión. Desde ese tablero también se puede desactivar la alarma física.

La medición se ejecuta en una tarea FreeRTOS despertada por la interrupción de un temporizador, separada del hilo que atiende el servidor web y de la tarea que envía los datos por MQTT. En el gateway, un módulo de inteligencia artificial estima las horas que faltan para el nivel crítico, detecta anomalías en los datos y redacta una recomendación para las autoridades.

## Motivación y justificación

La confirmación del inicio anticipado del fenómeno de El Niño en 2026 agravó el riesgo de desabastecimiento hídrico en la Sabana de Bogotá [1]. La CAR identificó municipios de Cundinamarca en riesgo extremo por desabastecimiento [2], y el desabastecimiento de agua potable figura entre los escenarios de riesgo de mayor impacto para la región metropolitana [3]. Los planes de contingencia piden reforzar el monitoreo hidrometeorológico continuo [4].

Las redes institucionales no tienen la densidad necesaria para vigilar cada tanque o reservorio comunitario. Este prototipo busca complementarlas, no reemplazarlas: cruza, en el propio punto de almacenamiento, el nivel del agua con las condiciones atmosféricas y pone esa información a disposición del operador en sitio, en la WLAN local y, a través de la nube, de las autoridades en cualquier parte de Colombia. El detalle está en el [capítulo 1](1.1.-Problemática-en-Sabana-Centro).

## Abstract (English)

This wiki documents the prototype developed by Team 7 for Challenge #3 of the Internet of Things course at Universidad de La Sabana. The ESP32-based node monitors water level, air temperature, relative humidity, atmospheric pressure and UV radiation at a water storage point in Sabana Centro (Cundinamarca, Colombia). It computes the vapour pressure deficit as a real-time indicator of evaporative demand and a daily Hargreaves-Samani estimate of reference evapotranspiration. A fusion logic with hysteresis classifies the risk into four alert states. Alerts are issued on site, through an LCD and a buzzer that do not depend on the network, on an access-restricted dashboard served by the ESP32 over the local WLAN, and on a global Ubidots dashboard. The node publishes its data over MQTT to a Raspberry Pi 5 gateway that stores every message in SQLite, processes it locally and forwards it to the cloud through a persistent queue. An artificial intelligence module on the gateway estimates the hours left before the critical level, detects anomalous readings and drafts a recommendation for the authorities.

---

## Entregables

| Entregable | Enlace |
| :--- | :--- |
| Repositorio de código | [IoT-Challenge2-UniSabana](https://github.com/Majo7-613/IoT-Challenge2-UniSabana) |
| Firmware (ESP32 + FreeRTOS) | [firmware/](https://github.com/Majo7-613/IoT-Challenge2-UniSabana/tree/main/firmware) |
| Gateway y módulo de IA (Raspberry Pi 5) | [gateway/](https://github.com/Majo7-613/IoT-Challenge2-UniSabana/tree/main/gateway) y [2.5.7](2.5.7.-Gateway-y-Base-de-Datos) |
| Simulación en Wokwi | [simulation/wokwi/](https://github.com/Majo7-613/IoT-Challenge2-UniSabana/tree/main/simulation/wokwi) y [3.5](3.5.-Entorno-de-Simulación-Wokwi) |
| Banco de pruebas | [Capítulo 4](4.1.-Protocolo-de-Pruebas) |
| Video del Challenge #3 | [Video]([enlace al video]) |
| Tablero global (Ubidots) | Acceso solo con inicio de sesión de la cuenta del equipo ([2.5.8](2.5.8.-Tablero-Global-en-Ubidots)) |

## Índice de la documentación

### 1. Contextualización y Motivación

| Página |
| :--- |
| [1.1. Problemática en Sabana Centro](1.1.-Problemática-en-Sabana-Centro) |
| [1.2. Justificación de la Solución IoT](1.2.-Justificación-de-la-Solución-IoT) |
| [1.3. Pregunta Guía y Objetivos](1.3.-Pregunta-Guía-y-Objetivos) |

### 2. Diseño de la Solución

| Página |
| :--- |
| [2.1. Requerimientos del Sistema](2.1.-Requerimientos-del-Sistema) |
| [2.2. Restricciones de Diseño](2.2.-Restricciones-de-Diseño) |
| [2.3. Criterios de Diseño](2.3.-Criterios-de-Diseño) |
| [2.4. Arquitectura General](2.4.-Arquitectura-General) |
| [2.5. Desarrollo Modular](2.5.-Desarrollo-Modular) |
| [2.5.1. Sensores y Adquisición](2.5.1.-Sensores-y-Adquisición) |
| [2.5.2. Procesamiento y Lógica de Fusión](2.5.2.-Procesamiento-y-Lógica-de-Fusión) |
| [2.5.3. Notificación y Alarma In Situ](2.5.3.-Notificación-y-Alarma-In-Situ) |
| [2.5.4. Tablero de Control Web](2.5.4.-Tablero-de-Control-Web) |
| [2.5.5. Concurrencia y Tiempo Real](2.5.5.-Concurrencia-y-Tiempo-Real) |
| [2.5.6. Comunicación MQTT](2.5.6.-Comunicación-MQTT) |
| [2.5.7. Gateway y Base de Datos](2.5.7.-Gateway-y-Base-de-Datos) |
| [2.5.8. Tablero Global en Ubidots](2.5.8.-Tablero-Global-en-Ubidots) |
| [2.5.9. Módulo de Inteligencia Artificial](2.5.9.-Módulo-de-Inteligencia-Artificial) |
| [2.6. Diagramas UML](2.6.-Diagramas-UML) |
| [2.7. Esquemático e Interconexiones Hardware](2.7.-Esquemático-e-Interconexiones-Hardware) |
| [2.8. Estándares de Ingeniería](2.8.-Estándares-de-Ingeniería) |
| [2.9. Viabilidad de la Propuesta](2.9.-Viabilidad-de-la-Propuesta) |
| [2.10. Modelo de Negocio](2.10.-Modelo-de-Negocio) |
| [2.11. Producto Terminado e Instalación](2.11.-Producto-Terminado-e-Instalación) |

### 3. Implementación y Prototipado

| Página |
| :--- |
| [3.1. Plataforma y Entorno de Desarrollo](3.1.-Plataforma-y-Entorno-de-Desarrollo) |
| [3.2. Implementación del Hardware](3.2.-Implementación-del-Hardware) |
| [3.3. Implementación del Software](3.3.-Implementación-del-Software) |
| [3.4. Integración Hardware–Software](3.4.-Integración-Hardware-Software) |
| [3.5. Entorno de Simulación Wokwi](3.5.-Entorno-de-Simulación-Wokwi) |

### 4. Banco de Pruebas

| Página |
| :--- |
| [4.1. Protocolo de Pruebas](4.1.-Protocolo-de-Pruebas) |
| [4.2. Verificación de los Modelos de Cálculo](4.2.-Verificación-de-los-Modelos-de-Cálculo) |
| [4.3. Escenarios de Simulación en Wokwi](4.3.-Escenarios-de-Simulación-en-Wokwi) |
| [4.4. Validación de la Fusión y los Umbrales](4.4.-Validación-de-la-Fusión-y-Umbrales) |
| [4.5. Pruebas de Notificación: Alarma y Tablero](4.5.-Pruebas-de-Notificación-Alarma-y-Tablero) |
| [4.6. Robustez y Control de Acceso](4.6.-Robustez-y-Control-de-Acceso) |
| [4.7. Repetibilidad y Desempeño](4.7.-Repetibilidad-y-Desempeño) |
| [4.8. Análisis de Resultados](4.8.-Análisis-de-Resultados) |
| [4.9. Autoevaluación del Protocolo de Pruebas](4.9.-Autoevaluación-del-Protocolo) |
| [4.10. Pruebas con el Prototipo Físico](4.10.-Pruebas-con-el-Prototipo-Físico) |

### 5. Innovación, Conclusiones y Trabajo Futuro

| Página |
| :--- |
| [5.1. Innovación de la Solución](5.1.-Innovación-de-la-Solución) |
| [5.2. Conclusiones](5.2.-Conclusiones) |
| [5.3. Retos Presentados](5.3.-Retos-Presentados) |
| [5.4. Limitaciones](5.4.-Limitaciones) |
| [5.5. Trabajo Futuro](5.5.-Trabajo-Futuro) |

### 6. Gestión del Proyecto y Trabajo en Equipo

| Página |
| :--- |
| [6.1. Roles y Responsabilidades](6.1.-Roles-y-Responsabilidades) |
| [6.2. Contribuciones Individuales](6.2.-Contribuciones-Individuales) |
| [6.3. Actas de Reunión y Coevaluación](6.3.-Actas-y-Coevaluación) |

### 7. Declaración de Uso de Inteligencia Artificial

| Página |
| :--- |
| [7.1. Herramientas de IA Consultadas](7.1.-Herramientas-de-IA-Consultadas) |

### 8. Mejoras, 9. Anexos y Referencias

| Página |
| :--- |
| [8. Mejoras respecto al Challenge #1](8.-Mejoras-respecto-al-Challenge-1) |
| [9. Anexos: código, esquemáticos y datos](9.-Anexos) |
| [Referencias Bibliográficas](Referencias-Bibliográficas) |

## Estructura de la documentación

La Wiki sigue el orden de los entregables del enunciado.

| Ítem del enunciado | Sección de la Wiki |
| :--- | :--- |
| 1. Resumen, motivación, justificación y estructura | Esta página y capítulo 1 |
| 2. Solución propuesta | Capítulo 2 |
| 3. Configuración experimental, banco de pruebas, resultados y análisis | Capítulos 3 y 4 (4.1 a 4.8 y 4.10) |
| 4. Autoevaluación del protocolo de pruebas | 4.9 |
| 5. Conclusiones, retos, trabajo futuro y referencias | Capítulo 5 y Referencias |
| 6. Mejoras respecto al Challenge #1 | Capítulo 8 |
| 7. Anexos | Capítulo 9 |
| 8. Video | [Video del Challenge #3]([enlace al video]) |
| 9. Roles, actividades y contribuciones | Capítulo 6 |
| 10. Simulación en Wokwi | [Entregables](#entregables) y sección 3.5 |
| 11. Declaración de uso de IA | Capítulo 7 |

---

## Integrantes del Equipo

| Integrante | Rol principal | GitHub |
| :--- | :--- | :--- |
| **Simón Martínez García** | Todo el hardware | [@simonmartinezunisabana](https://github.com/simonmartinezunisabana) |
| **Pablo Andrés Tamayo González** | Todo el software; coordina la carcasa y el modelo 3D | [@ItsN3M3515](https://github.com/ItsN3M3515) |
| **María José Almanza Caviedes** | Documentación y Wiki, frontend del tablero web, modelo de negocio y datos IDEAM | [@Majo7-613](https://github.com/Majo7-613) |
