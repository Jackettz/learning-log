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

