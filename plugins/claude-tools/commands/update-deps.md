---
description: Actualiza dependencias y mitiga vulnerabilidades reportadas por npm audit
---

Tu tarea es actualizar dependencias del proyecto y mitigar vulnerabilidades de seguridad de forma segura.

## Pasos

1. **Diagnóstico inicial** (ejecuta en paralelo):
   - `npm outdated` para ver qué paquetes están desactualizados
   - `npm audit --json` para listar vulnerabilidades con severidad
   - Lee `package.json` para entender qué es dependencia directa vs transitiva

2. **Análisis**: clasifica los hallazgos en:
   - Vulnerabilidades **críticas/altas** → prioridad máxima
   - Updates **patch/minor** seguros (semver compatible)
   - Updates **major** → requieren revisión manual de breaking changes

3. **Filtro de estabilidad** (antes de aplicar updates):
   - Para cada paquete candidato, ejecuta `npm view <paquete> time --json` y revisa cuándo se publicó la versión "latest" / "wanted".
   - **Regla**: si la versión fue publicada hace **menos de 14 días**, NO la apliques — usa la versión inmediatamente anterior que sí cumpla los 14 días.
   - Excepción: si la versión reciente corrige una vulnerabilidad **crítica/alta** sin parche en versiones anteriores, sí aplícala (priorizar seguridad sobre madurez).
   - Documenta en el reporte qué paquetes se quedaron una versión atrás por este filtro.

4. **Aplicar fixes** en este orden:
   - `npm audit fix` para arreglos automáticos no-breaking
   - Updates patch/minor uno por uno o agrupados por área (respetando el filtro de estabilidad del paso 3)
   - Para majors: NO los apliques sin confirmar con el usuario. Lista los breaking changes relevantes del CHANGELOG.

5. **Librería privada `elementals`**:
   - Verifica la versión actual instalada vs la última disponible (`npm view elementals version`).
   - Si el registry privado no responde o falta autenticación, detente y avisa al usuario.
   - Actualiza **siempre** a la última versión disponible, incluso si es un major.
   - Si rompe algo, reporta el error y los puntos de fricción — no hagas rollback automático.

6. **Validación**: después de cada bloque de cambios:
   - Corre `npm install` y verifica que no haya errores
   - Corre el build del proyecto (`npm run build`)
   - Corre los tests vía docker (este proyecto NO usa `npm test` directo, requiere el compose de test):
     ```bash
     docker-compose -f test/docker-compose-test.yml down --volumes --remove-orphans
     docker-compose -f test/docker-compose-test.yml build --no-cache
     docker-compose -f test/docker-compose-test.yml run comlink
     ```
   - Vuelve a correr `npm audit` para confirmar mitigación

7. **Reporte final**: resume
   - Paquetes actualizados (de versión X a Y)
   - Vulnerabilidades mitigadas vs pendientes
   - Cualquier breaking change que requiera atención manual
   - Próximos pasos sugeridos

## Reglas

- **NO** uses `npm audit fix --force` sin confirmación explícita: rompe APIs.
- **NO** hagas commit automáticamente: deja los cambios staged para que el usuario revise.
- Si un fix requiere cambios de código (por API breaking), explícalo antes de aplicar.
- Si hay vulnerabilidades sin parche disponible, documéntalas en el reporte.

Argumentos opcionales del usuario: $ARGUMENTS
(ej: "solo críticas", "incluye majors", "solo dev dependencies")
