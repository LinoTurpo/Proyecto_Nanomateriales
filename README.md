# Sistema de Litografía Láser de Bajo Costo para Investigación

![Estado](https://img.shields.io/badge/estado-prueba%20de%20concepto-orange)
![Licencia](https://img.shields.io/badge/licencia-MIT-blue)
![Institución](https://img.shields.io/badge/UNI-Ingenier%C3%ADa%20F%C3%ADsica-red)

Proyecto de Ingeniería Física de la **Universidad Nacional de Ingeniería (UNI), Lima, Perú**, para desarrollar un sistema de litografía láser sin máscara (*maskless*) accesible, orientado a investigación y docencia.

> ⚠️ **Seguridad.** Este proyecto involucra alta tensión (10 kV en la etapa de control HV; 25–30 kV en el láser TEA), radiación láser UV/azul y reactivos químicos. Lee la sección [Seguridad](#-seguridad) antes de replicar cualquier parte.

---

## 📑 Contenido

1. [Problemática y objetivo](#-problemática-y-objetivo)
2. [Estado del proyecto](#-estado-del-proyecto)
3. [Estructura del repositorio](#-estructura-del-repositorio)
4. [Inicio rápido](#-inicio-rápido-generador-de-g-code)
5. [Decisiones de diseño pendientes](#-decisiones-de-diseño-pendientes)
6. [Seguridad](#-seguridad)
7. [Marco conceptual y referencias](#-marco-conceptual-y-referencias)
8. [Autores](#-autores)
9. [Licencia](#-licencia)

---

## 📌 Problemática y objetivo

En el Perú existe una carencia significativa de instrumentación especializada para **litografía láser** en investigación de ciencia de materiales y microfabricación. Esto limita:

- El desarrollo de líneas de investigación en microfabricación en universidades y centros nacionales.
- La formación práctica de estudiantes e investigadores en fabricación a microescala.
- La independencia tecnológica, pues los equipos comerciales se importan a un costo alto para la mayoría de laboratorios universitarios.

**Objetivo general.** Desarrollar un sistema de litografía láser **accesible y especializado**, con un costo significativamente menor al de los equipos comerciales, sin sacrificar la precisión necesaria para aplicaciones de investigación.

**Aplicaciones previstas:** sensores microestructurados, procesamiento de semiconductores para investigación, circuitos y microcircuitos personalizados.

---

## 🚧 Estado del proyecto

> **Fase inicial / prueba de concepto.** El objetivo actual no es un instrumento de precisión terminado, sino validar el principio de funcionamiento con componentes básicos y accesibles antes de iterar hacia versiones más precisas.

### Objetivos específicos

| Objetivo | Estado | Evidencia |
|---|---|---|
| Diseñar la arquitectura óptica y mecánica | 🟡 En curso | [Óptica y Materiales](Optica%20y%20Materiales/), [Mecánica](mecanica/) |
| Implementar el sistema de control (firmware y software) | 🟡 En curso: banco de pruebas HIL validado con LED y servos | [Firmware y Electrónica](Firmware%20y%20Electronica/) |
| Caracterizar resolución espacial y repetibilidad | 🔴 Pendiente | Protocolo en [`Ruteo.md`](Documentacion%20General/Ruteo.md) |
| Validar con casos reales de fabricación | 🔴 Pendiente | — |
| Documentar el proceso para su réplica | 🟡 En curso | Este repositorio |

### Estado por módulo

| Módulo | Qué existe hoy | Qué falta |
|---|---|---|
| **Firmware y electrónica** | Etapa de control HV de 10 kV con ESP32; banco HIL con ESP32, 2 servos SG90 y LED; Gemelo Digital en Python | Subir el código fuente del firmware C++ y de la interfaz gráfica; migrar a NEMA 17 + TMC2209 o a lectoras DVD |
| **Mecánica** | Informe de estado del arte y adopción de un mecanismo XY basado en lectoras de DVD | Medir pasos por mm, holgura, repetibilidad y ortogonalidad del prototipo |
| **Óptica y materiales** | Tres etapas documentadas del láser TEA de N₂: control HV, resonador Blumlein y espejos ópticos | Integrar con el sistema de posicionamiento; definir la fuente láser final |
| **Software** | Script de binarización de imagen a G-Code | Añadir `G0`, control del láser y envío serial al microcontrolador |

---

## 🛠️ Estructura del repositorio
