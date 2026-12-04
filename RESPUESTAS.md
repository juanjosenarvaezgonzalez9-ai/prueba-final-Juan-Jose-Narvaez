# Respuestas Evaluación Final

### a. ¿Qué diferencia hay entre fork, clone y rama?
Un fork es cuando saco una copia de un repositorio de otra persona hacia mi propia cuenta de GitHub. Clonar  es descargar un repositorio de GitHub a mi computador para poder editarlo. Y una rama (branch) es una línea aparte dentro del mismo proyecto donde trabajo mis cambios sin dañar lo que ya funciona en `main`

### b. ¿Cuándo se usa git revert y cuándo git reset --soft?
`git revert` lo uso cuando el commit ya se subió a GitHub, porque crea un commit nuevo que deshace el cambio sin borrar ni dañar el historial del repositorio. En cambio, `git reset --soft` lo uso solo en commits locales que todavía no he subido, cuando quiero devolver el commit pero dejar mis archivos listos en staging sin perder lo que hice

### c. Si un proyecto está en la versión 1.2.0, ¿qué versión sigue si se agrega una funcionalidad? ¿y si se corrige un error?
Si se agrega una funcionalidad nueva pasa a la versión `1.3.0`, y si solo se corrige un error pasa a la `1.2.1`.

### d. ¿Para qué sirve un pull request y por qué debe revisarlo otra persona?
Sirve para proponer que los cambios de una rama se integren a otra y ver qué se modificó antes de unirlo. Debe revisarlo otra persona del equipo para detectar errores que a uno se le pudieron pasar y evitar que se suba código dañado a la rama principal

### e. ¿Qué tipo de archivos no se deben subir a un repositorio y cómo se evita?
No se deben subir archivos con contraseñas, llaves o datos privados (como los `.env`), ni carpetas muy pesadas de dependencias o entornos virtuales como `node_modules` o `venv`. Para evitar que se suban se crea un archivo `.gitignore` en la raíz del proyecto y se escriben ahí los nombres o extensiones que Git debe ignorar