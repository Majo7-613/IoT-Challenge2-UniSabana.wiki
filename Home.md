# Monitoreo IoT de Recursos Hídricos en Sabana Centro

## Resumen General
Proyecto desarrollado para la asignatura de **Internet de las Cosas** (Universidad de La Sabana, periodo 2026-2).  
El sistema monitorea en tiempo real el nivel de agua y variables meteorológicas críticas en la región de Sabana Centro para prevenir y alertar ante crisis de desabastecimiento hídrico causadas por el Fenómeno de El Niño.

---

## Índice General de la Documentación

### [1. Contextualización y Motivación](#1-contextualización-y-motivación)
* [1.1. Descripción de la Problemática en Sabana Centro](#11-descripción-de-la-problemática-en-sabana-centro) *(Fenómeno de El Niño y riesgo de escasez)*
* [1.2. Justificación de la Solución IoT](#12-justificación-de-la-solución-iot)
* [1.3. Pregunta Guía y Objetivos del Reto](#13-pregunta-guía-y-objetivos-del-reto)

### [2. Solución Propuesta y Arquitectura](#2-solución-propuesta-y-arquitectura)
* [2.1. Análisis de Restricciones de Diseño](#21-análisis-de-restricciones-de-diseño) *(Técnicas, económicas, ambientales, sin redes convencionales)*
* [2.2. Arquitectura General del Sistema](#22-arquitectura-general-del-sistema) *(Diagrama de bloques de hardware y software)*
* [2.3. Desarrollo Teórico Modular y Criterios de Diseño](#23-desarrollo-teórico-modular-y-criterios-de-diseño)
  * [2.3.1. Módulo de Sensores y Adquisición](#231-módulo-de-sensores-y-adquisición)
  * [2.3.2. Módulo de Procesamiento y Lógica de Fusión](#232-módulo-de-procesamiento-y-lógica-de-fusión)
  * [2.3.3. Módulo de Notificación y Alarma In Situ](#233-módulo-de-notificación-y-alarma-in-situ) *(Visual y sonora)*
* [2.4. Diagramas UML de la Solución](#24-diagramas-uml-de-la-solución) *(Casos de uso, clases / estados de los módulos software)*
* [2.5. Esquemático Eléctrico e Interconexiones Hardware](#25-esquemático-eléctrico-e-interconexiones-hardware)
* [2.6. Estándares de Ingeniería Aplicados](#26-estándares-de-ingeniería-aplicados)
* [2.7. Modelo de Negocio y Viabilidad de la Propuesta](#27-modelo-de-negocio-y-viabilidad-de-la-propuesta)

### [3. Configuración Experimental y Resultados](#3-configuración-experimental-y-resultados)
* [3.1. Entorno de Simulación (Wokwi)](#31-entorno-de-simulación-wokwi) *(Enlace al proyecto interactivo y diagramas)*
* [3.2. Pruebas de Funcionamiento y Análisis de Sensores](#32-pruebas-de-funcionamiento-y-análisis-de-sensores)
* [3.3. Validación del Algoritmo de Fusión de Datos](#33-validación-del-algoritmo-de-fusión-de-datos)

### [4. Protocolo de Pruebas y Autoevaluación](#4-protocolo-de-pruebas-y-autoevaluación)
* [4.1. Matriz del Protocolo de Pruebas](#41-matriz-del-protocolo-de-pruebas)
* [4.2. Autoevaluación del Desempeño del Prototipo](#42-autoevaluación-del-desempeño-del-prototipo)

### [5. Conclusiones y Trabajo Futuro](#5-conclusiones-y-trabajo-futuro)
* [5.1. Conclusiones Principales](#51-conclusiones-principales)
* [5.2. Retos Presentados Durante el Desarrollo](#52-retos-presentados-durante-el-desarrollo)
* [5.3. Recomendaciones y Trabajo Futuro](#53-recomendaciones-y-trabajo-futuro)

### [6. Declaración de Uso de Inteligencia Artificial](#6-declaración-de-uso-de-inteligencia-artificial) *(Obligatorio)*
* [6.1. Herramientas de IA Consultadas](#61-herramientas-de-ia-consultadas)
* [6.2. Registro de Prompts e Instrucciones Transcritas](#62-registro-de-prompts-e-instrucciones-transcritas)
* [6.3. Protocolo de Validación Aplicado por el Equipo](#63-protocolo-de-validación-aplicado-por-el-equipo)

### [7. Anexos y Recursos](#7-anexos-y-recursos)
* [7.1. Código Fuente Documentado](#71-código-fuente-documentado)
* [7.2. Video Demostrativo (5 min)](#72-video-demostrativo-5-min)
* [7.3. Gestión del Equipo y Roles (Trello/Planner)](#73-gestión-del-equipo-y-roles-trelloplanner)

---

## Integrantes del Equipo
* **Simon Martínez** — *Líder de Hardware y Embebidos*
* **Pablo Tamayo** — *Líder de Software y Lógica de Fusión*
* **María José Almanza** — *Líder de Documentación, Wiki y Modelo de Negocio*

---
* **Docente:** @afbeltranp  
* **Fecha de entrega:** Agosto 22, 2026  
* **Enlace de simulación Wokwi:** [Ver Proyecto Interactivo en Wokwi](https://wokwi.com) *(Reemplazar con su URL de Wokwi)*