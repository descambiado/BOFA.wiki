# BOFA Wiki

Bienvenido a la Wiki de [BOFA](https://github.com/descambiado/BOFA): un **execution fabric local-first para operaciones de seguridad autorizadas**, con foco en workspaces de bug bounty conscientes de duplicados, evidencia versionada y copilotos de IA controlados por política.

> Esta página estaba desactualizada (describía una v2.7.0 "Best Of All Cybersecurity Suite" de pentesting/forense/malware). Reescrita el 2026-09-26 para reflejar la v3.0.0-alpha.1 real del repositorio.

---

## ¿Qué es BOFA hoy?

- **Duplicate-aware bounty** (flagship activo): workspaces por programa, imports de scope/disclosed reports/URLs/Burp sitemaps/JS endpoints, target graph local-first, novelty y duplicate-risk scoring, review queue y skills tácticas.
- **Runtime y evidencia** (operativo): runs, steps, labs, events y artifacts persistidos con trazabilidad por `run_id`, exports de evidencia firmados y verificables offline.
- **Execution Fabric v3** (alpha ejecutable): grants persistidos con scope/capacidades/TTL, JobSpecs firmados con Ed25519, primer worker OCI reproducible.
- **Labs y UI educativa**: útiles para aprender y practicar, pero ya no son el argumento principal del proyecto.

## Lo que BOFA NO es (todavía)

- No auto-reporta a HackerOne ni usa su API autenticada.
- No incluye un provisionador cloud gestionado en esta alpha.
- Los perfiles de ejecución remota siguen desactivados hasta que exista una imagen fijada por digest y un dispatcher con teardown demostrado.

Ver el detalle honesto en [Status](Status).

---

## Quick Start

Sentir el producto en 2 minutos (sin conectar targets reales):

```bash
git clone https://github.com/descambiado/BOFA
cd BOFA
pip install -r requirements.txt
python tools/demo_bounty_workspace.py --fresh
```

Ver [Installation](Installation) para el stack local completo (frontend + API).

---

## Enlaces útiles

| Página | Descripción |
|--------|-------------|
| [Status](Status) | Qué está operativo, qué es alpha, qué no se vende como cerrado |
| [Roadmap](Roadmap) | Dirección actual del proyecto (deliberadamente estrecha) |
| [Installation](Installation) | Instalación local, verificación, stack completo |

En el repositorio:

- [README](https://github.com/descambiado/BOFA/blob/main/README.md) · [docs/](https://github.com/descambiado/BOFA/tree/main/docs) · [CHANGELOG](https://github.com/descambiado/BOFA/blob/main/CHANGELOG.md)

---

*Por [@descambiado](https://github.com/descambiado). Versión: **v3.0.0-alpha.1**.*
