# Diseño de la solución

En esta sección se presenta el diseño conceptual y tecnológico del proyecto SEJK (Sistema de Estudio Julick). Se describen las relaciones entre los componentes del sistema, la interacción con el usuario y las consideraciones ambientales relacionadas con su desarrollo.

## 1. Diagramas de caja negra (abstractos)

Los diagramas de caja negra representan el funcionamiento general del sistema mediante sus entradas, procesamiento y salidas, sin detallar la implementación interna de los componentes.

### 1.1. Evolución de la solución

Se documentan cuatro versiones que representan la evolución conceptual del proyecto:

- **Versión 1:** propuesta inicial con pantalla externa.
- **Versión 2:** propuesta con pantalla integrada.
- **Versión 3:** incorporación de una PCB para el control del LED.
- **Versión 4:** integración del LED y el sistema de audio.

### 1.2. Entradas, procesamiento y salidas

- **Entradas:** interacción del usuario con la pantalla y selección de las herramientas de estudio.
- **Procesamiento:** ejecución de las funciones programadas y gestión de las señales de control.
- **Salidas:** información visual en pantalla, señalización mediante LED y salida de audio en la versión correspondiente.

### 1.3. Evidencias gráficas

Se incorporan los cuatro diagramas de caja negra elaborados durante el desarrollo, con el fin de mostrar la evolución de la solución desde las propuestas iniciales hasta la versión con LED y audio.

> **Insertar aquí las cuatro imágenes de los diagramas de caja negra.**

## 2. Diagramas tecnológicos

El sistema SEJK combina una interfaz de estudio ejecutada en una pantalla ESP32-2432S024C con una placa electrónica complementaria diseñada en KiCad. Esta placa permite implementar las funciones de señalización mediante LED y salida de audio.

El siguiente diagrama presenta una vista general de los componentes tecnológicos y sus relaciones funcionales.

```mermaid
flowchart LR
    U["Usuario"] -->|"Interacción táctil"| S(("Sistema SEJK"))

    P["Pantalla ESP32-2432S024C"] <-->|"Interfaz y visualización"| S

    SW["Módulos de estudio<br/>Memoria · Lectura fotográfica<br/>Resúmenes · Pomodoro · Tutoriales"] <-->|"Funciones de software"| S

    S -->|"Control electrónico"| PCB["PCB diseñada en KiCad"]

    PCB -->|"Señal visual"| LED["LED"]
    PCB -->|"Salida de audio"| SP["Altavoz"]

    classDef central fill:#e8f0fe,stroke:#3367d6,color:#172554,stroke-width:2px
    classDef block fill:#ffffff,stroke:#555555,color:#222222

    class S central
    class U,P,SW,PCB,LED,SP block
```

**Nota:** las conexiones representan relaciones funcionales generales y no sustituyen el esquema eléctrico detallado ni especifican pines o protocolos de comunicación.

## 3. Diagrama de flujo general del proyecto

El siguiente diagrama representa la interacción general del usuario con SEJK. El usuario inicia el sistema, selecciona una herramienta de estudio y realiza la actividad correspondiente. Posteriormente, puede regresar al menú y continuar con otra herramienta o finalizar la sesión.

```mermaid
flowchart TD
    A(["Inicio"]) --> B["Iniciar SEJK"]
    B --> C["Mostrar menú principal"]
    C --> D{"Seleccionar herramienta"}

    D -->|"Memoria"| E["Realizar ejercicio de memoria"]
    D -->|"Lectura fotográfica"| F["Practicar lectura fotográfica"]
    D -->|"Resúmenes"| G["Consultar resumen"]
    D -->|"Pomodoro"| H["Usar temporizador"]
    D -->|"Tutoriales"| I["Consultar tutorial"]

    E --> J["Consultar resultado o respuesta disponible"]
    F --> J

    G --> C
    H --> C
    I --> C

    J --> K{"¿Continuar estudiando?"}
    K -->|"Sí"| C
    K -->|"No"| L(["Fin"])

    classDef start fill:#f8d7e3,stroke:#333333,color:#222222
    classDef process fill:#ffffff,stroke:#555555,color:#222222
    classDef decision fill:#fff2a8,stroke:#555555,color:#222222
    classDef finish fill:#b8f0bd,stroke:#333333,color:#222222

    class A start
    class B,C,E,F,G,H,I,J process
    class D,K decision
    class L finish
```

Este diagrama describe el flujo general de navegación y no el algoritmo interno de cada ejercicio.

## 4. Impacto ambiental y acciones propuestas de mitigación

El desarrollo de SEJK involucra componentes electrónicos, una placa de circuito impreso, conexiones y materiales utilizados durante el ensamblaje. Por ello, es importante considerar el consumo de recursos, la generación de residuos electrónicos y la vida útil de los componentes.

### 4.1. Impactos ambientales potenciales

- **Residuos electrónicos:** las placas, cables y componentes pueden convertirse en residuos al finalizar su vida útil.
- **Consumo energético:** el funcionamiento de la pantalla y del sistema electrónico requiere energía eléctrica.
- **Uso de materiales:** la fabricación de la PCB y de los demás componentes requiere materias primas y procesos industriales.
- **Residuos de fabricación:** el ensamblaje y las posibles modificaciones pueden generar sobrantes de cables, soldadura y otros materiales.

### 4.2. Acciones propuestas de mitigación

- Reutilizar los componentes electrónicos que continúen funcionando correctamente.
- Evitar reemplazar la PCB completa cuando una reparación puntual sea viable.
- Apagar y desconectar el dispositivo cuando no se utilice.
- Separar los componentes electrónicos al final de su vida útil y entregarlos a puntos de recolección autorizados.
- Reducir los desperdicios durante el ensamblaje y conservar los archivos digitales de diseño para facilitar futuras reparaciones o modificaciones.

### 4.3. Consideración final

Estas acciones buscan prolongar la vida útil del dispositivo, reducir los residuos generados y promover un uso responsable de los recursos durante el desarrollo y mantenimiento del proyecto SEJK.