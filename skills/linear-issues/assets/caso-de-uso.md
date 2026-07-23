# Template: Caso de uso

Especificación de comportamiento complejo. Se inserta dentro de una Feature o Bug; no reemplaza su template.

> Un caso de uso **no es** una historia de usuario. Describe la interacción del sistema y debe especificar, como mínimo, el flujo principal y los caminos alternativos o de error relevantes.

**Reglas del equipo:**
- Un caso de uso cubre UN flujo principal. Flujos paralelos (por ejemplo, despacho y retiro en bodega) son casos de uso separados, cada uno en su propia sub-issue.
- El issue padre (historia de usuario) conserva el contexto, los criterios de aceptación generales y el diagrama de visión de conjunto; el detalle vive en las sub-issues.
- El manejo de fallos transversal (reintentos, configuración faltante) se especifica una sola vez en el issue de infraestructura correspondiente; los casos de uso referencian sus garantías en lugar de duplicarlas.

```markdown
## Caso de uso: <nombre>

- Actor principal:
- Actores o sistemas secundarios:
- Objetivo:
- Disparador:
- Precondiciones:

## Flujo principal (happy path)
1. <El actor inicia...>
2. <El sistema valida...>
3. <El sistema ejecuta...>
4. <Resultado exitoso observable.>

## Flujos alternativos y excepciones (unhappy paths)
### A1 — <condición alternativa>
1. <Desvío respecto del paso N.>
2. <Respuesta del sistema.>
3. <Resultado o retorno al flujo principal.>

### E1 — <error o regla de rechazo>
1. <Condición que genera el error.>
2. <Respuesta esperada del sistema.>
3. <Estado final y mensaje o acción de recuperación.>

## Postcondiciones
- Éxito:
- Fallo:

## Reglas de negocio
- ...
```
