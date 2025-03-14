# Java
**Autores:** Luis del Toro, Victor Català Boza, María del Mar Durbán 

---

##  Historia del Lenguaje Java 💻 🚀 
### Orígenes ⌚ 🦖 
- Este lenguaje fue creado bajo el nombre de OAK en 1991 por James Gosling junto a su equipo en la empresa Sun Microsystems
- Inicialmente fue concebido para ser usado en dispositivos electrónicos y electrodomésticos.
- No fue hasta 1995 que se comercializó y publicó, eso si, bajo el nombre de JAVA, pues OAK ya constaba como marca registrada
- El origen del nombre es desconocido, y existen diversas teorias que apuntan a que es un acrónimo a partir de las iniciales de sus creadores.
- Entre sus innovaciones, cabe destacar la implementación de la Máquina Virtual de Java, la cual era capaz de ejecutar código en cualquier S.O sin modificarlo, lo cual facilitaba su portabilidad, destacándose así de los demás lenguajes.

###  Evolución 🛠️ 🔛 
- Actualmente contamos con 7 versiones del lenguaje, las cuales han ido evolucionando hasta la actual, **Java 21 (Long Term Support-LTS en adelante)**, la cual ofrece nueva sintaxis y mejoras de eficiencia
- A nivel histórico, y ordenadas de menos reciente a más reciente, tenemos:
1. Java 1.0,** la primera versión oficial. (1995). 

1. Java 2 (J2SE 1.2) (1998)**, la cual introduce el Swing y mejoras en el rendimiento, lo cual provocó que fuese utilizado en grandes aplicaciones empresariales. En esta época se consolidó como lenguaje clave en la industria tecnológica

1. Java 5 (2004)** que agregó genéricos y mejoras en concurrencia. Se introdujeron, por ejemplo, los bucles for-each

1. Java 8 (2014)**, introdujo expresiones lambda y API Stream

1. Java 11 (2018)(LTS)** a partir de esta actualización pasó a ser un servicio de pago para empresas con soporte extendido

1. Java 17 (2021)(LTS)** introdujo mejoras en rendimiento y seguridad

La época de 2006 a 2010 es de especial interés, pues nos encontramos ante tres acontecimientos de especial importancia en el desarrollo del lenguaje: 
* En primer lugar, Sun Microsystems liberó Java como Open Source en 2006. Esto permitió que la comunidad pudiera participar en su evolución. 
* En 2009, Sun Microsystems fue comprada por Oracle.
* En 2010, Java fue adoptado por la norteamericana Google como lenguaje principal de desarrollo para Android.  

### Visión de futuro 🔜 💭 
- El futuro de Java está enfocado en optimizar el rendimiento, compatibilizar sus servicios con la nube y soporte para inteligencia Artificial y Big Data, dos sectores tecnológicos en auge considerados clave en el desarrollo de la informática.  

---

## Tipado de las variables, paradigmas y ejecución 🖥️  

### Tipado de las variables 🎯 
El tipado de las variables en Java es **estático y fuerte**; debe ser declarado previamente y no puede cambiar. Por ello, cuando definimos una variable del tipo int  numero y le asignamos un valor, este solo puede ser convertido. 
La conversión se realiza de forma implícita o explícita:
- _Conversión implícita:_ cuando por ejemplo pasamos el nombre de la variable de un tipo más pequeño a uno más grande (convertir un valor int a double, pues este último permite almacenar valores más grandes). Se puede hacer con tipos compatibles como byte → short → int → long → float → double, pero siempre se debe respetar **la precisión**.

- _Conversión explícita:_ cuando queremos convertir un tipo más grande a un tipo más pequeño. Es importante atender a esta conversión, ya que puede haber pérdida de datos si el tipo más pequeño no puede almacenar el valor completamente. Si por ejemplo contamos con una variable double numero=4.33 y la queremos convertir a int, debemos saber que cuando se lleve a cabo el valor de la variable será 4, pues perdemos información (la parte decimal).

- _Conversión entre tipos no numéricos:_ en Java se permite la conversión entre otros tipos de datos, lo cual no obstante está sujeto a reglas. Pueden convertirse:

* Variable char a int, pues cada carácter char en Java tiene un valor numérico en la tabla ASCII, que representa los caracteres del diccionario en valores numéricos. Por ejemplo, la letra B equivale al número 66.

* Variable int a char, con la misma equivalencia que se utiliza en el ejemplo anterior

* Variable String a int: si bien esta conversión no es automática como las anteriores, se puede hacer mediante parsing (integer.parseInt() en el caso de String a int) o (String.valueOf()) en el caso de querer convertir de int a String  

###**Paradigma:**  
  Java es un lenguaje **orientado a objetos** con un estilo imperativo. A partir de Java 8 se incorporaron elementos de programación funcional (por ejemplo, expresiones lambda y la API Stream).
  
###**Tipo de ejecución:**  
  Java es un lenguaje **compilado** a bytecode, que se ejecuta en la **Máquina Virtual de Java (JVM)**. Esto permite que el mismo programa se ejecute en diferentes plataformas sin modificaciones.

---

## Entorno de Desarrollo (IDE) 🖥️🛠️

Para desarrollar en Java, se utilizan varios entornos de desarrollo integrados que facilitan la creación y el mantenimiento de aplicaciones:

- **IntelliJ IDEA**  
  - IDE popular y robusto desarrollado por **JetBrains**.
  - Ofrece potentes herramientas de depuración, refactorización y autocompletado.
  [Descargar IntelliJ IDEA](https://www.jetbrains.com/idea/)

- **Eclipse**  
  - IDE de código abierto ampliamente utilizado en el desarrollo Java.
  [Descargar Eclipse](https://www.eclipse.org/downloads/)

- **NetBeans**  
  - IDE respaldado por **Oracle**, con soporte completo para Java.
  [Descargar NetBeans](https://netbeans.apache.org/)
  
---

## Ecosistema y Herramientas 🛠️

### Acerca de Java
- **Empresa e Institución:**  
  Originalmente desarrollado por **Sun Microsystems**, Java es ahora mantenido y soportado por **Oracle**.
  
- **Licencia de Uso:**  
  Java se distribuye bajo la **Oracle Binary Code License (BCL)**, que es gratuita para uso personal y de desarrollo, con ciertas restricciones para uso comercial.
  
- **Características Destacables:**  
  - **Portabilidad:** Gracias a la JVM, el mismo código puede ejecutarse en diversas plataformas.
  - **Seguridad y Robustez:** Fuerte control de tipos y manejo exhaustivo de excepciones.
  - **Amplio Ecosistema:** Numerosos frameworks y bibliotecas facilitan el desarrollo de sistemas a gran escala.

### Frameworks de Desarrollo Web

#### **Angular**
- **Empresa:**  
  Desarrollado y mantenido por **Google**.
- **Licencia:**  
  Distribuido bajo la **licencia MIT**.
- **Características:**  
  Angular es un framework basado en TypeScript que ofrece una arquitectura robusta para el desarrollo de aplicaciones de una sola página (SPA), con herramientas integradas para pruebas, modularidad y gestión de dependencias.  
  [Documentación oficial de Angular](https://angular.io/docs)

#### **React**
- **Empresa:**  
  Creado y mantenido por **Facebook** (Meta).
- **Licencia:**  
  Distribuido bajo la **licencia MIT**.
- **Características:**  
  React es una biblioteca para construir interfaces de usuario interactivas. Su enfoque basado en componentes permite crear aplicaciones web escalables y de alto rendimiento.  
  [Documentación oficial de React](https://reactjs.org/docs/getting-started.html)

#### **Vue**
- **Empresa:**  
  Creado por **Evan You** y actualmente mantenido por la comunidad.
- **Licencia:**  
  Distribuido bajo la **licencia MIT**.
- **Características:**  
  Vue es un framework progresivo para construir interfaces de usuario, fácil de integrar en proyectos existentes y conocido por su arquitectura reactiva y modular.  
  [Documentación oficial de Vue](https://vuejs.org/v2/guide/)

---

Java es uno de los lenguajes más utilizados a nivel mundial en sectores como la banca, telecomunicaciones y comercio electrónico.  
Durante muchos años, Java fue el lenguaje principal para el desarrollo de aplicaciones Android, lo que contribuyó a su gran difusión en el mundo móvil.
