# Universidad Central de Venezuela<br>Facultad de Ciencias<br>Escuela de Computación<br>Lenguajes y Compiladores<br>Semestre 2-2026
## Proyecto: Procesador para el lenguaje COOL (`COOLc`)

---

## Descripción general

COOL (*Classroom Object Oriented Language*) es un lenguaje orientado a objetos propuesto por Alexander Aiken para ser utilizado en cursos de Compiladores en pregrado. El objetivo de este proyecto es diseñar e implementar un procesador de COOL (`COOLc`) que cubra las fases de análisis léxico, análisis sintáctico, análisis semántico y un *backend* configurable (núcleo de normalización más una alternativa elegida de las opciones de la Entrega 4).

Tanto el **lenguaje de programación de implementación** (por ejemplo: **Python**, **C++**, **Kotlin**, Java, Rust, etc.) como el **generador de analizadores** (ANTLR 4, Flex/Bison, Lark, PLY, entre otros) son de **libre elección** por parte de cada equipo, siempre que se respeten los contratos de entrada/salida, las herramientas sean libres y el proyecto pueda compilarse y ejecutarse desde línea de comandos sin depender de un IDE.

---

## Aspectos generales de las entregas

`COOLc` se desarrollará en cuatro (4) etapas: **lexer**, **parser**, **analizador semántico** y **backend (núcleo + menú)**. Cada etapa requiere el producto de la anterior para ser desarrollada.

### Entrega 1 — Analizador Léxico (Lexer) *(una semana)*

El objetivo de esta etapa es producir el analizador léxico que permite obtener los tokens/lexemas presentes en los programas escritos en COOL. Para esta entrega se debe:

- Identificar los componentes léxicos presentes en un programa COOL (incluyendo palabras reservadas insensibles a mayúsculas/minúsculas salvo `true` y `false`, comentarios de línea `--`, comentarios multilínea anidados `(* ... *)` y literales de cadena con secuencias de escape).
- Con la ayuda de un generador de analizadores lexicográficos (o implementación equivalente justificada), definir el Analizador Léxico encapsulado en una clase o módulo (`Lexer`).
- Escribir un programa principal de prueba que reciba como argumento la ruta del programa COOL a analizar y produzca en la **salida estándar (`stdout`)** la lista de componentes léxicos (tokens), sus lexemas asociados y propiedades.
- Por simplicidad, puede asumir que si un programa COOL posee más de una clase, éstas se encuentran en un mismo archivo (`.cl`).
- La lista de componentes léxicos debe contener un componente por línea, en el siguiente formato:
  ```text
  <lexema>:<identificador_lexico>:<linea>
  ```
- Los posibles errores lexicográficos deben reportarse en la **salida estándar de error (`stderr`)** con código de retorno distinto de `0`, usando el formato:
  ```text
  error léxico (n): <mensaje>
  ```
  donde `n` denota el número de línea donde se detectó el error y `<mensaje>` la descripción del error encontrado.

---

### Entrega 2 — Analizador Sintáctico (Parser) *(dos semanas)*

El objetivo de esta etapa es producir el analizador sintáctico que verifica la estructura gramatical y construye el árbol de sintaxis abstracta (AST) correspondiente al programa COOL de entrada. Para esta entrega se debe:

- Con la ayuda de un generador de analizadores sintácticos, definir el Analizador Sintáctico (`Parser`) que verifique la sintaxis de un programa COOL (respetando la precedencia y asociatividad de operadores definidas en el manual de COOL) y produzca una estructura de datos (AST) con la información requerida para la validación semántica y el *backend*.
- Escribir un programa principal de prueba que reciba como argumento el programa COOL a analizar y produzca un archivo con extensión `.as` que refleje la sintaxis abstracta de cada clase del programa COOL, siguiendo la gramática BNF:
  ```text
  archivo       = nodo
  nodo          = "(" idNodo listaSubNodos ")"
  listaSubNodos = nodo listaSubNodos | []
  ```
  donde `[]` denota vacío. Puede proponer otra representación textual (por ejemplo, JSON) para el AST, siempre y cuando la defina y justifique en la documentación.
- Reportar los posibles errores sintácticos en `stderr` (con código de retorno distinto de `0`) usando el formato:
  ```text
  error sintáctico (n): <mensaje>
  ```

---

### Entrega 3 — Verificador Semántico y Tabla de Símbolos *(tres semanas)*

El objetivo de esta etapa es realizar las verificaciones semánticas, anotar el AST con tipos e implementar la tabla de símbolos. Para esta entrega se debe:

- Identificar e implementar las validaciones semánticas para los programas de entrada (jerarquía de clases sin ciclos, existencia de `Main.main()`, ámbitos y *shadowing* en `let` y atributos, verificación de tipos en expresiones, conformidad de subtipos, redefinición válida de métodos, despacho dinámico y estático `e@T.m(...)`).
- Implementar la clase o módulo `TablaDeSimbolos` que almacena la información de clases, atributos, métodos, ámbitos e identificadores de los programas COOL analizados.
- Integrar el Lexer y el Parser de manera que se construya/actualice la tabla de símbolos y se genere un **AST anotado con tipos**.
- Escribir un programa de prueba que reporte el contenido de la tabla de símbolos en formato **JSON**, mostrando para cada clase/identificador sus atributos asociados (tipo, ámbito, firma, línea de declaración, etc.).
- Reportar los posibles errores semánticos en `stderr` (con código de retorno distinto de `0`) usando el formato:
  ```text
  error semántico (n): <mensaje>
  ```

---

### Entrega 4 — Backend: núcleo común + opciones de especialización *(cuatro semanas)*

Esta última entrega sigue un esquema **híbrido (núcleo obligatorio + menú a elección)** a partir del **AST anotado con tipos** y la **Tabla de Símbolos** generados en la Entrega 3. Cada equipo deberá implementar el núcleo común y elegir **una (1) alternativa del menú** (informándola al profesor al cerrar la Entrega 3).

#### A. Núcleo obligatorio *(para todos los equipos)*
- **Normalización del AST anotado:** transformar explícitamente las construcciones propias de COOL antes de generar código o ejecutar (p. ej. descomposición de `let` múltiples en `let` anidados simples, inicialización explícita de valores por defecto `Int = 0`, `String = ""`, `Bool = false`, resolución explícita de herencia de atributos/métodos y manejo del despacho estático `e@T.m(...)`). Debe ofrecerse una opción para inspeccionar esta representación normalizada (p. ej. `--dump-ir` o `--dump-ast`).
- **Soporte de biblioteca base (*runtime* mínimo de COOL):** implementar las operaciones estándar de `Object` (`abort`, `type_name`, `copy`), `IO` (`out_string`, `out_int`, `in_string`, `in_int`) y `String` (`length`, `concat`, `substr`), conectando la E/S con `stdin` y `stdout`.

#### B. Menú de alternativas *(elegir una)*
1. **Opción 1 — Transpilador fuente-a-fuente (`COOL2Python`, `COOL2Java`, `COOL2JS/TS` o `COOL2C++`):** traducir el programa COOL a código equivalente legible y ejecutable en el lenguaje destino elegido, respetando los tipos, herencia, despacho estático y la naturaleza **orientada a expresiones** de COOL (`if-then-else`, `let`, bloques `{ ... }`, `case`). El código generado debe compilar/ejecutar correctamente y producir la salida esperada.
2. **Opción 2 — Generador de Código Intermedio (C3D/TAC) + optimizaciones + intérprete de C3D:** traducir el AST normalizado a Código de Tres Direcciones (cuádruplas con temporales, etiquetas, saltos condicionales, llamadas y despacho de métodos), implementar al menos **dos (2) optimizaciones locales** sobre el IR (p. ej. *constant folding*, propagación de copias o eliminación de código muerto) mostrando el C3D antes y después de optimizar, e incluir un intérprete minimalista de C3D que ejecute el programa resultante.
3. **Opción 3 — Intérprete operacional con entorno y almacén (`COOLint`):** ejecutar el AST normalizado siguiendo la semántica operacional de COOL (entorno `E`, almacén/*heap* `S` y pila de registros de activación), proveyendo un modo `--debug` / `--trace` que permita inspeccionar el contenido de los registros de activación y el estado de ejecución en cada invocación.
4. **Bono opcional (extensión avanzada):** generación hacia *WebAssembly Text* (`.wat`) ejecutable en Node.js o `wasmtime` para el subconjunto acordado de COOL.

---

## Uso de Modelos de Lenguaje (LLMs) y agentes

En este curso **se permite y fomenta el uso responsable de LLMs y agentes de código** como herramienta de apoyo para acelerar el desarrollo, siempre que el equipo conserve el control arquitectónico y el dominio técnico **completo** de la solución.

- **Actividades recomendadas para apoyar con LLM:** generación amplia de casos de prueba (válidos, inválidos y casos borde del manual de COOL), *scaffolding* de compilación y CI (`Makefile`, scripts, GitHub Actions), serializadores (`.as` / JSON), prototipado inicial de gramáticas y biblioteca *runtime*, y revisión cruzada del código contra la especificación de COOL.
- **Trazabilidad obligatoria en el repositorio:** todo equipo que utilice LLMs o arneses de agentes deberá subir a la carpeta `ai/` del repositorio:
  1. Los archivos de configuración/instrucciones del arnés utilizado (por ejemplo: `GEMINI.md`, `instructions.md`, `AGENTS.md`, `CLAUDE.md`, reglas o *skills* propios).
  2. Los *prompts* representativos empleados en cada entrega (en `ai/prompts/`).
  3. Una **bitácora de uso de IA (`ai/bitacora_ia.md`)** donde documenten qué tareas delegaron, **errores o alucinaciones del LLM por entrega** detectados mediante sus pruebas y cómo fueron corregidos.
- **Responsabilidad y autoría:** el uso de LLMs no exime del conocimiento profundo de ninguna línea entregada. Cada entrega contará con verificación automatizada y **defensa técnica individual** (incluyendo preguntas sobre el código y pequeñas modificaciones en vivo sin asistencia de IA).

---

## Condiciones de las entregas y repositorio en GitHub

- **Entrega vía GitHub:** el proyecto se desarrollará en un repositorio de GitHub (privado con acceso otorgado al profesor). Cada entrega se formalizará creando un ***tag* oficial** (`v1-lexer`, `v2-parser`, `v3-semant`, `v4-final`) antes de la fecha y hora límite.
- **Estructura sugerida del repositorio:**
  ```text
  repo-equipo/
  ├── README.md                 # Instrucciones de compilación/uso (sin IDE), lenguaje y alcance COOL
  ├── Makefile                  # (o scripts build.sh / test.sh) con targets reproducibles
  ├── .github/
  │   └── workflows/
  │       └── ci.yml            # (Recomendado) Compilación y ejecución automática de pruebas
  ├── src/                      # Gramáticas, código fuente del compilador y biblioteca runtime
  ├── tests/                    # Casos de prueba por fase (válidos e inválidos con salida esperada)
  ├── docs/                     # Documentación técnica en Markdown o HTML (arquitectura, AST, IR)
  └── ai/                       # Artefactos de LLMs/agentes
      ├── AGENTS.md             # Reglas/contexto configurados para el arnés de agentes
      ├── prompts/              # Prompts clave o skills utilizados por entrega
      └── bitacora_ia.md        # Decisiones, errores del LLM detectados y correcciones
  ```
- **Interfaz CLI y compilación reproducible:** el proyecto debe compilarse y ejecutarse sin dependencias de IDEs, con herramientas libres y un `Makefile` (o scripts `build.sh` / `run.sh` / `test.sh`). Se recomienda exponer un punto de entrada uniforme:
  ```bash
  ./coolc --lex archivo.cl
  ./coolc --parse archivo.cl
  ./coolc --semant archivo.cl
  ./coolc --run archivo.cl       # o --compile archivo.cl (según la opción elegida en Entrega 4)
  ```
- **Lenguajes y generadores sugeridos (elección libre):**

| Lenguaje | Generadores recomendados | Construcción sin IDE |
| :--- | :--- | :--- |
| **Python** | ANTLR 4 (target Python3), Lark, PLY | `venv` + `requirements.txt` / `pyproject.toml` |
| **C++** | Flex + Bison, ANTLR 4 (target C++) | `Makefile` o `CMake` con `g++` / `clang++` |
| **Kotlin** | ANTLR 4 (target Java/Kotlin) | `Gradle` (`./gradlew`) o `kotlinc` vía `Makefile` |
| **Otros** (Java, Rust, Go, TS...) | ANTLR 4, Flex/Bison, pest/lalrpop, etc. | Herramienta estándar CLI libre |

- Toda documentación debe entregarse en **Markdown (`.md`)**, **HTML** o texto plano; no se aceptan documentos Word (`.doc`/`.docx`).
- **Grupos de dos (2) personas.** A la brevedad, cada equipo deberá notificar al profesor los integrantes, el enlace al repositorio GitHub, el lenguaje de programación y el generador elegido.
- **Evaluación: ** combina entregas parciales y entrega final en cuatro dimensiones:
  1. **Corrección funcional (30%):** pruebas automatizadas (incluyendo batería oculta del profesor) y cumplimiento estricto de formatos de sal`ida y error.
  2. **Defensa técnica individual y micro-cambio en vivo (40%):** dominio real del código, explicación de decisiones y modificación acotada sin IA (nota diferenciable por integrante).
  3. **Ingeniería, Git y uso crítico de IA (15%):** commits incrementales y balanceados, calidad de la suite de pruebas propia y rigurosidad de `ai/` (`AGENTS.md`, prompts y `bitacora_ia.md`).
  4. **Diseño de compiladores y documentación (15%):** separación limpia de fases, diseño del AST/tabla de símbolos/normalización y reproducibilidad.
- **Fechas de las entregas** *(antes de las 11:59 p.m., GMT-4 / VET, mediante tag en GitHub)*:
  - **Entrega 1 (`v1-lexer`):** *[Semana 6]*
  - **Entrega 2 (`v2-parser`):** *[Semana 8]*
  - **Entrega 3 (`v3-semant`):** *[Semana 10]*
  - **Entrega 4 (`v4-final`):** *[Semana 14]*

---

## Descripción del lenguaje COOL

La descripción oficial de COOL —características, gramática léxica/sintáctica, reglas de tipado y semántica operacional— se encuentra en el [Manual de COOL (PDF)](https://theory.stanford.edu/~aiken/software/cool/cool-manual.pdf) de Alexander Aiken. Oportunamente se confirmará si alguna característica avanzada (como `SELF_TYPE` completo o determinadas variantes de `case`) quedará como opcional o bono; no obstante, se recomienda contemplar toda la sintaxis en las Entregas 1 y 2.

Have fun!

---
*Eugenio Scalise — diciembre 2026*
*Última modificación: 11 de diciembre de 2026*
