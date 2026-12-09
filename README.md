# pipex

Reimplementación en C del operador pipe (`|`) de la shell, proyecto del cursus de 42.

![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Make](https://img.shields.io/badge/Make-427819?style=for-the-badge&logo=gnu&logoColor=white)
![42](https://img.shields.io/badge/42-000000?style=for-the-badge&logo=42&logoColor=white)

## Descripción

`pipex` reproduce el comportamiento de esta línea de shell:

```sh
< infile cmd1 | cmd2 > outfile
```

con esta llamada:

```sh
./pipex infile "cmd1" "cmd2" outfile
```

El programa abre el fichero de entrada, crea una tubería con `pipe()`, lanza dos procesos hijos con `fork()`
y redirige la entrada y salida de cada uno con `dup2()`, de modo que la salida de `cmd1` llega como entrada
a `cmd2` y el resultado se escribe en `outfile`.

![Diagrama de pipex](pipex.drawio.png)

## Características

- Valida el número de argumentos (`Usage: ./pipex infile cmd1 cmd2 outfile`).
- Crea o trunca `outfile` con permisos `0644`.
- Busca cada comando en las rutas de la variable `PATH` del entorno (`envp`) o lo ejecuta directamente si se
  pasa una ruta ejecutable.
- Separa los argumentos del comando con un `ft_split` propio.
- Cierra todos los descriptores que no usa cada proceso y espera a ambos hijos con `waitpid()`.
- Informa de los errores con `perror()` (fichero de entrada, fichero de salida, pipe, `dup2`, comando no
  encontrado).

## Estructura del proyecto

```
.
├── main.c          # Comprobación de argumentos y llamada a pipex()
├── pipex.c         # pipe, fork, procesos hijos y cierre de descriptores
├── child_cmd.c     # Redirecciones, búsqueda en PATH y execve
├── ft_split.c      # Separación de la cadena del comando
├── utils.c         # error_exit, ft_strjoin, ft_strncmp, ft_strlen
├── pipex.h
├── Makefile
├── run_tests.sh    # Pruebas automáticas contra la shell
└── infile          # Fichero de entrada usado por las pruebas
```

## Compilación

```sh
make        # genera el ejecutable ./pipex
make clean  # borra los .o
make fclean # borra los .o y el ejecutable
make re     # recompila desde cero
```

Se compila con `cc -Wall -Wextra -Werror`.

## Uso

```sh
./pipex infile "cat" "wc -l" outfile
# equivale a: < infile cat | wc -l > outfile

./pipex infile "grep pipex" "head -n 3" outfile
# equivale a: < infile grep pipex | head -n 3 > outfile
```

## Pruebas

`run_tests.sh` ejecuta `pipex` con varias combinaciones de comandos (`cat | wc -l`, `cat | grep`,
`ls -la | grep`, `cat | head`, `cat | tail`) y compara el resultado con el de la shell:

```sh
make
./run_tests.sh
```

El flujo de GitHub Actions (`.github/workflows/msbuild.yml`) compila el proyecto y lanza estas pruebas en cada
push y pull request a `main`.

## Objetivo del subject

El proyecto de 42 pide manejar procesos y descriptores de fichero en UNIX: `pipe`, `fork`, `dup2`, `execve`,
`access` y `waitpid`, respetando la Norma de 42 (norminette) y sin fugas de memoria.

## Autor

Ariel Arcos — [@0xARCOS](https://github.com/0xARCOS)
