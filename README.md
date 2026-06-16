# INAE · Plataforma de Bienestar Estudiantil INACAP

Plataforma que combina monitoreo emocional, organización académica y acompañamiento entre pares para detectar tempranamente factores de riesgo y disminuir la deserción estudiantil.

## Stack

- **Backend:** FastAPI (Python) + SQLite + JWT Auth
- **Frontend:** React + Vite + TypeScript + TailwindCSS

## Cuentas demo

| Rol | Email | Contraseña |
|-----|-------|------------|
| Admin DAE | admin@inacap.cl | admin123 |
| Mentor | mentor1@inacap.cl | mentor123 |
| Estudiante | estudiante1@inacap.cl | est123 |

## Levantar en local

### Backend

```bash
cd backend
python -m venv venv
# Windows:
venv\Scripts\activate
# Mac/Linux:
source venv/bin/activate

pip install -r requirements.txt
uvicorn app.main:app --reload
```

API disponible en `http://localhost:8000`  
Docs en `http://localhost:8000/docs`

### Frontend

```bash
cd frontend
npm install
npm run dev
```

App disponible en `http://localhost:5173`

## Equipo

- Walther Mora
- Julio Opazo
- Martín Riveros
- Maximiliano Soto

INACAP · Junio 2026
