# C++
Autora: mardrrr
## Historia del C++ 📜 🚀

### Orígenes 🏗️ 💡

* C++ fue desarrollado como una extensión del lenguaje C, creado por Dennis Ritchie en los Laboratorios Bell de AT&T a principios de la década de 1970. C se había establecido como un lenguaje eficiente y poderoso, especialmente para el desarrollo de sistemas operativos.
* A finales de la década de 1970, Bjarne Stroustrup, también en los Laboratorios Bell, comenzó a trabajar en una extensión de C que incorporaba características de programación orientada a objetos (POO). Su objetivo era mejorar la capacidad de C para manejar proyectos de software más grandes y complejos. Inicialmente, esta extensión se denominó "C con clases".
* En 1983, el lenguaje fue renombrado como C++. El nombre fue sugerido por Rick Mascitti y representa "incremento de C", haciendo referencia al operador de incremento "++" en el lenguaje C.

### Evolución 📈 🔄

* C++98 (1998):estableció las bases del lenguaje, definiendo características fundamentales como la Biblioteca de Plantillas Estándar (STL).
* C++11 (2011):incluye las expresiones lambda, la inferencia de tipos con "auto", la semántica de movimiento (move semantics) y el soporte para programación concurrente.
* C++14 (2014): introdujo pequeñas mejoras y correcciones, así como algunas nuevas características (lambda genéricas, etc.).
* C++17 (2017): introdujo características como fold expressions, inicialización de declaraciones `if` y `switch` y `std::optional`, `std::variant` y `std::any`.
* C++20 (2020): Esta versión introdujo características aún más avanzadas (concepts, modules, coroutines, ranges).

### Visión de futuro 🔮 🚀

De cara al futuro, los campos en los que C++ está ganando más relevancia son la Inteligencia Artificial, Internet de las cosas y la computación cuántica. Mientras, en la actualidad, C++ es fundamental en campos como el desarrollo de videojuegos (Valorant, Pokemon Go, Counter Strike), computación de alto rendimiento (HPC), sistemas operativos y software de sistemas.

---

## Paradigma y Tipo de Ejecución 🖥️

###     Paradigma:
C++ es un lenguaje multiparadigma, combinando programación orientada a objetos, imperativa, genérica y estructurada.
** Programación Orientada a Objetos (POO):permite organizar el código en "objetos", que son instancias de "clases" y usa encapsulación, herencia y polimorfismo.
** Programación Imperativa: el programador especifica una secuencia de instrucciones que la computadora debe ejecutar.
* Programación Genérica:cuenta con templates, que permiten escribir código que puede funcionar con diferentes tipos de datos y promueve la reutilización de código y la creación de algoritmos y estructuras de datos flexibles.
* Programación Estructurada:se centra en la organización del código en bloques lógicos, utilizando estructuras de control como bucles y condicionales, lo cual promueve la creación de código claro y legible.

###     Tipo de ejecución:

En C++, el tipo de ejecución se caracteriza principalmente por ser un lenguaje compilado, lo que implica un proceso específico para que el código fuente se transforme en un programa ejecutable. Este proceso de compilación y enlazado genera un archivo ejecutable que contiene código maquina (lenguaje que el procesador puede entender y ejecutar directamente). Por último, el sistema operativo carga el archivo ejecutable en la memoria y el procesador ejecuta las instrucciones del código máquina.

---

## Tipado de las variables 📌

C++ es un lenguaje de tipado estático, lo que significa que el tipo de una variable debe declararse explícitamente antes de su uso y se verifica en tiempo de compilación.

### Tipos de datos principales en C++:

 * Enteros (`Int`, `Long`, `Short`, `Byte`): almacenan números enteros de distintos tamaños.
 * Carácter (`char`, `signed`, `unsigned`): almacena un solo carácter.
 * Booleanos (`Boolean`): representan valores true o false.
 * Caracteres (`Char`): representan un solo carácter.

### Conversión de tipos en C++:

La conversión de tipos en C++ es un aspecto fundamental del lenguaje, que permite transformar valores de un tipo de dato a otro. C++ ofrece tanto conversiones implícitas como explícitas, cada una con sus propias características y usos.
* Conversión implícita: el compilador realiza estas conversiones automáticamente cuando es seguro hacerlo.
* Conversión explícita: el programador fuerza estas conversiones utilizando operadores de casting (`static_cast`, `dynamic_cast`, `reinterpret_cast`, `const_cast`). Son necesarias cuando hay riesgo de pérdida de información o cuando el compilador no puede realizar la conversión automáticamente.

---

## Entorno de Desarrollo (IDE) 🖥️🛠️

Para desarrollar en C++, existen varios entornos de desarrollo integrados (IDE) que ofrecen soporte avanzado para el lenguaje:

### Visual Studio:

* **Visual Studio Code ⚡**
  -  Un IDE completo de Microsoft, muy popular en Windows.
  -  Ofrece una amplia gama de herramientas y características para el desarrollo en C++.
  -  Posee una version gratuita llamada Visual Studio Community.
[Descargar Visual Studio Code](https://code.visualstudio.com/)
[C//C++ Extension for VS Code](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)

* **CLion:**
  -  Un IDE multiplataforma de JetBrains, conocido por su inteligencia y soporte para C++.
  -  Ofrece características avanzadas de análisis de código y refactorización.
[Descargar CLion](https://www.jetbrains.com/es-es/clion/download/#section=windows)

* **Dev-C++:**
  -  Un IDE gratuito y de código abierto para C/C++.
  -  Es un entorno de desarrollo integrado (IDE) y editor de código para el lenguaje de programación C/C++.
[Descargar Dev-C++](https://sourceforge.net/projects/orwelldevcpp/)

---

## Ecosistema y Herramientas 🛠️

###Acerca de C++

* Empresa detrás de C++:
C++ fue creado por Bjarne Stroustrup en los Laboratorios Bell de AT&T a principios de la década de 1980. Por lo tanto, no hay una única "empresa detrás" de C++ en el sentido de una entidad comercial que lo posea o controle exclusivamente.

* Licencia de Uso:
Los compiladores y IDEs que utilizas para trabajar con C++ tienen sus propias licencias, que pueden ser de código abierto (como GPL o la licencia de Clang) o comerciales (como las licencias de Microsoft Visual Studio o C++Builder).

* Características destacables:

  -  Alto rendimiento y eficiencia: C++ se compila directamente a código máquina, lo que lo hace ideal para aplicaciones que requieren velocidad y eficiencia, como videojuegos, sistemas operativos y software de alto rendimiento.
  -  Control de bajo nivel: C++ permite un control preciso sobre la memoria y otros recursos del sistema. Esto lo hace adecuado para el desarrollo de software de sistemas y aplicaciones embebidas.
  -  Amplia biblioteca estándar: cuenta con una rica biblioteca estándar que proporciona una amplia gama de funciones y clases para diversas tareas.
  -  Portabilidad: el código escrito en C++ puede compilarse y ejecutarse en diferentes plataformas.

### Frameworks de Kotlin

* Qt. 
  -  Desarrollado por The Qt Company.
  -  Licencia: tiene licencias de código abierto (LGPL y GPL) y comerciales.
  -  Características:
     *  Un framework multiplataforma ampliamente utilizado para desarrollar interfaces gráficas de usuario (GUI) y aplicaciones.
     *  Licenciamiento flexible.
     *  Amplia funcionalidad.
[Documentación oficial de Qt](https://doc.qt.io/)

* TreeFrog Framework.
  -  Desarrollado por Takashi SASAKI y su equipo.
  -  Licencia: se distribuye bajo la licencia BSD 2-Clause License. Esto significa que es un software de código abierto con una licencia permisiva.
  -  Características:
     *  Un framework C++ de pila completa de alta velocidad para desarrollar aplicaciones web.
     *  Admite protocolos HTTP y WebSocket y está diseñado para el rendimiento.
[Documentación oficial de TreeFrog Framework](https://www.treefrogframework.org/)

El nombre "C++" fue propuesto por Rick Mascitti en 1983. "++" es un operador en C que incrementa el valor de una variable. Por lo tanto, "C++" significa esencialmente "incremento de C", lo que refleja que C++ es una extensión del lenguaje C.
C++ ha influido en el desarrollo de muchos otros lenguajes de programación, incluyendo Java y C#. C++ se utiliza en una amplia variedad de aplicaciones, desde sistemas operativos y videojuegos hasta software financiero y sistemas embebidos. Su eficiencia y rendimiento lo hacen ideal para aplicaciones que requieren alto rendimiento.

Enlace a la [Documentación oficial de C++](https://isocpp.org/)