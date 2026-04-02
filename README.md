# Libft

[Español](#español) | [English](#english)

---

## Español

**Libft** es un proyecto personal (parte del currículo de la escuela 42) donde implementé mi propia biblioteca de funciones estándar de C. El objetivo es entender en profundidad cómo funcionan internamente estas funciones tan utilizadas, gestionando la memoria, la manipulación de cadenas y la conversión de tipos sin depender de las implementaciones por defecto de la librería estándar de C (`<string.h>`, `<stdlib.h>`, `<ctype.h>`, etc.).

### 📚 Descripción

Este proyecto consiste en la creación de una biblioteca estática `libft.a` que compila decenas de funciones útiles. Nos permite crear una base sólida de herramientas de programación en C que pueden ser reutilizadas en futuros proyectos.

#### Funciones incluidas
- **Manipulación de caracteres**: `ft_isalpha`, `ft_isdigit`, `ft_isalnum`, `ft_isascii`, `ft_isprint`, `ft_toupper`, `ft_tolower`
- **Manipulación de cadenas**: `ft_strlen`, `ft_strlcpy`, `ft_strlcat`, `ft_strchr`, `ft_strrchr`, `ft_strncmp`, `ft_strnstr`, `ft_strdup`, `ft_substr`, `ft_strjoin`, `ft_strtrim`, `ft_split`, `ft_strmapi`, `ft_striteri`
- **Operaciones de memoria**: `ft_memset`, `ft_bzero`, `ft_memcpy`, `ft_memmove`, `ft_memchr`, `ft_memcmp`, `ft_calloc`
- **Conversión y manipulación de números**: `ft_atoi`, `ft_itoa`
- **Escritura en File Descriptors**: `ft_putchar_fd`, `ft_putstr_fd`, `ft_putendl_fd`, `ft_putnbr_fd`

### 🛠️ Compilación

Asegúrate de tener `make` y un compilador de C (como `gcc` o `clang`) instalados.

```bash
git clone https://github.com/Juansito19/libft.git
cd libft
make
```

Esto generará la biblioteca `libft.a` y los archivos objeto correspondientes. También puedes usar `make clean` para borrar los objetos, o `make fclean` para borrar todo lo generado.

### 🚀 Uso

Incluye el archivo de cabecera en tu proyecto y enlaza la biblioteca generada:

```c
#include "libft.h"
```

Compila tu código junto con `libft.a`:

```bash
gcc main.c libft.a -o mi_programa
```

Luego, puedes usar cualquier función de la biblioteca en tu código:

```c
#include "libft.h"

int main(void)
{
    ft_putendl_fd("Hola, Libft funciona!", 1);
    return (0);
}
```

### 📝 Notas sobre la implementación
- Proyecto desarrollado en **C**, siguiendo buenas prácticas de manejo de memoria y modularidad.
- Implementación de cada función siguiendo estrictamente sus comportamientos descritos en los manuales (`man`).
- El código es portable y no depende de funciones prohibidas por "La Norma" de la escuela 42.

### 📂 Estructura del proyecto
- `*.c`: Archivos fuente de las implementaciones de cada función.
- `libft.h`: Archivo de cabecera con todas las declaraciones de funciones y macros.
- `Makefile`: Archivo de configuración para automatizar y gestionar la compilación de la biblioteca.

---

## English

**Libft** is a personal project (part of the 42 school curriculum) where I implemented my own custom C standard library. The goal is to deeply understand how these widely used functions work internally, managing memory, string manipulation, and type conversion without relying on the default implementations of the C standard library (`<string.h>`, `<stdlib.h>`, `<ctype.h>`, etc.).

### 📚 Description

This project involves compiling a static library `libft.a` containing dozens of useful functions. It provides a solid foundation of C programming tools that can be reused in all future 42 projects.

#### Supported Functions
- **Character manipulation**: `ft_isalpha`, `ft_isdigit`, `ft_isalnum`, `ft_isascii`, `ft_isprint`, `ft_toupper`, `ft_tolower`
- **String manipulation**: `ft_strlen`, `ft_strlcpy`, `ft_strlcat`, `ft_strchr`, `ft_strrchr`, `ft_strncmp`, `ft_strnstr`, `ft_strdup`, `ft_substr`, `ft_strjoin`, `ft_strtrim`, `ft_split`, `ft_strmapi`, `ft_striteri`
- **Memory operations**: `ft_memset`, `ft_bzero`, `ft_memcpy`, `ft_memmove`, `ft_memchr`, `ft_memcmp`, `ft_calloc`
- **Number conversion & manipulation**: `ft_atoi`, `ft_itoa`
- **File Descriptor output**: `ft_putchar_fd`, `ft_putstr_fd`, `ft_putendl_fd`, `ft_putnbr_fd`

### 🛠️ Compilation

Ensure you have `make` and a C compiler (like `gcc` or `clang`) installed.

```bash
git clone https://github.com/Juansito19/libft.git
cd libft
make
```

This will generate the `libft.a` library along with its object files. You can also use `make clean` to remove object files, or `make fclean` to remove everything generated.

### 🚀 Usage

Include the header file in your project and link the generated library:

```c
#include "libft.h"
```

Compile your code together with `libft.a`:

```bash
gcc main.c libft.a -o my_program
```

Then, you can use any function from the library in your code:

```c
#include "libft.h"

int main(void)
{
    ft_putendl_fd("Hello, Libft works!", 1);
    return (0);
}
```

### 📝 Implementation Notes
- Project developed in **C**, following good practices for memory management and modularity.
- Implementation of each function strictly matches the behavior described in their manual pages (`man`).
- The code is portable and does not rely on any functions forbidden by the 42 School "Norm" (Norminette).

### 📂 Project Structure
- `*.c`: Source files containing the actual implementation of each function.
- `libft.h`: Header file containing all function prototypes and macros.
- `Makefile`: Build configuration file to automate and manage the library compilation.
