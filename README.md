*This project has been created as part of the 42 curriculum by rmedonca.*

# ft_printf

A custom C implementation of the standard `printf` function, developed as part of the **42 Lisboa** curriculum. It handles variadic arguments, common format specifiers, and returns the total number of characters printed.

## Overview

`ft_printf` replicates the core behavior of `stdio.h`'s `printf` without relying on internal output buffering from the standard library. The project is compiled into a static library (`libftprintf.a`) that can be linked directly into other C programs.

### Supported Conversions

* `%c` — Prints a single character
* `%s` — Prints a string
* `%p` — Prints a pointer address in hexadecimal format
* `%d` / `%i` — Prints a signed decimal (base 10) integer
* `%u` — Prints an unsigned decimal (base 10) integer
* `%x` / `%X` — Prints an unsigned hexadecimal (base 16) integer (lowercase / uppercase)
* `%%` — Prints a literal percent sign

### Key Concepts

* **Variadic functions:** Using `<stdarg.h>` (`va_start`, `va_arg`, `va_end`) to process a variable number of arguments.
* **Format string parsing:** Scanning the input string and dispatching each specifier to its corresponding handler.
* **Return value tracking:** Counting and returning the exact number of bytes written to standard output (`stdout`).
* **Static library creation:** Building and archiving object files with `ar` via a `Makefile`.

## Project Structure

Adjust file names below to match your repository:

* `ft_printf.h` — Function prototypes and required includes
* `ft_printf.c` — Core parsing loop and dispatcher
* `ft_printf_utils.c` *(or individual helper files)* — Printing helpers for characters, strings, numbers, and pointers
* `Makefile` — Build rules (`all`, `clean`, `fclean`, `re`)

## Compilation & Usage

Build the static library:

```bash
make
```

Include `ft_printf.h` in your C source file and link `libftprintf.a`:

```c
#include "ft_printf.h"

int main(void)
{
	int	count;

	count = ft_printf("Hello, %s! Number: %d | Hex: %x\n", "42", 42, 42);
	ft_printf("Characters printed: %d\n", count);
	return (0);
}
```

Compile your program with the library:

```bash
cc -Wall -Wextra -Werror main.c libftprintf.a -o printf_test
```

## Makefile Rules

* `make` / `make all` — Compiles the library (`libftprintf.a`)
* `make clean` — Removes object (`.o`) files
* `make fclean` — Removes object files and `libftprintf.a`
* `make re` — Rebuilds the library from scratch