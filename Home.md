# Monitoreo IoT de Recursos Hídricos en Sabana Centro — Challenge #2

[![MCU](https://img.shields.io/badge/MCU-ESP32--DevKitC%20V4-blue.svg)](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32/esp32-devkitc/user_guide.html)
[![RTOS](https://img.shields.io/badge/RTOS-FreeRTOS-green.svg)](https://www.freertos.org/)
[![Estado](https://img.shields.io/badge/estado-en%20desarrollo-orange.svg)](#estado-del-challenge-2)

Wiki del **Equipo 7** para el **Challenge #2** del curso Internet de las Cosas (2026-2), Universidad de La Sabana. Documenta el diseño, la implementación y la validación de un prototipo IoT de bajo costo que monitorea el nivel de agua y variables meteorológicas en un punto de almacenamiento de Sabana Centro (Cundinamarca) y alerta a la comunidad y a las autoridades locales ante condiciones de desabastecimiento.

## Entregables

> | Entregable | Estado | Fecha | Enlace |
> | :--- | :--- | :--- | :--- |
> | **Actividad de refuerzo 2.3 — Conectividad IoT** | Entregado | 25/09/2026 | [Página de la actividad](https://github.com/Majo7-613/IoT-Refuerzo2.3-Conectividad-UniSabana/wiki) · Video: Entregado en Teams (MP4) |
> | **Challenge #2 — Monitoreo hídrico con ESP32** | En desarrollo | 06/10/2026 (no tangibles) · 08/10/2026 (prototipo físico) | [Estado del Challenge #2](#estado-del-challenge-2) |
>
> La Actividad de refuerzo 2.3 usa MQTT para diseñar una red regional de nodos; el prototipo del Challenge #2 no usa MQTT.

## Resumen general

Esta sección describe el diseño. El estado real de cada parte está en [Estado del Challenge #2](#estado-del-challenge-2).

El prototipo se construye sobre un **ESP32-DevKitC V4 (ESP32-WROOM-32E)** y mide:

* **Nivel de agua** con un sensor ultrasónico HC-SR04.
* **Temperatura y humedad relativa** con un DHT22.
* **Presión atmosférica** con un BMP180 (I2C).
* **Radiación ultravioleta** con un GUVA-S12SD. Mide solo la banda UV; no equivale a la radiación solar total.

A partir de estas variables el sistema calcula dos magnitudes relacionadas con la evaporación, nombradas según lo que realmente representan:

* **Déficit de presión de vapor (VPD):** indicador de demanda evaporativa en tiempo real (Tetens, FAO-56 ec. 11). Es la magnitud que entra a la lógica de fusión.
* **ET0 (Hargreaves-Samani, FAO-56 ec. 52):** estimación diaria de evaporación potencial de referencia en mm/día, calculada con la radiación extraterrestre de la latitud del sitio y las temperaturas máxima y mínima de las últimas 24 h. Sus limitaciones se documentan en la sección 5.4.

Una lógica de fusión clasifica el riesgo en cuatro estados de alerta (NORMAL, ADVERTENCIA, ALERTA y CRÍTICO) y notifica por dos vías:

* **In situ:** pantalla LCD 20×4 y alarma sonora (buzzer). Las alertas in situ funcionan sin depender de la red.
* **Tablero de control local:** servidor web embebido en el ESP32, conectado a la WLAN de la zona, con valor actual, histórico reciente y desactivación remota de la alarma física, y con acceso restringido a dispositivos autorizados. El control de acceso combina autenticación Digest, token por dispositivo y verificación de subred; está implementado y verificado en SIMULACIÓN (05/10/2026), salvo el filtro de subred; hardware: Pendiente (08/10). El prototipo no usa MQTT.

La medición se ejecuta en una tarea FreeRTOS despertada por la interrupción de un temporizador, separada del hilo que atiende el servidor web.

## Motivación y justificación

La confirmación del inicio anticipado del fenómeno de El Niño en 2026 agravó el riesgo de desabastecimiento hídrico en la Sabana de Bogotá [1]. La CAR identificó municipios de Cundinamarca en riesgo extremo por desabastecimiento [2], y el desabastecimiento de agua potable figura entre los escenarios de riesgo de mayor impacto para la región metropolitana [3]. Los planes de contingencia piden reforzar el monitoreo hidrometeorológico continuo [4].

Las redes institucionales no tienen la densidad necesaria para vigilar cada tanque o reservorio comunitario. Este prototipo busca complementarlas, no reemplazarlas: cruza, en el propio punto de almacenamiento, el nivel del agua con las condiciones atmosféricas y pone esa información a disposición del operador en sitio y en la WLAN local. El detalle está en el [capítulo 1](1.1.-Problemática-en-Sabana-Centro).

## Abstract (English)

This wiki documents the prototype developed by Team 7 for Challenge #2 of the Internet of Things course at Universidad de La Sabana. The node, based on an ESP32, is designed to monitor water level, air temperature, relative humidity, atmospheric pressure and UV radiation at a water storage point in Sabana Centro (Cundinamarca, Colombia), and to compute the vapour pressure deficit as a real-time indicator of evaporative demand and a daily Hargreaves-Samani estimate of reference potential evaporation. A fusion logic is intended to classify the risk into four alert states. Alerts are planned on site, through an LCD and a buzzer that do not depend on the network, and on an access-restricted dashboard served by the ESP32 over the local WLAN, without MQTT. Implementation status and test results are reported in this wiki as they become available.

---

## Estado del Challenge #2

Estado de cada página según su contenido actual. Leyenda: ✅ Completa: redactada para el Challenge #2; solo quedan resultados o evidencias que dependen de las pruebas · 🟡 En progreso: redactada para el Challenge #2, con datos de diseño aún pendientes · ⬜ Esqueleto: estructura creada, contenido por redactar · 🔴 Por reescribir: conserva el texto del Challenge #1 y no describe el prototipo actual.

### Componentes

| Componente | Estado |
| :--- | :--- |
| Wiki del Challenge #2 | En progreso (detalle por página abajo) |
| Repositorio de código | [IoT-Challenge2-UniSabana](https://github.com/Majo7-613/IoT-Challenge2-UniSabana): firmware de los pasos 1 a 5, frontend del tablero, prueba unitaria de la fusión, servidor simulado del tablero con sus capturas y proyecto de Wokwi |
| Firmware (ESP32 + FreeRTOS) | En desarrollo: pasos 1 a 5 de 6 implementados y compilados (tareas FreeRTOS, sensores, nivel, tendencia, VPD, ET0, fusión, LCD, buzzer, Wi-Fi, servidor web e histórico). Paso 6 (watchdog y robustez): No implementado en la entrega. Pendiente: pruebas en hardware |
| Simulación en Wokwi (ESP32) | Ejecutada en SIMULACIÓN el 05/10/2026: NORMAL, ADVERTENCIA, ALERTA (por UV y por temperatura y VPD), CRÍTICO y FALLA NIVEL observados; la falla del DHT22 con DHTesp se resolvió cambiando a la librería de Adafruit. Tablero servido por el ESP32 simulado y LCD capturados. Pendiente: enlace público |
| Prototipo integrado en carcasa | Pendiente: montaje (hasta el 08/10/2026) |
| Banco de pruebas | Pendiente: ejecución con el prototipo físico |
| Video del Challenge #2 | Pendiente: enlace |

### 1. Contextualización y Motivación

| Página | Estado | Qué falta |
| :--- | :--- | :--- |
| [1.1. Problemática en Sabana Centro](1.1.-Problemática-en-Sabana-Centro) | ✅ | — |
| [1.2. Justificación de la Solución IoT](1.2.-Justificación-de-la-Solución-IoT) | ✅ | — |
| [1.3. Pregunta Guía y Objetivos](1.3.-Pregunta-Guía-y-Objetivos) | ✅ | Resultado de cada meta, tras las pruebas |

### 2. Diseño de la Solución

| Página | Estado | Qué falta |
| :--- | :--- | :--- |
| [2.1. Requerimientos del Sistema](2.1.-Requerimientos-del-Sistema) | ✅ | Evidencia de verificación de cada requisito, tras las pruebas |
| [2.2. Restricciones de Diseño](2.2.-Restricciones-de-Diseño) | 🟡 | Umbrales de campo, dimensiones del montaje y cotización |
| [2.3. Criterios de Diseño](2.3.-Criterios-de-Diseño) | ✅ | Evidencia de verificación, tras las pruebas |
| [2.4. Arquitectura General](2.4.-Arquitectura-General) | 🟡 | Circuito de manejo del buzzer (2.7) |
| [2.5. Desarrollo Modular](2.5.-Desarrollo-Modular) | ✅ | — (paso 6: no implementado en la entrega) |
| [2.5.1. Sensores y Adquisición](2.5.1.-Sensores-y-Adquisición) | ✅ | Verificación en hardware y en Wokwi, tras las pruebas |
| [2.5.2. Procesamiento y Lógica de Fusión](2.5.2.-Procesamiento-y-Lógica-de-Fusión) | 🟡 | Geometría y umbrales de campo; verificación en el banco de pruebas |
| [2.5.3. Notificación y Alarma In Situ](2.5.3.-Notificación-y-Alarma-In-Situ) | 🟡 | Verificación en Wokwi y en hardware |
| [2.5.4. Tablero de Control Web](2.5.4.-Tablero-de-Control-Web) | 🟡 | Verificación en el hardware (tablero y control de acceso verificados en SIMULACIÓN) |
| [2.5.5. Concurrencia y Tiempo Real](2.5.5.-Concurrencia-y-Tiempo-Real) | 🟡 | Tiempos medidos (watchdog: no implementado en la entrega) |
| [2.6. Diagramas UML](2.6.-Diagramas-UML) | ✅ | Verificación de lo implementado, tras las pruebas |
| [2.7. Esquemático e Interconexiones Hardware](2.7.-Esquemático-e-Interconexiones-Hardware) | ⬜ | Esquemático y fotos del montaje |
| [2.8. Estándares de Ingeniería](2.8.-Estándares-de-Ingeniería) | ✅ | Evidencia de verificación, tras las pruebas |
| [2.9. Viabilidad de la Propuesta](2.9.-Viabilidad-de-la-Propuesta) | 🟡 | Cotizar ESP32, resistencia de 2 kΩ, caja, piezas impresas y alimentación |
| [2.10. Modelo de Negocio](2.10.-Modelo-de-Negocio) | 🟡 | Costo por nodo y validación con clientes |
| [2.11. Producto Terminado e Instalación](2.11.-Producto-Terminado-e-Instalación) | ⬜ | Producto terminado, tras el montaje |

### 3. Implementación y Prototipado

| Página | Estado | Qué falta |
| :--- | :--- | :--- |
| [3.1. Plataforma y Entorno de Desarrollo](3.1.-Plataforma-y-Entorno-de-Desarrollo) | 🟡 | Entorno de Pablo y Simón; librerías de la LCD y de JSON |
| [3.2. Implementación del Hardware](3.2.-Implementación-del-Hardware) | ⬜ | Montaje, mediciones y fotos |
| [3.3. Implementación del Software](3.3.-Implementación-del-Software) | 🟡 | Prueba unitaria del paso 3 (paso 6: no implementado en la entrega) |
| [3.4. Integración Hardware–Software](3.4.-Integración-Hardware-Software) | 🔴 | Reescritura tras la integración |
| [3.5. Entorno de Simulación Wokwi](3.5.-Entorno-de-Simulación-Wokwi) | 🟡 | Enlace público |

### 4. Banco de Pruebas y Validación Experimental

| Página | Estado | Qué falta |
| :--- | :--- | :--- |
| [4.1. Protocolo de Pruebas](4.1.-Protocolo-de-Pruebas) | 🟡 | Instrumentos disponibles (Simón) y aprobación de los criterios propuestos |
| [4.2. Calibración de Sensores](4.2.-Calibración-de-Sensores) | ⬜ | Matriz de pruebas y resultados |
| [4.3. Emulación Acelerada de Condiciones](4.3.-Emulación-Acelerada-de-Condiciones) | ⬜ | Matriz de pruebas y resultados |
| [4.4. Validación de la Fusión y los Umbrales](4.4.-Validación-de-la-Fusión-y-Umbrales) | 🟡 | Resultados en SIMULACIÓN; faltan las repeticiones y las pruebas en hardware |
| [4.5. Pruebas de Notificación: Alarma y Tablero](4.5.-Pruebas-de-Notificación-Alarma-y-Tablero) | 🟡 | Resultados en SIMULACIÓN; faltan el buzzer, las latencias y las pruebas en hardware |
| [4.6. Robustez y Control de Acceso](4.6.-Robustez-y-Control-de-Acceso) | 🟡 | Acceso verificado en SIMULACIÓN; faltan la pérdida de WLAN, el filtro de subred y la prueba de 24 h |
| [4.7. Repetibilidad, Precisión y Consumo](4.7.-Repetibilidad-Precisión-y-Consumo) | ⬜ | Matriz de pruebas y resultados |
| [4.8. Análisis de Resultados](4.8.-Análisis-de-Resultados) | ⬜ | Análisis, tras las pruebas |
| [4.9. Autoevaluación del Protocolo de Pruebas](4.9.-Autoevaluación-del-Protocolo) | ⬜ | Autoevaluación, tras las pruebas |

### 5. Innovación, Conclusiones y Trabajo Futuro

| Página | Estado | Qué falta |
| :--- | :--- | :--- |
| [5.1. Innovación de la Solución](5.1.-Innovación-de-la-Solución) | ✅ | Verificación de cada aporte, tras las pruebas |
| [5.2. Conclusiones](5.2.-Conclusiones) | ✅ | Conclusiones de resultados, tras las pruebas |
| [5.3. Retos Presentados](5.3.-Retos-Presentados) | 🟡 | Retos de hardware (Simón) y de firmware (Pablo) |
| [5.4. Limitaciones](5.4.-Limitaciones) | 🟡 | Decisión sobre la adaptación eléctrica del sensor de nivel |
| [5.5. Trabajo Futuro](5.5.-Trabajo-Futuro) | ✅ | — |

### 6. Gestión del Proyecto y Trabajo en Equipo

| Página | Estado | Qué falta |
| :--- | :--- | :--- |
| [6.1. Roles y Responsabilidades](6.1.-Roles-y-Responsabilidades) | 🟡 | Commits de Pablo y Simón desde sus cuentas |
| [6.2. Contribuciones Individuales](6.2.-Contribuciones-Individuales) | 🟡 | Demás aportes de Pablo y Simón con evidencia; commits propios |
| [6.3. Actas de Reunión y Coevaluación](6.3.-Actas-y-Coevaluación) | 🟡 | Participantes y coevaluación por completar |

### 7. Declaración de Uso de Inteligencia Artificial

| Página | Estado | Qué falta |
| :--- | :--- | :--- |
| [7.1. Herramientas de IA Consultadas](7.1.-Herramientas-de-IA-Consultadas) | 🟡 | Herramientas de Pablo y Simón; proporción del trabajo asistido |
| [7.2. Prompts e Instrucciones](7.2.-Prompts-e-Instrucciones) | 🟡 | Ejemplos de Pablo y Simón |
| [7.3. Validación de las Respuestas](7.3.-Validación-de-las-Respuestas) | 🟡 | Prácticas de validación de Pablo y Simón |

### 8. Mejoras, 9. Anexos y Referencias

| Página | Estado | Qué falta |
| :--- | :--- | :--- |
| [8. Mejoras respecto al Challenge #1](8.-Mejoras-respecto-al-Challenge-1) | 🟡 | Evidencia de H3, H4, H7 y H11, tras las pruebas, el montaje y las actas |
| [9. Anexos: código, esquemáticos y datos](9.-Anexos) | 🟡 | Esquemático, CAD, datos de pruebas, registros de Wokwi y video |
| [Referencias Bibliográficas](Referencias-Bibliográficas) | ✅ | Se amplía con cada página nueva |

## Estructura de la documentación

La Wiki sigue el orden de los entregables del enunciado. El video (ítem 8) y la simulación en Wokwi (ítem 10) se enlazan desde esta página.

| Ítem del enunciado | Sección de la Wiki |
| :--- | :--- |
| 1. Resumen, motivación, justificación y estructura | Esta página y capítulo 1 |
| 2. Solución propuesta | Capítulo 2 |
| 3. Configuración experimental, banco de pruebas, resultados y análisis | Capítulos 3 y 4 (4.1 a 4.8) |
| 4. Autoevaluación del protocolo de pruebas | 4.9 |
| 5. Conclusiones, retos, trabajo futuro y referencias | Capítulo 5 y Referencias |
| 6. Mejoras respecto al Challenge #1 | Capítulo 8 |
| 7. Anexos | Capítulo 9 |
| 8. Video | Enlace en [Entregables](#entregables) |
| 9. Roles, actividades y contribuciones | Capítulo 6 |
| 10. Simulación en Wokwi | Enlace en [Entregables](#entregables) y sección 3.5 |
| 11. Declaración de uso de IA | Capítulo 7 |

---

## Integrantes del Equipo

| Integrante | Rol principal | GitHub |
| :--- | :--- | :--- |
| **Simón Martínez García** | Todo el hardware | [@simonmartinezunisabana](https://github.com/simonmartinezunisabana) |
| **Pablo Andrés Tamayo González** | Todo el software; coordina la carcasa y el modelo 3D | [@ItsN3M3515](https://github.com/ItsN3M3515) |
| **María José Almanza Caviedes** | Documentación y Wiki, frontend del tablero web, modelo de negocio y datos IDEAM | [@Majo7-613](https://github.com/Majo7-613) |

Versión evaluada del Challenge #1: [Wiki del Challenge #1](https://github.com/Majo7-613/IoT-Challenge1-UniSabana/wiki). Las correcciones frente a esa entrega están en el [capítulo 8](8.-Mejoras-respecto-al-Challenge-1).