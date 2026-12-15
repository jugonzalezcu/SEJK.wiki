Esta sección documenta el desarrollo del software del proyecto SEJK (Sistema de Estudio Julick), incluyendo las tareas que realiza la aplicación, la programación de los componentes electrónicos, la interacción entre las diferentes interfaces y las plataformas utilizadas durante su implementación.

## 1. Diagramas de flujo de las tareas del proyecto

El sistema SEJK ofrece diferentes herramientas orientadas al entrenamiento de habilidades de estudio, como memoria, lectura fotográfica, resúmenes y administración del tiempo mediante Pomodoro.

El siguiente diagrama representa el flujo general de navegación de la aplicación.

```mermaid
flowchart TD
    A(["Inicio"]) --> B["Abrir SEJK"]
    B --> C["Mostrar menú principal"]
    C --> D{"Seleccionar herramienta"}

    D --> E["Memoria"]
    D --> F["Lectura fotográfica"]
    D --> G["Resúmenes"]
    D --> H["Pomodoro"]
    D --> I["Tutoriales"]

    E --> J["Realizar actividad de estudio"]
    F --> J
    G --> K["Consultar contenido"]
    H --> L["Gestionar sesión de estudio"]
    I --> M["Consultar explicación de la técnica"]

    J --> N["Regresar al menú principal"]
    K --> N
    L --> N
    M --> N

    N --> D
```

Este diagrama presenta la navegación general de la aplicación. Cada módulo cuenta con funciones particulares según la actividad seleccionada.

## 2. Código de pruebas unitarias de sensores y actuadores

Las pruebas de hardware permiten verificar el funcionamiento de los componentes electrónicos integrados al proyecto.

En la PCB correspondiente a la versión con LED y audio, las pruebas se orientan a comprobar el control de la señalización luminosa y el funcionamiento del altavoz.

### 2.1. Prueba del LED

La prueba consiste en verificar que el LED responda a la señal de control generada por el programa del microcontrolador.

**Aspectos por comprobar:**

- Encendido y apagado del LED.
- Respuesta a las órdenes del programa.
- Funcionamiento de las conexiones eléctricas.

### 2.2. Prueba del sistema de audio

La prueba consiste en verificar que el altavoz funcione correctamente con el circuito y el programa implementados.

**Aspectos por comprobar:**

- Emisión de audio.
- Respuesta a la señal de control.
- Funcionamiento de las conexiones del altavoz.

### 2.3. Evidencias de las pruebas

Se recomienda incluir fotografías o vídeos de los componentes en funcionamiento y, si están disponibles, los fragmentos del código utilizados para realizar las pruebas.

No se incluyen fragmentos de código específicos en esta sección porque deben corresponder exactamente a los programas utilizados en la implementación final.

## 3. Diagramas o código explicado sobre la interacción con otras interfaces

SEJK integra diferentes módulos de software para ofrecer las herramientas de estudio al usuario. La aplicación principal permite navegar entre las funciones y acceder a los contenidos correspondientes.

Algunos módulos se implementan mediante interfaces HTML, mientras que la aplicación también dispone de bloques y pantallas desarrollados en MIT App Inventor.

### 3.1. Interacción entre el usuario y la aplicación

El usuario selecciona una función desde la interfaz principal. Según la opción elegida, accede al módulo de estudio correspondiente o al tutorial que explica la técnica.

### 3.2. Acceso a los tutoriales

Las secciones de la aplicación disponen de accesos a tutoriales en vídeo relacionados con las técnicas de estudio. Estos recursos permiten al usuario consultar explicaciones para utilizar las herramientas disponibles.

### 3.3. Interacción con el hardware

El sistema electrónico complementario incorpora el control de un LED y la salida de audio mediante el altavoz. La documentación de esta interacción debe apoyarse en el código y en las conexiones realmente utilizadas en la versión final.

## 4. Otros códigos y plataformas utilizadas

### 4.1. MIT App Inventor

Se utilizó MIT App Inventor para desarrollar la aplicación y organizar sus pantallas, elementos de interfaz y funciones mediante programación por bloques.

### 4.2. HTML

Se utilizaron módulos basados en HTML para presentar funciones y contenidos de estudio, entre ellos resúmenes, lectura fotográfica y Pomodoro.

### 4.3. Arduino IDE

Arduino IDE se utilizó para programar el microcontrolador ESP32 relacionado con la implementación electrónica del proyecto.

### 4.4. KiCad

KiCad se utilizó para diseñar los esquemas eléctricos y las placas de circuito impreso. Aunque no es una plataforma de programación de la aplicación, forma parte de las herramientas técnicas empleadas para desarrollar el sistema electrónico.

### 4.5. Organización del código fuente

Los archivos de programación y los recursos relacionados deben organizarse en el repositorio de GitHub, identificando la versión a la que pertenece cada archivo y diferenciando el software de la aplicación del programa del microcontrolador.

## Conclusión

El desarrollo de software de SEJK combina una aplicación de estudio con herramientas digitales y un sistema electrónico complementario. La documentación de sus módulos, plataformas y pruebas permite comprender cómo se organiza el proyecto y facilita su mantenimiento y futuras modificaciones.