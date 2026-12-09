# Guía de Git

## Ciclo de trabajo con ramas 

| Paso | Comando  | Qué hace |
|---|---|---|
| 1 | `git switch -c nombre` | Crear una rama y pasarme a ella |
| 2 | `git add archivo` | Elegir qué entra en la foto |
| 3 | `git commit -m "mensaje"` | Sacar la foto (se guarda en mi PC) |
| 4 | `git switch main` | Volver a la rama principal |
| 5 | `git merge nombre` | Traer los cambios de la rama a main |
| 6 | `git push` | Subir todo a GitHub |
| 7 | `git branch -d nombre` | Borrar la rama que ya no uso |

## Para ver qué está pasando

- `git status`: en qué rama estoy y qué cambió
- `git log --oneline`: el historial de commits
- `git branch`: lista de ramas (la actual tiene `*`)

## Ideas clave

- commit = guardar en mi PC. push = subir a GitHub.
- Para hacer merge, primero me paro en la rama que recibe.
- Fast-forward = main no cambió, así que Git solo la adelanta.


## Sincronizar con GitHub

- Empezar cada sesión con `git pull` y terminar con `git push`.
- `git pull`: consulta GitHub y trae los cambios que mi PC no tiene.
- `git fetch`: solo consulta GitHub y actualiza `origin/main`, sin tocar mis archivos.
- `git log --oneline origin/main..main`: muestra los commits que tengo y GitHub no (lo que va a subir el push).
- "Adelantada por N commits" = tengo N commits sin subir.

## Leer el gráfico (`git log --oneline --all --graph`)

- Se lee de abajo (lo más viejo) hacia arriba (lo más nuevo).
- `*` = un commit.
- `HEAD -> main` = dónde estoy yo (mi PC).
- `origin/main` = la rama main en GitHub. `origin/HEAD` = la rama principal de GitHub (se puede ignorar).
- Si `main` y `origin/main` están en el mismo commit, mi PC y GitHub están iguales.
- Columna recta = historia lineal (puede haber habido una rama unida con fast-forward).
- Columna que se abre a la derecha y vuelve = trabajo en paralelo unido con un commit de merge.
- Para salir de un log largo: `q`.

## Conflictos de merge

- Pasan cuando dos ramas cambian la misma línea del mismo archivo de forma distinta.
- Git marca el archivo así:
  - `<<<<<<< HEAD` = empieza mi versión (la rama donde estoy).
  - `=======` = separador.
  - `>>>>>>> otra-rama` = termina la versión de la otra rama.
- Para resolver: abro el archivo, dejo el texto como quiero que quede, borro las marcas, y hago `git add` + `git commit`.
- Para cancelar todo el merge: `git merge --abort`.

## Deshacer el último commit (sin perder el trabajo)

- `git reset --soft HEAD~1`: borra el último commit, pero deja el cambio preparado para un commit nuevo.
- `HEAD~1` = un commit antes del actual.
- Solo con commits que todavía no subí con push.

## Recordatorios

- Merge y push, siempre desde main.
- `git status` solo informa sobre la rama actual, no sobre las demás ramas.
- Árbol limpio = nada sin commit. Al día con GitHub = nada sin push. Son dos cosas distintas.
