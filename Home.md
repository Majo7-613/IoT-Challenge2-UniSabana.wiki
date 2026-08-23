# Monitoreo IoT de Recursos Hídricos en Sabana Centro

[![Arduino](https://img.shields.io/badge/Arduino-Uno%20Rev3-blue.svg)](https://www.arduino.cc/)
[![Simulator](https://img.shields.io/badge/Simulator-Wokwi-green.svg)](https://wokwi.com/projects/472250973807048705)

Sistema embebido de bajo costo para el monitoreo ambiental e hídrico local en la región de Sabana Centro, desarrollado sobre la plataforma Arduino Uno (ATmega328P) con operación 100% *offline*. Proyecto desarrollado para el **Challenge #1** del curso de IoT en la Universidad de La Sabana.


## Simulación - Wokwi

**[Simulación en Wokwi](https://wokwi.com/projects/472250973807048705)**


## Índice General

### 1. Contextualización y Motivación

- [1.1. Problemática en Sabana Centro](1.1.-Problemática-en-Sabana-Centro)
- [1.2. Justificación de la Solución IoT](1.2.-Justificación-de-la-Solución-IoT)
- [1.3. Pregunta Guía y Objetivos](1.3.-Pregunta-Guía-y-Objetivos)

### 2. Diseño de la Solución

- [2.1. Requerimientos del Sistema](2.1.-Requerimientos-del-Sistema)
- [2.2. Restricciones de Diseño](2.2.-Restricciones-de-Diseño)
- [2.3. Criterios de Diseño](2.3.-Criterios-de-Diseño)
- [2.4. Arquitectura General](2.4.-Arquitectura-General)
- [2.5. Desarrollo Modular](2.5.-Desarrollo-Modular)
  - [2.5.1. Sensores y Adquisición](2.5.1.-Sensores-y-Adquisición)
  - [2.5.2. Procesamiento y Lógica de Fusión](2.5.2.-Procesamiento-y-Lógica-de-Fusión)
  - [2.5.3. Notificación y Alarma In Situ](2.5.3.-Notificación-y-Alarma-In-Situ)
- [2.6. Diagramas UML](2.6.-Diagramas-UML)
- [2.7. Esquemático e Interconexiones Hardware](2.7.-Esquemático-e-Interconexiones-Hardware)
- [2.8. Estándares de Ingeniería](2.8.-Estándares-de-Ingeniería)
- [2.9. Viabilidad de la Propuesta](2.9.-Viabilidad-de-la-Propuesta)
- [2.10. Modelo de Negocio](2.10.-Modelo-de-Negocio)

### 3. Implementación y Prototipado

- [3.1. Plataforma y Entorno de Desarrollo](3.1.-Plataforma-y-Entorno-de-Desarrollo)
- [3.2. Implementación del Hardware](3.2.-Implementación-del-Hardware)
- [3.3. Implementación del Software](3.3.-Implementación-del-Software)
- [3.4. Integración Hardware–Software](3.4.-Integración-Hardware-Software)
- [3.5. Entorno de Simulación Wokwi](3.5.-Entorno-de-Simulación-Wokwi)

### 4. Validación Experimental

- [4.1. Protocolo de Pruebas](4.1.-Protocolo-de-Pruebas)
- [4.2. Pruebas de Sensores](4.2.-Pruebas-de-Sensores)
- [4.3. Pruebas de Procesamiento y Fusión](4.3.-Pruebas-de-Procesamiento-y-Fusión)
- [4.4. Pruebas de Alarmas](4.4.-Pruebas-de-Alarmas)
- [4.5. Pruebas del Sistema Integrado](4.5.-Pruebas-del-Sistema-Integrado)
- [4.6. Análisis de Resultados](4.6.-Análisis-de-Resultados)
- [4.7. Autoevaluación](4.7.-Autoevaluación)

### 5. Innovación, Conclusiones y Trabajo Futuro

- [5.1. Innovación de la Solución](5.1.-Innovación-de-la-Solución)
- [5.2. Conclusiones](5.2.-Conclusiones)
- [5.3. Retos Presentados](5.3.-Retos-Presentados)
- [5.4. Limitaciones](5.4.-Limitaciones)
- [5.5. Trabajo Futuro](5.5.-Trabajo-Futuro)

### 6. Gestión del Proyecto y Aprendizaje

- [6.1. Roles y Responsabilidades](6.1.-Roles-y-Responsabilidades)
- [6.2. Contribuciones Individuales](6.2.-Contribuciones-Individuales)

### 7. Declaración de Uso de Inteligencia Artificial

- [7.1. Herramientas de IA Consultadas](7.1.-Herramientas-de-IA-Consultadas)
- [7.2. Prompts e Instrucciones](7.2.-Prompts-e-Instrucciones)
- [7.3. Validación de las Respuestas](7.3.-Validación-de-las-Respuestas)

### Referencias

- [Referencias Bibliográficas](Referencias-Bibliográficas)

---

## Integrantes del Equipo

* **Simón Martínez García** — Líder de Hardware y Embebidos
* **Pablo Andrés Tamayo González** — Líder de Software y Lógica de Fusión
* **María José Almanza Caviedes** — Líder de Documentación, Wiki y Modelo de Negocio