# Problemática
En la Universidad Nacional de Colombia, sede Bogotá, los estudiantes universitarios se enfrentan a diferentes dificultades durante sus procesos de aprendizaje, especialmente al momento de estudiar, memorizar grandes cantidades de información y mantener la concentración durante sus jornadas académicas.

Una de las dificultades identificadas es la falta de herramientas prácticas que permitan a los estudiantes conocer y aplicar diferentes técnicas de memorización y métodos de estudio que faciliten la adquisición de conocimientos.

En muchas ocasiones, los estudiantes recurren a métodos tradicionales de estudio sin conocer otras estrategias que podrían ayudarles a aprovechar mejor su tiempo y organizar sus procesos de aprendizaje.

Esta situación puede influir en su desempeño académico, por lo que surge la necesidad de desarrollar una herramienta tecnológica que les proporcione alternativas para fortalecer sus habilidades de aprendizaje.

# Objetivos

## General

Investigar y evaluar los componentes necesarios para el desarrollo del prototipo S.E.J.K., mediante la búsqueda de información técnica y el análisis de costos, con el
fin de determinar la viabilidad de implementar una versión física basada en Arduino y
una aplicación para dispositivos móviles, o priorizar únicamente la versión móvil
según los recursos disponibles.

## Específicos

* Identificar los componentes electrónicos necesarios para la construcción del dispositivo físico, considerando sus características técnicas y compatibilidad.
* Consultar y comparar los precios de los componentes para establecer un presupuesto aproximado del prototipo.
* Evaluar la viabilidad económica y técnica de desarrollar ambas versiones del proyecto: el dispositivo físico y la aplicación móvil.
* Definir la alternativa de desarrollo más adecuada de acuerdo con los recursos disponibles, procurando cumplir con el propósito de S.E.J.K.

# Alcance

El producto mínimo viable de S.E.J.K. consiste en desarrollar una primera versión funcional de su sistema de enseñanza y entrenamiento de habilidades de aprendizaje, mediante una aplicación móvil y un dispositivo electrónico basado en Arduino.

El propósito de esta primera versión es demostrar la viabilidad de integrar herramientas educativas digitales con un dispositivo electrónico de interacción.

## Alcance de la aplicación móvil

Para la primera versión de la aplicación se contempla:
* Una interfaz de presentación del proyecto.
* Un personaje animado que guíe al usuario.
* Videos interactivos de enseñanza.
* Explicaciones sobre técnicas de memorización.
* Enseñanza de asociaciones inverosímiles.
* Orientaciones sobre lectura fotográfica.
* Explicaciones de los entrenamientos de memoria.
* Tutoriales sobre el funcionamiento de la aplicación.

## Alcance del dispositivo electrónico

Para la primera versión del dispositivo electrónico se contempla:
* Integración de una placa Arduino.
* Incorporación de una pantalla a color.
* Desarrollo de una interfaz gráfica.
* Programación de las funciones básicas que se definan para el dispositivo.
* Integración y comprobación de los componentes electrónicos.

## Aspectos que quedan fuera del alcance inicial

El proyecto se concentra en demostrar el funcionamiento de sus dos versiones como
prototipos.

Por lo tanto, no contempla inicialmente el desarrollo de una plataforma educativa comercial completa ni la implementación de todas las funcionalidades que podrían incorporarse en versiones posteriores.



# Roadmap — Desarrollo del proyecto SEJK

## Descripción general

La ruta de desarrollo del proyecto SEJK documenta la evolución del sistema electrónico, desde la primera versión funcional basada en un LED hasta la segunda versión, que incorpora un sistema de audio. El proceso incluye el diseño electrónico, la elaboración de la PCB, la programación del microcontrolador, las pruebas de funcionamiento y la documentación técnica.

## Etapas de desarrollo

### 1. Diseño inicial — Versión 1.0 LED

**Objetivo:** desarrollar un circuito electrónico capaz de controlar un LED como elemento de salida.

- [x] Definición de la función principal del circuito.
- [x] Elaboración del diagrama eléctrico.
- [x] Diseño de la PCB en KiCad.
- [x] Generación de los archivos de fabricación.
- [x] Desarrollo del programa para el ESP32.
- [x] Ensamblaje y comprobación del funcionamiento del LED.

**Resultado:** primera versión del sistema electrónico con control de iluminación.

### 2. Ampliación del sistema — Versión 2.0 LED + Audio

**Objetivo:** ampliar las capacidades de la versión inicial mediante la incorporación de un sistema de audio.

- [x] Adaptación del diseño electrónico para integrar el altavoz.
- [x] Actualización del esquema eléctrico.
- [x] Diseño de la nueva PCB en KiCad.
- [x] Generación de los archivos Gerber para fabricación.
- [x] Actualización del programa para integrar las funciones de LED y audio.
- [x] Fabricación y ensamblaje de la PCB.
- [x] Pruebas de funcionamiento del LED y del altavoz.

**Resultado:** versión 2.0 ensamblada y con funcionamiento comprobado de las dos salidas.

### 3. Documentación técnica y organización del repositorio

**Objetivo:** organizar los archivos del proyecto para facilitar su consulta, reproducción y mantenimiento.

- [x] Organización de los archivos de la versión 1.0.
- [x] Organización de los archivos de la versión 2.0.
- [x] Inclusión de esquemas eléctricos y archivos de fabricación.
- [x] Incorporación de imágenes de la PCB en 2D y 3D.
- [x] Organización de los diagramas de cajas negras.
- [x] Preparación de la documentación del proyecto en GitHub.

**Resultado:** repositorio estructurado para consultar los diseños, la programación y la documentación de ambas versiones.

## Estado actual

La versión 2.0 del proyecto SEJK integra el control de un LED y la reproducción de audio mediante una PCB diseñada en KiCad, fabricada y probada. El repositorio reúne los archivos de diseño, programación y documentación asociados al desarrollo.

## Evolución prevista

Las posibles mejoras futuras incluyen ampliar las funciones del sistema, optimizar el diseño electrónico y actualizar la documentación conforme se desarrollen nuevas versiones.

Las mejoras futuras se consideran propuestas de evolución y no funcionalidades implementadas en la versión actual.