# Project Java Herencia – Componentes Vehiculares

Este proyecto implementa herencia y polimorfismo en Java mediante un conjunto de clases que representan componentes vehiculares. La clase base `ComponenteVehicular` define los atributos y comportamientos comunes, mientras que las subclases extienden y sobrescriben funcionalidades específicas.

---

## Jerarquía de clases

Todas las clases derivan de la clase base `ComponenteVehicular`:

- **Motor** – Comportamiento: `encenderMotor()`
- **Transmision** – Comportamiento: `cambiarMarcha(int marcha)`
- **Neumatico** – Comportamiento: `verificarPresion()`
- **Chasis** – Comportamiento: `calcularCargaMaxima()`
- **SistemaFrenos** – Comportamiento: `verificarABS()`

---

## Diagrama UML

El siguiente diagrama representa la estructura de herencia implementada en el proyecto:

![Diagrama UML del proyecto](img/uml.png)

---

## Ejecución del programa

El archivo `Main.java` crea instancias de cada componente vehicular, muestra su información y ejecuta el comportamiento particular de cada clase. Con ello se evidencia el uso de:

- Herencia
- Sobreescritura de métodos
- Polimorfismo

### Captura de la salida por consola

![Captura de la ejecución del programa](img/ejecucionCodigo.png)

---

## Tecnologías y recursos utilizados

- **Java 17**: Lenguaje principal para implementar la jerarquía de clases.
- **Git y GitHub**: Control de versiones y publicación del repositorio.
- **Visual Studio Code**: Entorno de desarrollo utilizado para la codificación.
- **PlantUML**: Generación del diagrama UML del proyecto.
- **Material de estudio**:
  - Playground de componentes vehiculares:  
    https://educated-show-144.notion.site/Playground-Herencia-en-Java-Componentes-vehiculares-con-comportamientos-particulares-1fc4671e02a18091b001c1b02dd0cf14
  - Contenidos teóricos sobre herencia y polimorfismo en Java:  
    https://educated-show-144.notion.site/Herencia-y-polimorfismo-de-Java-1f94671e02a1801b8b1ced65cbb5eae6

---

## Responsable

Proyecto desarrollado como parte de la actividad **GA1-220501096-04-AA1-EV05 – Herencia y polimorfismo en Java**, orientada por el instructor **Carlos Navia**, en la institución **Servicio Nacional de Aprendizaje (SENA)**.
