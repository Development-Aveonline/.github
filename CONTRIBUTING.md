# Cómo se contribuye en Aveonline

Este archivo vale para **todos los repos de la organización que no tienen su propio
`CONTRIBUTING.md`**. Las reglas completas están en el `CLAUDE.md` y el `AGENTS.md` de cada repo
(los dos dicen lo mismo y se generan de la misma fuente). Lo propio de un repo va en su
`README.md` o en su propio `CONTRIBUTING.md`.

## Antes de escribir código

- Todo trabajo pertenece a un **issue de Linear** (`AVE-n`) y a un proyecto. Búscalo antes de abrir
  uno nuevo: no dupliques.
- El trabajo de producto tiene un **SPEC** revisado antes del código, en
  `app-v2/proyectos/<nodo>/<proyecto>/spec.md`.
- **Nunca subas `.env`, llaves, tokens ni credenciales.** Si encuentras uno expuesto, avísalo de
  inmediato sin copiar su valor.

## Commits

- En **español**, con prefijo `Feat:`, `Fix:`, `Docs:` o `Chore:`, y el **porqué** del cambio.
- Nombra el issue (`AVE-n`) en el commit o en el PR. **No** se usa el token antiguo entre corchetes.
- Agrega solo los archivos que cambiaste a propósito (nada de `git add -A` a ciegas).

## Ramas, PR y despliegue

- Todo cambio entra por **pull request**; no hay push directo a la rama principal.
- **En varios repos, fusionar a la rama principal ES desplegar a producción.** Revisa el
  `README.md` del repo antes de fusionar.
- La fusión la hace una **persona**, con la CI en verde y sin conflictos. Ningún agente de IA
  aprueba ni fusiona PR, ni activa el auto-merge.
- Quien hizo el último push no puede aprobar su propio PR.

## Lo que la CI verifica

- **Un gate rojo no se salta.** Si el gate está mal, se corrige el gate.
- Ninguna credencial nueva en el código: el escaneo de secretos bloquea el PR.

## Lo que no se toca sin pruebas y sin hablar

- **Facturación, cartera, billetera y transportadoras:** no se tocan sin pruebas que las blinden.
- **Sin migración versionada no hay cambios de esquema (DDL).**
- **Ninguna escritura de prueba en bases de producción.**

## Antes de abrir el PR

La plantilla (`.github/pull_request_template.md`) tiene la lista completa. Los cuatro que más se
olvidan:

1. **Timeout** en toda llamada nueva a un tercero.
2. **`WHERE` o `LIMIT`** en toda lectura nueva.
3. **Idempotencia** si la operación crea algo con valor.
4. **Qué NO se verificó**: se dice, no se omite.

## Si una regla estorba

No se discute en el PR ni se ignora: se deja un archivo en `.harness/mejoras/` con la regla, el
caso real, la propuesta y qué se rompe si se aplica. Lo revisan Juan Fernando, Alejandro o Andrés,
y **también responden cuando rechazan**.