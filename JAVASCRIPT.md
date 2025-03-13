# JavaScript
**Autor:** [Luis del Toro Castillo]

## Historia del Lenguaje JavaScript 📜 🚀

### Orígenes 🏗️ 💡
- JavaScript fue creado en **1995** por **Brendan Eich** mientras trabajaba en Netscape.
- Su propósito inicial era hacer que las páginas web fueran **interactivas** sin necesidad de recargar.
- Se diseñó como un lenguaje **interpretado**, con una sintaxis similar a Java para facilitar su adopción.
- En 1997, se convirtió en un estándar a través de **ECMAScript (ES)**, gestionado por **ECMA International**.
- A pesar de su evolución, mantiene su **flexibilidad y dinamismo**, lo que ha llevado a su dominio en el desarrollo web.

### Evolución 📈 🔄
- JavaScript ha evolucionado constantemente con nuevas versiones de ECMAScript.
- **Versiones destacadas:**
  
  - **ECMAScript 3 (1999):**  
     Primera gran versión estándar.
  
  - **ECMAScript 5 (2009):**  
     Introducción de `strict mode` y mejoras en arrays y objetos.
  
  - **ECMAScript 6 (2015) - ES6:**  
     Introducción de `let` y `const`, funciones flecha, clases y `Promise`.
  
  - **ECMAScript 2017 - ES8:**  
     Añade `async/await` para programación asíncrona más sencilla.
  
  - **ECMAScript 2020 en adelante:**  
     Se añaden operadores como `??` (nullish coalescing) y mejoras en manejo de cadenas y módulos.

- Actualmente, JavaScript se usa **no solo en navegadores**, sino también en **backend (Node.js), aplicaciones móviles, IoT y más**.

---

## Paradigma y Tipo de Ejecución 🖥️

- **Paradigma:**  
  JavaScript es un lenguaje **multiparadigma**, soportando programación **imperativa, orientada a objetos y funcional**.
  - **Orientado a objetos basado en prototipos:** No usa clases tradicionales, sino objetos que pueden heredar directamente de otros objetos.
  - **Funcional:** Soporta funciones de orden superior y programación declarativa.
  - **Asíncrono y orientado a eventos:** Diseñado para manejar múltiples tareas sin bloquear la ejecución.

- **Tipo de ejecución:**  
  JavaScript es un lenguaje **interpretado**, ejecutado directamente en el navegador o en entornos como **Node.js**.
  - Su código se ejecuta línea por línea sin necesidad de compilación previa.
  - Los navegadores usan **motores JavaScript** como **V8 (Chrome, Node.js)** y **SpiderMonkey (Firefox)** para mejorar su rendimiento.

---

## Visión de futuro 🔮 🚀

- JavaScript sigue evolucionando con actualizaciones anuales en **ECMAScript**.
- Se enfoca en **mejoras de rendimiento, tipado estático opcional y compatibilidad con nuevos entornos**.
- La aparición de **WebAssembly (WASM)** podría cambiar su rol en el desarrollo web, permitiendo el uso de otros lenguajes en el navegador.
- Con **Deno** y la evolución de **Node.js**, JavaScript seguirá siendo clave en el backend.
- La integración con **machine learning, inteligencia artificial y desarrollo multiplataforma** marcará su futuro.

JavaScript sigue siendo un lenguaje esencial en el desarrollo web y más allá. Su versatilidad y adopción masiva lo han convertido en una de las tecnologías más influyentes en la industria del software. Con su continua evolución a través de ECMAScript, la integración con nuevas tecnologías como WebAssembly, inteligencia artificial y desarrollo multiplataforma, y su papel clave tanto en el frontend como en el backend, JavaScript mantiene su relevancia y seguirá siendo una pieza fundamental en el ecosistema tecnológico del futuro.

---

## Tipado de las variables 📌

JavaScript tiene un **tipado dinámico y débil**, lo que significa que el tipo de una variable puede cambiar en tiempo de ejecución.

### Tipos de datos principales en JavaScript:
- **Primitivos:**
  - **Números (`number`)**: Almacenan valores enteros y decimales.
  - **Cadenas (`string`)**: Representan texto.
  - **Booleanos (`boolean`)**: Pueden ser `true` o `false`.
  - **Null (`null`)**: Representa la ausencia de valor.
  - **Undefined (`undefined`)**: Indica que una variable no tiene un valor asignado.
  - **BigInt (`BigInt`)**: Permite manejar números extremadamente grandes.
  - **Símbolos (`Symbol`)**: Útiles para identificadores únicos.

- **Estructuras de datos:**
  - **Objetos (`Object`)**: Colecciones de pares clave-valor.
  - **Arrays (`Array`)**: Listas ordenadas de valores.
  - **Map y Set**: Colecciones avanzadas para almacenamiento eficiente de datos.

### Conversión de tipos en JavaScript:
- **Conversión implícita (coerción de tipos):**  
   JavaScript intenta convertir tipos automáticamente en ciertas operaciones (`"5" + 2 → "52"`).
- **Conversión explícita:**  
   Se pueden usar funciones como `parseInt()`, `parseFloat()`, `String()`, `Number()` para convertir valores manualmente.
