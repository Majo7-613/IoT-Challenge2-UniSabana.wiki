# Monitoreo IoT de Recursos Hídricos en Sabana Centro

## Resumen General

Proyecto desarrollado para la asignatura de **Internet de las Cosas** (Universidad de La Sabana, periodo 2026-2).  
El sistema monitorea en tiempo real el nivel de agua y variables meteorológicas críticas en la región de Sabana Centro para prevenir y alertar ante crisis de desabastecimiento hídrico causadas por el Fenómeno de El Niño.

---

## Índice General de la Documentación

### 1. Contextualización y Motivación

- [1.1. Descripción de la Problemática en Sabana Centro](1.1.-Descripción-de-la-Problemática-en-Sabana-Centro)
- [1.2. Justificación de la Solución IoT](1.2.-Justificación-de-la-Solución-IoT)
- [1.3. Pregunta Guía y Objetivos del Reto](1.3.-Pregunta-Guía-y-Objetivos-del-Reto)

### 2. Solución Propuesta y Arquitectura

- [2.1. Análisis de Restricciones de Diseño](2.1.-Análisis-de-Restricciones-de-Diseño)
- [2.2. Arquitectura General del Sistema](2.2.-Arquitectura-General-del-Sistema)
- [2.3. Desarrollo Teórico Modular y Criterios de Diseño](2.3.-Desarrollo-Teórico-Modular-y-Criterios-de-Diseño)
  - [2.3.1. Módulo de Sensores y Adquisición](2.3.1.-Módulo-de-Sensores-y-Adquisición)
  - [2.3.2. Módulo de Procesamiento y Lógica de Fusión](2.3.2.-Módulo-de-Procesamiento-y-Lógica-de-Fusión)
  - [2.3.3. Módulo de Notificación y Alarma In Situ](2.3.3.-Módulo-de-Notificación-y-Alarma-In-Situ)
- [2.4. Diagramas UML de la Solución](2.4.-Diagramas-UML-de-la-Solución)
- [2.5. Esquemático Eléctrico e Interconexiones Hardware](2.5.-Esquemático-Eléctrico-e-Interconexiones-Hardware)
- [2.6. Estándares de Ingeniería Aplicados](2.6.-Estándares-de-Ingeniería-Aplicados)
- [2.7. Modelo de Negocio y Viabilidad de la Propuesta](2.7.-Modelo-de-Negocio-y-Viabilidad-de-la-Propuesta)

### 3. Configuración Experimental y Resultados

- [3.1. Entorno de Simulación (Wokwi)](3.1.-Entorno-de-Simulación-Wokwi)
- [3.2. Pruebas de Funcionamiento y Análisis de Sensores](3.2.-Pruebas-de-Funcionamiento-y-Análisis-de-Sensores)
- [3.3. Validación del Algoritmo de Fusión de Datos](3.3.-Validación-del-Algoritmo-de-Fusión-de-Datos)

### 4. Protocolo de Pruebas y Autoevaluación

- [4.1. Matriz del Protocolo de Pruebas](4.1.-Matriz-del-Protocolo-de-Pruebas)
- [4.2. Autoevaluación del Desempeño del Prototipo](4.2.-Autoevaluación-del-Desempeño-del-Prototipo)

### 5. Conclusiones y Trabajo Futuro

- [5.1. Conclusiones Principales](5.1.-Conclusiones-Principales)
- [5.2. Retos Presentados Durante el Desarrollo](5.2.-Retos-Presentados-Durante-el-Desarrollo)
- [5.3. Recomendaciones y Trabajo Futuro](5.3.-Recomendaciones-y-Trabajo-Futuro)

### 6. Declaración de Uso de Inteligencia Artificial

- [6.1. Herramientas de IA Consultadas](6.1.-Herramientas-de-IA-Consultadas)
- [6.2. Registro de Prompts e Instrucciones Transcritas](6.2.-Registro-de-Prompts-e-Instrucciones-Transcritas)
- [6.3. Protocolo de Validación Aplicado por el Equipo](6.3.-Protocolo-de-Validación-Aplicado-por-el-Equipo)

### 7. Anexos y Recursos

- [7.1. Código Fuente Documentado](7.1.-Código-Fuente-Documentado)
- [7.2. Video Demostrativo (5 min)](7.2.-Video-Demostrativo-5-min)
- [7.3. Gestión del Equipo y Roles (Trello/Planner)](7.3.-Gestión-del-Equipo-y-Roles-Trello-Planner)

---

## Integrantes del Equipo

- **Simon Martínez** — *Líder de Hardware y Embebidos*
- **Pablo Tamayo** — *Líder de Software y Lógica de Fusión*
- **María José Almanza** — *Líder de Documentación, Wiki y Modelo de Negocio*

---

- **Docente:** @afbeltranp
- **Fecha de entrega:** Agosto 22, 2026
- **Enlace de simulación Wokwi:** [Ver Proyecto Interactivo en Wokwi](https://wokwi.com)