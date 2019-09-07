## VERBOS

ADD - añadir algo nuevo.

UPDATE - actualizar archivo, funcionalidad o trozo de código.

DELETE - eliminar archivo, funcionalidad o trozo de código.

FIX - arreglo de bugs.

## COMMIT EXAMPLE

ADD route login #issueNumber

_Si además, el commit sirve para cerrar una issue, debemos añadirle cualquier de los verbos que github propone para ello antes del #issueNumber: close, closes, closed; fixe, fixes, fixed, resolve, resolves, resolved_

Ejemplo: ADD route login close #2

## BRANCH NAMING

El modelo de naming que usaremos a la hora de trabajar en cada feature será: nombre-de-la-feature-#issue

Ejemplo: git checkout -b feature/express-generator-#2