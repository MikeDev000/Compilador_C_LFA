# ccheck — Analizador léxico, sintáctico y semántico para un subconjunto de C

Proyecto Final II · Lenguajes Formales y Autómatas. En una sola ejecución analiza `entrada.c` en tres fases secuenciales (léxica → sintáctica → semántica) con corte por fase y genera los reportes correspondientes.

## Subconjunto de C soportado

- Directivas `#include` y función principal `int main() { ... }`.
- Tipos primitivos: `int`, `float`, `char`, `bool` (declaraciones simples, múltiples e inicializadas).
- Estructuras de control: `if` / `else`, `while`, `for` (con declaración o expresión opcional en la inicialización) y `return`.
- Expresiones estratificadas por precedencia y asociatividad: aritméticas (`+`, `-`, `*`, `/`, `%`), asignación (`=`, `+=`, `-=`, `*=`, `/=`), relacionales (`==`, `!=`, `<`, `>`, `<=`, `>=`), lógicas (`&&`, `||`, `!`) y unario (`-`, `!`).
- Entrada/salida estándar: `printf()` y `scanf()` (operador `&` restringido a argumentos de `scanf`).

## Requisitos y plataformas

| Herramienta | Versión probada | Uso |
|---|---|---|
| `gcc` | 16.2.1 | Compilador C (`-std=c11`) |
| GNU Make | 4.4.1 | Automatización de build |
| Flex | 2.7.1 | Fase 1 (lexer en `lexer.l`) |
| GNU Bison | 3.8.2 (mínimo 3.6) | Fase 2 (parser LALR(1) en `parser.y`) |
| Graphviz (`dot`) | 16.1.2 | Opcional: `arbol.dot` → `arbol.png` |

- **Linux (Arch / Debian / Ubuntu):**
  - `sudo pacman -S gcc make flex bison graphviz`
  - `sudo apt install build-essential flex bison graphviz`
- **macOS:** el `Makefile` detecta automáticamente `bison` instalado vía Homebrew (`/opt/homebrew/opt/bison/bin/bison` o `/usr/local/opt/bison/bin/bison`).
- **Windows:** `main.c` soporta creación de directorios nativa (`_mkdir` bajo `_WIN32`). Si existe un binario precompilado (`ccheck.exe`), recompila con `make clean && make` para asegurar que incluya todas las fases reales (`STUBS=0`).

## Guía paso a paso en Windows 10

> Si solo quieres probar el programa sin compilarlo, puedes usar `ccheck.exe` directamente desde PowerShell o CMD; sin embargo, para compilar la versión completa con todas las fases reales (`STUBS=0`), necesitas un entorno Unix en Windows con **MSYS2**:

1. **Instalar MSYS2 en Windows 10 (una sola vez)**
   - **Opción A (PowerShell con `winget`):**
     ```powershell
     winget install -e --id MSYS2.MSYS2
     ```
   - **Opción B (instalador gráfico):** descarga e instala MSYS2 desde [msys2.org](https://www.msys2.org/) (deja la ruta por defecto `C:\msys64`).

2. **Instalar `gcc`, `make`, `flex`, `bison` y `graphviz` dentro de MSYS2**
   Busca en el menú Inicio de Windows la aplicación **"MSYS2 UCRT64"** y ábrela *(MSYS2 incluye su propio gestor de paquetes `pacman`, por eso este comando no se corre en PowerShell sino dentro de MSYS2 UCRT64)*:
   ```bash
   pacman -Syu
   pacman -S mingw-w64-ucrt-x86_64-gcc make flex bison mingw-w64-ucrt-x86_64-graphviz
   ```
   *(El paquete `mingw-w64-ucrt-x86_64-graphviz` es opcional; solo se necesita para `make dot`.)*

3. **Ir a la carpeta del proyecto**
   En la misma terminal **MSYS2 UCRT64**, entra al directorio del repositorio (en MSYS2 las unidades como `M:\` se escriben `/m/`):
   ```bash
   cd /m/Programacion/C/Compilador_C_LFA
   ```

4. **Compilar el analizador**
   Limpia archivos previos y compila el ejecutable con todas las fases reales:
   ```bash
   make clean && make
   ```
   Esto generará `ccheck.exe` (o `ccheck`) en la raíz del proyecto.

5. **Analizar un archivo `.c`**
   El proyecto no incluye un archivo llamado literalmente `entrada.c` (ese nombre es solo un ejemplo de uso); los archivos de prueba reales están en `pruebas/`. Puedes probar con uno existente o crear el tuyo propio:
   ```bash
   ./ccheck.exe pruebas/valido_general.c
   ```
   *(También puedes ejecutar `make run FILE=pruebas/valido_general.c` o pasar tu propio archivo, por ejemplo `./ccheck.exe mi_programa.c`.)*

6. **Ver los resultados**
   - **En pantalla:** verás el avance de las 3 fases y, si no hubo errores, la interpretación simbólica de `printf()` y `scanf()`.
   - **En la carpeta `salidas/`:** se generan automáticamente:
     - `salidas/tokens.txt` — lista de tokens encontrados.
     - `salidas/arbol.txt` — árbol de derivación en texto.
     - `salidas/arbol.dot` — árbol en formato Graphviz.
     - `salidas/errores.txt` — detalle de errores (si los hubo) o confirmación de análisis sin errores.
   - *(Opcional)* Si instalaste Graphviz, convierte el árbol a imagen PNG con:
     ```bash
     make dot
     ```
     Esto creará `salidas/arbol.png`.

7. **Probar detección de errores y la suite de pruebas**
   Puedes comprobar cómo responde cada fase ejecutando los casos con errores:
   ```bash
   ./ccheck.exe pruebas/error_lexico.c      # código de salida 1 (corta en Fase 1)
   ./ccheck.exe pruebas/error_sintactico.c  # código de salida 2 (corta en Fase 2)
   ./ccheck.exe pruebas/error_semantico.c   # código de salida 3 (reporta errores en Fase 3)
   ```
   O correr toda la batería de pruebas de una vez desde MSYS2 UCRT64:
   ```bash
   make test
   make test-lexer
   ```

## Compilar

```bash
make            # compila ./ccheck con todas las fases reales (STUBS=0)
make STUBS=1    # opcional: compila usando stubs.c en lugar de Dev 3 y Dev 4
make clean      # borra el binario, objetos y archivos generados por Flex/Bison
```

## Uso

```bash
./ccheck [-o dir_salida] [--tokens] [--tree [salida.dot]] [--sem] entrada.c
./ccheck -h | --help
```

Ejemplos y targets de `Makefile`:

```bash
./ccheck entrada.c                    # corre las 3 fases; salidas en salidas/
./ccheck -o otra_carpeta entrada.c    # salidas en otra carpeta
./ccheck --tokens entrada.c           # solo Fase 1 (imprime tabla en pantalla)
./ccheck --tree entrada.c             # hasta Fase 2 (genera arbol.txt y arbol.dot en salidas/)
./ccheck --tree copia.dot entrada.c   # hasta Fase 2 y guarda copia adicional en copia.dot
./ccheck --sem entrada.c              # hasta Fase 3 (comportamiento por defecto)
make run FILE=pruebas/valido_general.c
make dot                              # salidas/arbol.dot -> salidas/arbol.png
make test                             # corre pruebas/*.c y pruebas/dev1/*.c (salidas/<caso>/)
make test-lexer                       # compara Fase 1 contra pruebas/dev1/esperado/
```

### Archivos de salida

| Archivo | Fase | Contenido |
|---|---|---|
| `tokens.txt` | 1 | Tabla de tokens (`TIPO LEXEMA LÍNEA COL`). Siempre se genera completo aunque fallen fases posteriores. |
| `arbol.txt` | 2 | Árbol de derivación con sangrías, o el motivo por el que no se generó (`--tokens`, errores léxicos o sintácticos). |
| `arbol.dot` | 2 | Árbol en formato Graphviz (solo si la Fase 2 terminó sin errores). |
| `errores.txt` | 1–3 | Errores `archivo:línea:col: error[FASE]: mensaje` y notas de estado o fases omitidas. |

Si la Fase 3 finaliza sin errores semánticos, `interp.c` imprime en pantalla (`stdout`) la interpretación simbólica estática de las llamadas a `printf()` y `scanf()` sin ejecutar el programa.

### Corte por fase y códigos de salida

| Código | Significado | Nota registrada en `errores.txt` |
|---|---|---|
| `0` | Sin errores | `Análisis completado: sin errores léxicos, sintácticos ni semánticos` |
| `1` | Errores léxicos | `Fases sintáctica y semántica omitidas por errores léxicos` |
| `2` | Error sintáctico | `Fase semántica omitida por errores sintácticos` |
| `3` | Errores semánticos | — (se registran los errores `[SEM]` y el resumen en pantalla) |
| `4` | Error de uso o de E/S | — (argumentos inválidos, archivo fuente inexistente o fallo de E/S) |

Comportamiento por fase:
- **Fase 1 (léxica):** reporta *todos* los errores léxicos encontrados y continúa leyendo el archivo.
- **Fase 2 (sintáctica):** gramática LALR(1) sin conflictos (`%expect 0`); se detiene en el *primer* error sintáctico.
- **Fase 3 (semántica):** valida tabla de símbolos con pila de ámbitos, redeclaraciones, uso de variables no declaradas, compatibilidad de tipos, condiciones `bool` en `if`/`while`/`for`, retorno `int` en `main()` y especificadores de formato en `printf`/`scanf`; reporta *todos* los errores encontrados.

## Estructura del proyecto

```text
Makefile, README.md, .gitignore
token.h, token.c               Dev 1  Tabla de tokens e interfaz con Flex/Bison
diag.h, diag.c                 Dev 1  Reporte centralizado de errores y notas
lexer.l                        Dev 1  Fase 1: analizador léxico (Flex)
main.c, fases.h                Dev 1  Driver principal y contratos entre fases
stubs.c                        Dev 1  Implementaciones provisionales opcionales (make STUBS=1)
parser.y, ast.h                Dev 2  Fase 2: gramática LALR(1) y construcción del AST
semantico.c, interp.c,         Dev 3  Fase 3: análisis semántico, tabla de símbolos,
types.h, symtab.h, symtab.c           reglas de tipos e intérprete simbólico de E/S
arbol.c                        Dev 4  Impresión del AST a texto (arbol.txt) y Graphviz (arbol.dot)
pruebas/                       Casos de prueba generales y de regresión léxica (pruebas/dev1/)
salidas/                       Carpeta por defecto para los reportes generados
docs/                          Especificaciones, contratos e informes del proyecto
```

## Documentación

- [docs/INTERFACES.md](docs/INTERFACES.md): contratos entre módulos (tokens, errores, árbol, funciones invocadas por `main.c`) y guía de integración.
- [docs/dev1_seccion_lexica.md](docs/dev1_seccion_lexica.md): documentación de la fase léxica.
- [docs/first_dev1.md](docs/first_dev1.md): notas iniciales de integración de Dev 1.
- [docs/Workpath_Recortado_Analizador_C_v4.pdf](docs/Workpath_Recortado_Analizador_C_v4.pdf): especificación de trabajo del analizador.
