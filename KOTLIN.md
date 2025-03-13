## Kotlin
**Autor:** [Luis del Toro Castillo]

## Historia del Lenguaje Kotlin 📜 🚀

### Orígenes 🏗️ 💡
- Kotlin fue creado por JetBrains en 2011 y anunciado oficialmente en 2016.
- Su objetivo principal era mejorar la productividad de los desarrolladores y ofrecer una alternativa moderna a Java.
- Se diseñó para ser completamente interoperable con Java y ejecutarse en la Máquina Virtual de Java (JVM).
- En 2017, Google anunció Kotlin como lenguaje oficial para el desarrollo de Android, lo que impulsó su adopción masiva.
- Desde 2019, Kotlin es el lenguaje preferido para el desarrollo de aplicaciones Android según Google.  

### Licencia de uso:
- **Licencia**: Kotlin es un lenguaje de código abierto con la licencia **Apache 2.0**, lo que permite su uso, modificación y distribución gratuita, incluso en proyectos comerciales.

### Características destacables:
- **Interoperabilidad con Java**: Kotlin es completamente interoperable con Java, lo que facilita la migración o el uso conjunto de ambos lenguajes.
- **Concisión y Seguridad**: Kotlin proporciona una sintaxis más concisa que Java y tiene características como la gestión de nulls, lo que reduce el riesgo de errores comunes en el código.
- **Corutinas**: Kotlin soporta las corutinas, que permiten escribir código asincrónico de manera más sencilla y eficiente.
- **Multiplataforma**: Con **Kotlin Multiplatform**, los desarrolladores pueden compartir código entre aplicaciones para diferentes plataformas como Android, iOS, aplicaciones web y backend.
- **Soporte para Android**: Kotlin es el lenguaje preferido para el desarrollo de aplicaciones Android, y su soporte oficial por parte de Google ha impulsado su adopción masiva.


### Evolución 📈 🔄
- Kotlin ha evolucionado con mejoras constantes en rendimiento, seguridad y concisión del código.
- **Versiones destacadas:**
  
  - **Kotlin 1.0 (2016):**  
     Primera versión estable.
  
  - **Kotlin 1.3 (2018):**  
     Introducción de corutinas para programación asíncrona.
  
  - **Kotlin 1.5 (2021):**  
     Mejoras en la inferencia de tipos y manejo de valores nulos.
  
  - **Kotlin 2.0 (Futuro):**  
     Se espera una optimización aún mayor en compilación y compatibilidad con más plataformas.

- Kotlin es utilizado tanto en desarrollo móvil como en backend (**Ktor**), web (**Kotlin/JS**) y desarrollo multiplataforma (**Kotlin Multiplatform**).

---

## Paradigma y Tipo de Ejecución 🖥️

- **Paradigma:**  
  Kotlin es un lenguaje **multiparadigma**, combinando programación **imperativa, orientada a objetos y funcional**.
  - **Orientado a objetos:** Uso de clases, interfaces y herencia.
  - **Funcional:** Soporte para funciones de orden superior, lambdas y programación inmutable.

- **Tipo de ejecución:**  
  Kotlin es un lenguaje **compilado**, ya que se traduce a código de máquina antes de ejecutarse.
  - Se compila a **bytecode de la JVM**, lo que permite su ejecución en cualquier entorno compatible con Java.
  - También puede compilarse a JavaScript y código nativo con **Kotlin/Native**, expandiendo sus aplicaciones más allá del ecosistema JVM.

---

## Visión de futuro 🔮 🚀

- Kotlin sigue evolucionando con un enfoque en la eficiencia, seguridad y desarrollo multiplataforma.
- Se espera una adopción aún mayor en proyectos backend y aplicaciones de escritorio.
- Google continúa mejorando su integración con Android y Jetpack Compose, consolidando Kotlin como el estándar en desarrollo móvil.
- Con la optimización de **Kotlin/Native** y **Kotlin Multiplatform**, se busca expandir su uso en aplicaciones fuera del ecosistema JVM.

---

## Tipado de las variables 📌

Kotlin tiene un **tipado estático y fuerte**, lo que significa que el tipo de una variable se determina en tiempo de compilación y no puede cambiar.

### Tipos de datos principales en Kotlin:
- **Enteros** (`Int`, `Long`, `Short`, `Byte`): Almacenan números enteros de distintos tamaños.
- **Decimales** (`Double`, `Float`): Representan números con punto flotante.
- **Booleanos** (`Boolean`): Representan valores `true` o `false`.
- **Cadenas** (`String`): Almacenan texto.
- **Caracteres** (`Char`): Representan un solo carácter.
- **Listas y conjuntos** (`List`, `Set`, `Map`): Permiten almacenar colecciones de datos.

### Conversión de tipos en Kotlin:
- **Conversión implícita:**  
  Kotlin **no** permite conversiones implícitas entre tipos numéricos (por ejemplo, `Int` a `Double`).
- **Conversión explícita:**  
  - Se deben usar funciones como `toInt()`, `toDouble()`, `toString()` para convertir entre tipos de datos.
  - Debe hacerse manualmente para evitar errores en tiempo de ejecución.

---

## Entorno de Desarrollo (IDE) 🖥️🛠️

Para desarrollar en Kotlin, existen varios entornos de desarrollo integrados (IDE) que ofrecen soporte avanzado para el lenguaje:

- **IntelliJ IDEA** 🏆  
  - Desarrollado por **JetBrains**, la misma empresa detrás de Kotlin.  
  - Ofrece el mejor soporte para el lenguaje, con herramientas avanzadas de depuración, refactorización y autocompletado.  
  - Disponible en versiones **Community** (gratuita) y **Ultimate** (de pago, con más herramientas para desarrollo empresarial).  
  [Descargar IntelliJ IDEA](https://www.jetbrains.com/idea/)

- **Visual Studio Code** ⚡  
  - Con la extensión de **Kotlin Language** se puede escribir y ejecutar código Kotlin de manera sencilla.  
  - Es una opción liviana para quienes buscan un editor más ligero que un IDE completo.  
  [Descargar Visual Studio Code](https://code.visualstudio.com/)  
  [Kotlin Extension for VS Code](https://marketplace.visualstudio.com/items?itemName=mathiasfrohlich.Kotlin)

---

## Ecosistema y Herramientas 🛠️

### Acerca de Kotlin

- **Empresa detrás de Kotlin:**  
  **JetBrains** es la empresa responsable, conocida por sus potentes herramientas de desarrollo (IntelliJ IDEA, PyCharm, ReSharper, etc.).

- **Licencia de Uso:**  
  Kotlin es de código abierto y se distribuye bajo la licencia **Apache 2.0**, permitiendo su uso, modificación y distribución gratuita, incluso en proyectos comerciales.

- **Características Destacables:**  
  - **Interoperabilidad con Java:** Facilita la migración y uso conjunto de ambos lenguajes.
  - **Sintaxis Concisa y Segura:** Reduce errores comunes mediante la gestión de nulls.
  - **Corutinas:** Permiten escribir código asincrónico de forma sencilla.
  - **Multiplataforma:** Posibilita compartir código entre Android, iOS, web y backend.
  - **Soporte para Android:** Es el lenguaje preferido para aplicaciones Android, respaldado oficialmente por Google.

### Frameworks de Kotlin

#### **Ktor** (Framework para desarrollo web)
- **Empresa:**  
  Desarrollado por **JetBrains**.
- **Licencia:**  
  Se distribuye bajo la **Licencia Apache 2.0**.
- **Características:**  
  - Manejo asíncrono nativo mediante corutinas.
  - Gran flexibilidad en la configuración del servidor y cliente HTTP.
  - Compatibilidad multiplataforma.  
  [Documentación oficial de Ktor](https://ktor.io/docs/)

#### **Exposed** (Framework para acceso a bases de datos)
- **Empresa:**  
  También desarrollado por **JetBrains**.
- **Licencia:**  
  Utiliza la **Licencia Apache 2.0**.
- **Características:**  
  - Proporciona un DSL expresivo para construir consultas SQL.
  - Soporta múltiples bases de datos (PostgreSQL, MySQL, H2, etc.).
  - Diseñado para ser ligero y eficiente.  
  [Documentación oficial de Exposed](https://github.com/JetBrains/Exposed)

---

 El nombre **Kotlin** proviene de la *Isla Kotlin*, situada en el Golfo de Finlandia, cerca de San Petersburgo, Rusia. JetBrains eligió este nombre para reflejar una conexión geográfica y cultural con Europa.  
Aunque Kotlin es relativamente joven, su adopción en el ecosistema Android ha sido tan rápida que actualmente es considerado el lenguaje preferido para el desarrollo móvil, gracias a su simplicidad, seguridad y eficiencia.  
La interoperabilidad total de Kotlin con Java permite que proyectos existentes se actualicen de forma gradual, sin necesidad de reescribir el código base, lo que facilita la transición a un lenguaje más moderno.

Enlace a la [**Documentación oficial de Kotlin**](https://kotlinlang.org/docs/home.html)  