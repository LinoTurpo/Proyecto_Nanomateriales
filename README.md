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

<p align="center">
  <img src="Optica%20y%20Materiales/Esquema%20-%20sistema%20optico.jpeg" alt="Esquema del sistema óptico" width="550">
  <br>
  <em>Esquema preliminar del sistema óptico.</em>
</p>

---

## 🛠️ Estructura del repositorio

```
.
├── Documentacion General/
│   ├── Introduccion.md                                      # Introducción y referencias [1]-[5]
│   ├── Ruteo.md                                             # Protocolo de construcción, BOM y pruebas
│   └── Documentación y Metodología Integral del Proyecto.pdf
├── Estado del Arte/
│   ├── estado del arte 01.pdf
│   └── estado del arte 02.docx
├── Firmware y Electronica/
│   ├── Estado de arte - Litografia_Firmware_Electronica.pdf # Artículo del banco HIL
│   ├── script_python.py                                     # Imagen binaria -> G-Code
│   ├── cuadrado.png                                         # Patrón de prueba
│   └── patron_litografia.gcode                              # Salida de ejemplo
├── imagenes/
│   ├── lino mario turpo chipana.jpeg
│   ├── ponce de leon.jpeg
│   ├── integrante.jpeg
│   ├── erick.jpeg
│   └── brunno.jpeg
├── mecanica/
│   └── Informe_Estado_del_Arte_Mecanica.pdf                 # Mecanismo XY con lectoras DVD
├── Optica y Materiales/
│   ├── Esquema - sistema optico.jpeg
│   ├── Etapa 01 ... Control y Potencia HV (ESP32 - Elevador 10kV).pdf
│   ├── Etapa 02 ... Resonador Planar Blumlein.pdf
│   └── Etapa 03 ... Espejos Ópticos.pdf
├── LICENSE
└── README.md
```

---

## 🚀 Inicio rápido: generador de G-Code

El script de `Firmware y Electronica/` convierte una imagen en blanco y negro en una lista de comandos G-Code. **Es una versión inicial:** genera solo movimientos `G1` y todavía no controla el láser ni envía datos por serial.

**Requisitos:** Python 3 y las librerías `opencv-python` y `pyserial` (el script importa `serial` aunque aún no lo usa).

```bash
pip install opencv-python pyserial
cd "Firmware y Electronica"
python script_python.py
```

**Qué hace, paso a paso:**
1. Lee `cuadrado.png` en escala de grises y la binariza con umbral 127.
2. Recorre cada píxel; si es negro (valor 0), calcula su posición con la resolución `0.01 mm` (10 µm por píxel).
3. Escribe un comando `G1 X.. Y..` por píxel negro, con 3 decimales.
4. Guarda el resultado en `patron_litografia.gcode`.

**Ejemplo.** El píxel de la columna 283 y la fila 78 produce `G1 X2.830 Y0.780`, porque `283 × 0.01 = 2.83 mm` y `78 × 0.01 = 0.78 mm`.

<p align="center">
  <img src="Firmware%20y%20Electronica/cuadrado.png" alt="Patrón de prueba cuadrado" width="220">
  <br>
  <em>Patrón de entrada de ejemplo (<code>cuadrado.png</code>).</em>
</p>

---

## ⚖️ Decisiones de diseño pendientes

Los documentos del repositorio describen alternativas distintas. Estas son las decisiones que aún deben fijarse y registrarse.

| Tema | Alternativas documentadas | Estado |
|---|---|---|
| **Fuente láser** | Diodo de 405 nm (README histórico, `Ruteo.md`, firmware) frente a láser TEA de N₂ de 337 nm (carpeta Óptica y documentación integral) | ❓ Por definir |
| **Mecanismo XY** | NEMA 17 + husillos T8 + V-Slot (`Ruteo.md`); platinas con tornillos micrométricos (documentación integral); lectoras de DVD (informe de mecánica) | ❓ Por definir; el informe de mecánica adopta las lectoras de DVD |
| **Controlador** | ESP32 (firmware validado) frente a Arduino Uno + CNC Shield (proyecto de referencia del mecanismo DVD) | ❓ Por definir |

> El presupuesto de ~S/ 640 de `Ruteo.md` corresponde al diseño con NEMA 17 y husillos T8; debe actualizarse cuando se defina el mecanismo.

---

## 🦺 Seguridad

- **Alta tensión.** La etapa HV trabaja a 10 kV y el láser TEA a 25–30 kV. Descarga siempre los condensadores (resistencias *bleeder*), trabaja con tierra común y nunca manipules el circuito energizado.
- **Radiación láser.** El diodo de 405 nm y la emisión UV del láser TEA pueden dañar la vista. Usa gafas de protección con la densidad óptica adecuada (el BOM prevé lentes OD4+ para 405 nm) y no mires el haz directo ni su reflexión.
- **Química y mecánica.** Usa guantes y gafas con los reactivos de revelado y de pulido, y mantén ventilación.
- **Trabajo en equipo.** No trabajes solo con alta tensión ni con el láser activo.

Este repositorio es de carácter académico y no sustituye la supervisión del laboratorio ni sus normas de seguridad.

---

## 🧩 Marco conceptual y referencias

La litografía láser transfiere un patrón geométrico a un sustrato recubierto con fotorresina mediante un haz láser enfocado. El sistema se apoya en:

- **Óptica de formación de imagen:** enfoque, difracción y límite de resolución.
- **Posicionamiento de precisión:** control de movimiento en ejes X–Y.
- **Litografía directa sin máscara (*maskless*)**, que evita máscaras físicas costosas.
- **Validación Hardware-in-the-Loop (HIL):** probar el firmware y el protocolo serial con actuadores económicos antes de energizar el láser y la óptica.

**Libros de cabecera**
- E. Hecht, *Optics*.
- H. J. Levinson, *Principles of Lithography*.

Las referencias de la introducción están en [`Introduccion.md`](Documentacion%20General/Introduccion.md); cada informe incluye su propia bibliografía.

---

## 👥 Autores

Estudiantes de Ingeniería Física, Universidad Nacional de Ingeniería (UNI).

<table>
  <tr>
    <td align="center">
      <img src="<img width="864" height="1536" alt="lino mario turpo chipana" src="https://github.com/user-attachments/assets/9dd09373-31a1-46cf-9eb0-9180532ba673" />
" width="120" height="120" alt="Lino Mario Turpo Chipana"/><br />
      <b>Lino Mario Turpo Chipana</b><br />
      <sub>Gestor del proyecto y documentación</sub>
    </td>
    <td align="center">
      <img src="imagenes/ponce%20de%20leon.jpeg" width="120" height="120" alt="Fabio Ponce de León Cabezas"/><br />
      <b>Fabio Ponce de León Cabezas</b><br />
      <sub>Hardware y mecánica</sub>
    </td>
    <td align="center">
      <img src="imagenes/integrante.jpeg" width="120" height="120" alt="Julio Sebastián Díaz Coloma"/><br />
      <b>Julio Sebastián Díaz Coloma</b><br />
      <sub>Software</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="imagenes/erick.jpeg" width="120" height="120" alt="Herick Eduardo Quispe Quispe"/><br />
      <b>Herick Eduardo Quispe Quispe</b><br />
      <sub>Firmware y electrónica</sub>
    </td>
    <td align="center">
      <img src="imagenes/brunno.jpeg" width="120" height="120" alt="Bruno Nicolás Palomino Luyo"/><br />
      <b>Bruno Nicolás Palomino Luyo</b><br />
      <sub>Óptica y materiales</sub>
    </td>
    <td></td>
  </tr>
</table>

---

## 📄 Licencia

Distribuido bajo la licencia **MIT**. Consulta el archivo [`LICENSE`](LICENSE).
