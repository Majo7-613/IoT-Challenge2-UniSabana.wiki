# Monitoreo IoT de Recursos Hídricos en Sabana Centro

## Resumen General

Proyecto desarrollado para la asignatura de **Internet de las Cosas** de la Universidad de La Sabana, periodo 2026-2.

El proyecto propone el desarrollo de un prototipo funcional de un sistema IoT de bajo costo para monitorear la disponibilidad y escasez de agua en puntos críticos de suministro y almacenamiento de la región Sabana Centro, Cundinamarca, y generar alertas tempranas ante condiciones peligrosas de desabastecimiento o sequía.

---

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
- [4.6. Resultados](4.6.-Resultados)
- [4.7. Análisis de Resultados](4.7.-Análisis-de-Resultados)
- [4.8. Autoevaluación](4.8.-Autoevaluación)

### 5. Innovación, Conclusiones y Trabajo Futuro

- [5.1. Innovación de la Solución](5.1.-Innovación-de-la-Solución)
- [5.2. Conclusiones](5.2.-Conclusiones)
- [5.3. Retos Presentados](5.3.-Retos-Presentados)
- [5.4. Limitaciones](5.4.-Limitaciones)
- [5.5. Trabajo Futuro](5.5.-Trabajo-Futuro)

### 6. Gestión del Proyecto y Aprendizaje

- [6.1. Roles y Responsabilidades](6.1.-Roles-y-Responsabilidades)
- [6.2. Contribuciones Individuales](6.2.-Contribuciones-Individuales)
- [6.3. Actas de Reunión](6.3.-Actas-de-Reunión)
- [6.4. Nuevo Conocimiento Adquirido](6.4.-Nuevo-Conocimiento-Adquirido)

### 7. Declaración de Uso de Inteligencia Artificial

- [7.1. Herramientas de IA Consultadas](7.1.-Herramientas-de-IA-Consultadas)
- [7.2. Prompts e Instrucciones](7.2.-Prompts-e-Instrucciones)
- [7.3. Validación de las Respuestas](7.3.-Validación-de-las-Respuestas)

### 8. Anexos y Recursos

- [8.1. Código Fuente Documentado](8.1.-Código-Fuente-Documentado)
- [8.2. Esquemáticos](8.2.-Esquemáticos)
- [8.3. Video Demostrativo](8.3.-Video-Demostrativo)
- [8.4. Material Complementario](8.4.-Material-Complementario)

### Referencias

- [Referencias Bibliográficas](Referencias-Bibliográficas)

---

## Integrantes del Equipo

- **Simon Martínez** — Líder de Hardware y Embebidos
- **Pablo Tamayo** — Líder de Software y Lógica de Fusión
- **María José Almanza** — Líder de Documentación, Wiki y Modelo de Negocio

---

## Información de la Entrega

- **Docente:** @afbeltranp
- **Fecha límite de entregables no tangibles:** 22 de agosto de 2026
- **Sustentación:** 24 o 27 de agosto de 2026
- **Simulación:** Wokwi