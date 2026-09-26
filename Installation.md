# Instalación

Cómo instalar y ejecutar BOFA. Condensado desde [docs/INSTALLATION.md](https://github.com/descambiado/BOFA/blob/main/docs/INSTALLATION.md) del repositorio — esa es la fuente autoritativa si hay alguna diferencia.

Hay dos caminos prácticos:

1. Probar la demo offline de bounty en minutos.
2. Levantar el stack local completo (API + UI) para desarrollo.

---

## Camino más rápido: sentir BOFA primero

La mejor primera ejecución para entender el producto antes de conectar targets o servicios reales:

```bash
git clone https://github.com/descambiado/BOFA
cd BOFA
pip install -r requirements.txt
python tools/demo_bounty_workspace.py --fresh
```

Esto genera un workspace de demo real: imports, snapshots, deltas, findings y review queue, con artefactos Markdown/JSON bajo `data/demo_bounty_workspace/`.

---

## Stack local completo

### Requisitos

- Python 3.8+
- Node.js 18+
- Git

Docker es útil para algunos labs y escenarios de despliegue, pero no hace falta para sentir el flujo flagship.

### Instalar dependencias

```bash
git clone https://github.com/descambiado/BOFA
cd BOFA
pip install -r requirements.txt
npm install
```

### Levantar el frontend

```bash
npm run dev
```

### Verificación

```bash
python tools/verify_runtime_hardening.py
python tools/verify_runtime_catalog.py
python tools/verify_control_plane.py
python tools/verify_bounty_system.py
python tools/verify_auth_security.py
python tools/demo_bounty_workspace.py --fresh
npm run lint
npx tsc --noEmit -p tsconfig.app.json
npm run build
```

## Notas

- El frontend usa Vite; el backend es FastAPI.
- BOFA persiste runtime y datos de workspace en local.
- Los labs existen, pero hoy no son la razón principal para probar BOFA.

---

[← Home](Home)
