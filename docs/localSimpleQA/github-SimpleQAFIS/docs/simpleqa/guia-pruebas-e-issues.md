# Guía: hacer pruebas y reportar issues con SimpleQA

**App:** https://simple-qa-filey.web.app
**Repositorio:** este repositorio (`AugustoEmilioGilTorres/SimpleQAFIS`)

Las pruebas de SimpleQA **salen de los requisitos funcionales de este repositorio**
(`docs/requisitos/req-funcionales/RF-xxx.md`). Cada flujo de cada RF se vuelve una prueba:

| Flujo del RF | Prueba que se crea | Ejemplo |
|---|---|---|
| Flujo principal | `RF-006 · Completar un paso` | Pasos del flujo principal y, al final, el resultado «En éxito» |
| Cada flujo alterno | `RF-006b · Completar el último paso` | Los pasos de ese flujo alterno |
| Cada flujo de excepción | `RF-006 · Excepción: Falla el guardado del avance` | Provocar la situación y verificar la respuesta |

Las precondiciones del RF aparecen como primer paso («Preparación»). Los pasos que empiezan con «El sistema…» se muestran como «Verifica que el sistema…».

Hoy son **18 requisitos → 46 pruebas**, en 4 sectores:

| Sector | Tag | Requisitos |
|---|---|---|
| Acceso y cuentas | Acceso | RF-000, RF-001, RF-002, RF-011 |
| Ejecución de pruebas | Ejecución | RF-003 a RF-007, RF-017 |
| Reporte de issues | Issues | RF-008, RF-009 |
| Herramientas DEV | DEV | RF-010, RF-012 a RF-016 (solo cuentas DEV) |

---

## Para TESTER

1. **Entra a SimpleQA** con el usuario y la contraseña que te dio el equipo DEV.
   Verás los sectores de tus tags y, arriba, tu porcentaje de avance.
2. **Elige un sector y una prueba.** Las pruebas ya realizadas se pintan de color:
   verde = Completada, ámbar = Completada con issue, rojo = No completada.
3. **Sigue los pasos en orden.** Cada paso describe lo que debes hacer o verificar **en SimpleQA**.
   - Si dice «Preparación», deja la app en ese estado antes de empezar.
   - Si dice «Provoca esta situación», genera el caso (por ejemplo, desconectar el internet).
   - Pulsa **Completar** cuando el paso se cumpla.
4. **Si un paso no se cumple, pulsa «Reportar issue»** en ese paso y llena:
   - **Título:** qué falló, en una frase.
   - **Importancia:** consulta la tabla de abajo.
   - **Qué pasó** y, si puedes, **qué esperabas** (normalmente, lo que dice el RF).
   - **Foto:** una captura de pantalla (opcional, pero ayuda mucho).

   SimpleQA agrega tu nombre, la hora y tu navegador, y crea la issue en este repositorio.
5. **Decide si terminas la prueba.** Después de reportar, SimpleQA pregunta si quieres terminarla:
   - **Sí:** queda como «No completada».
   - **No:** sigues con los pasos y al final queda como «Completada con issue».
6. **Tu historial** está en «Realizadas».

### Importancia

| Importancia | Cuándo usarla |
|---|---|
| Crítica | La app se cae, bloquea el uso o se pierden datos. |
| Alta | No se cumple el flujo principal de un RF. |
| Media | Falla un flujo alterno o de excepción, pero hay una forma de seguir. |
| Baja | Detalle visual, de texto o de diseño. |

Si SimpleQA no está disponible, reporta desde **Issues › New issue › Reporte de QA (manual)**.

---

## Para DEV: preparación (una sola vez)

### 1. Token para crear issues

Hasta que exista el token, las issues se guardan solo en SimpleQA y **no** llegan a este repositorio.
Lo crea alguien con permiso de escritura en este repositorio:

1. En GitHub ve a **Settings › Developer settings › Personal access tokens › Fine-grained tokens › Generate new token**.
2. En **Repository access** elige **Only select repositories** › `SimpleQAFIS`.
3. En **Permissions › Repository permissions › Issues** elige **Read and write**. No agregues más permisos.
4. Genera el token, cópialo y pégalo en SimpleQA › **Administración › Integración GitHub** › **Personal Access Token**.
5. Pulsa **Guardar** y luego **Probar conexión**.

> Cualquier usuario de SimpleQA puede leer el token. Por eso debe tener solo el permiso de Issues y solo este repositorio. Ponle fecha de expiración y revócalo al terminar el periodo de pruebas.

### 2. Etiquetas

Al subir `.github/workflows/etiquetas-simpleqa.yml`, GitHub Actions crea las etiquetas que usa SimpleQA:
`SimpleQA`, `importancia: Crítica | Alta | Media | Baja` y `reporte manual`.
Si no se crearon, entra a **Actions › Etiquetas de SimpleQA › Run workflow**.

### 3. Sincronizar las pruebas con los requisitos

En SimpleQA › **Administración › Pruebas desde GitHub**:

1. Comprueba el repositorio y la carpeta `docs/requisitos/req-funcionales`.
2. Pulsa **Leer requisitos** y revisa la vista previa por sector.
3. Pulsa **Sincronizar**.

**Cuando cambie un RF en el repositorio, vuelve a sincronizar.** Las pruebas se actualizan sin duplicarse y su historial se conserva. Si un flujo desaparece del RF, su prueba se borra.

### 4. Asignar tags a los TESTER

En **Administración › Tags**, cada TESTER debe tener `Acceso`, `Ejecución` e `Issues`. No asignes `DEV` a un TESTER.
Sin tags, el TESTER no ve sectores ni porcentajes.

### 5. Cuentas

Crea una cuenta por persona y cambia las contraseñas de las cuentas de demostración antes de compartir la app.
No publiques contraseñas en este repositorio: es público.

---

## Cómo escribir un RF para que se convierta en pruebas

Mantén el formato actual de los archivos `RF-xxx`:

```
# RF-006 Completar un paso
## Precondiciones
•	RF-005: los pasos se muestran en orden...
## En éxito
El paso queda completado...
## Flujo principal
1.	El usuario presiona el botón de completar en el paso actual.
2.	El sistema marca el paso como completado.
## Flujos alternos
## RF-006b Completar el último paso
1.	El usuario presiona el botón de completar en el último paso.
## Flujos de excepción
•	Falla el guardado del avance: el sistema muestra un mensaje de error...
```

Reglas:

- El título debe empezar con `# RF-xxx`.
- Cada flujo alterno lleva su propio encabezado `## RF-xxxb Nombre`.
- En las excepciones, escribe `situación: respuesta del sistema`, separadas por dos puntos.
- «Ninguno.» se ignora.
- Un RF nuevo (por ejemplo, RF-018) se agrega solo: va a «Herramientas DEV» si su actor es solo DEV, o a «Otros requisitos» si no.

---

## Seguimiento (DEV)

- **Seguimiento:** avance general del proyecto, avance por sector y quién hizo o tiene pendiente cada prueba.
- **Issues:** lista ordenada de Crítica a Baja, con foto, enlace a GitHub, usuario, hora y navegador.
