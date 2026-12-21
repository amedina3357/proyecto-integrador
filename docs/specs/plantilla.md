# Especificación: <función>

- **Función:** número y título en `docs/requerimiento.md`
- **Estado:** borrador | aprobada

## Qué problema resuelve

Una o dos frases, en el lenguaje de quien lo pidió.

## Decisiones (preguntas abiertas resueltas)

| Pregunta | Decisión | Quién decidió |
|---|---|---|
| … | … | … |

## Criterios de aceptación

Cada criterio se puede comprobar con una prueba: datos concretos y un resultado esperado exacto (códigos HTTP, mensajes, horas, estados). Nada de «rápido», «correcto» o «amigable». Como máximo 6.

- **CA-01** · Dado … cuando … entonces …
- **CA-02** · Dado … cuando … entonces …
- **CA-03** · Dado … cuando … entonces …

## Fuera de alcance

Lo que esta función **no** incluye (para que nadie lo construya «por si acaso»).

## Cómo se comprueba

- Pruebas: archivo y nombre de cada prueba, con el criterio que comprueba (`CA-01`…).
- Comando: `npm test` termina con `fail 0`.
