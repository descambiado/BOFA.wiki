# Estado actual de BOFA

Autor: descambiado. Esta página deja claro qué parte del proyecto es hoy operativa, qué parte es educativa, y dónde está la apuesta flagship. Condensado desde [docs/STATUS.md](https://github.com/descambiado/BOFA/blob/main/docs/STATUS.md) del repositorio — esa es la fuente autoritativa si hay alguna diferencia.

---

## Resumen ejecutivo

BOFA ya no es una colección de scripts. Tiene cuatro capas distintas:

| Área | Estado | Lo importante |
|------|--------|----------------|
| **Core / Runtime / Evidence** | Operativo | Runs unificados, timeline, artifacts, export firmado, verificación offline y smoke suites. |
| **Execution Fabric v3** | Alpha ejecutable | Grants, scope, policy, JobSpecs firmados y primer worker OCI reproducible. |
| **Labs y UI educativa** | Útil / educativa | Sirven para aprender y practicar, pero no son el argumento principal del proyecto. |
| **Duplicate-aware bounty** | Flagship activo | Workspaces, imports, snapshots, deltas, novelty findings, review queue y skills para reducir duplicados. |

Propuesta de valor actual:

> BOFA hace que la autorización, los límites y la evidencia viajen con cada run, sin dar autoridad operativa a la IA.

---

## Lo que NO se vende como cerrado

- **Browser automation autenticada**: no está en el núcleo actual del sistema de bounty.
- **Integración autenticada con HackerOne**: todavía no se usa su API autenticada; el modelo es `public + import first`.
- **Auto-reporting**: BOFA no envía reportes automáticamente. Es copilot: sugiere, prioriza, y el juicio final es del hunter.
- **Provisionador cloud**: el primer contenedor OCI ejecuta un fixture offline, pero esta alpha no crea infraestructura en una cuenta cloud. Los perfiles remotos siguen desactivados hasta publicar el digest y configurar un dispatcher con teardown real.

---

## Números actuales

Ver los badges del [README](https://github.com/descambiado/BOFA/blob/main/README.md) para el conteo vivo de scripts y flujos — no se repiten aquí para evitar que esta página vuelva a quedar desactualizada.

---

[← Home](Home) · [Roadmap →](Roadmap)
