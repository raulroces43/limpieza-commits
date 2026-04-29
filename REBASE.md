# Limpieza de commits con git rebase -i

## Situación inicial

En esta práctica creé varios commits con mensajes poco claros para simular un historial desordenado.

Los mensajes iniciales eran:

- `Cambios`
- `Arreglos`
- `Actualización de cosas`

Estos commits  no describían correctamente los cambios realizados, por lo que era necesario limpiar el historial del repositorio.

## Proceso

### 1. Revisión del historial

Primero revisé el historial de commits con el siguiente comando:

```bash
git log --oneline
```

Esto me permitió comprobar los commits existentes y ver que los mensajes no eran suficientemente descriptivos.

### 2. Inicio del rebase interactivo

Después inicié un rebase interactivo sobre los últimos commits:

```bash
git rebase -i HEAD~3
```

Este comando abrió un editor donde pude decidir qué hacer con cada commit.

### 3. Modificación de los commits

En el editor de rebase cambié las instrucciones para limpiar el historial.

Utilicé:

- `reword` para cambiar el mensaje del commit.
- `squash` para fusionar commits innecesarios.

La configuración utilizada fue similar a esta:

```text
reword 4f1216e Cambios
squash <commit> Arreglos
squash <commit> Actualización de cosas
```

De esta forma, varios commits poco claros quedaron fusionados en un único commit más descriptivo.

### 4. Nuevo mensaje del commit

Después de guardar el rebase, Git abrió una pantalla para escribir el nuevo mensaje del commit.

El mensaje final utilizado fue:

```text
Crear archivo de notas con contenido inicial
```

Este mensaje es más claro porque explica mejor qué se añadió al repositorio.

### 5. Comprobación del historial

Para comprobar que el historial había quedado limpio, ejecuté:

```bash
git log --oneline
```

El historial final quedó con un commit claro:

```text
7997418 Crear archivo de notas con contenido inicial
953442d Initial commit
```

### 6. Actualización del repositorio remoto

Como el historial fue reescrito, fue necesario actualizar GitHub usando:

```bash
git push --force
```

Este comando permitió sustituir el historial remoto por el historial corregido en local.


## Aprendizaje

Con esta práctica he aprendido a utilizar `git rebase -i` para limpiar el historial de commits.

También he comprendido la diferencia entre `reword`, que sirve para cambiar mensajes, y `squash`, que sirve para fusionar commits.

Además, he aprendido que cuando se reescribe el historial de Git es necesario usar `git push --force` para actualizar el repositorio remoto.
