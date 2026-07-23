# Template: QA / Testing

Validación planificada de alcance relevante o de riesgo; puede ser un sub-issue cuando pertenece a una entrega mayor.

> Usar para una validación que requiera alcance, datos o seguimiento propio. Si solo valida una Feature o Bug pequeño, incorporar la validación en su sección de verificación.

**Regla del equipo:** no predefinir checklists de casos de prueba al crear el issue. Cada tester decide qué prueba y qué no, para no sesgar el criterio de validación. Este template define alcance, riesgo y entorno; los casos de prueba los completa quien ejecuta la validación.

```markdown
## Alcance de la validación
- Issue, PR o entrega a validar:
- Riesgo que se busca cubrir:
- Fuera de alcance:

## Entorno y precondiciones
- Entorno:
- Versión o commit:
- Datos, usuarios y permisos necesarios:

## Casos de prueba
<Los define quien ejecuta la validación. Formato sugerido por caso:>

### CP-NN — <nombre>
- Precondición:
- Pasos:
  1. ...
- Resultado esperado:
- Resultado obtenido: Pendiente / Aprobado / Fallido
- Evidencia:

## Regresión
- Áreas relacionadas verificadas:
- Resultado:

## Conclusión
- [ ] Aprobado para continuar.
- [ ] Bloqueado: describir defecto, evidencia y issue vinculado.
```
