# ⚡ Panel Inspector — ROXEL Servicios Eléctricos

Inspección de tableros eléctricos con IA (Claude Vision) · Norma SEC Chile

---

## Estructura del proyecto

```
panel-inspector/
├── public/
│   ├── index.html        ← App principal (PWA)
│   └── manifest.json     ← Config PWA
├── netlify/
│   └── functions/
│       └── analyze.js    ← Proxy seguro → API Anthropic
├── netlify.toml          ← Config Netlify
└── README.md
```

---

## Deploy en Netlify (paso a paso)

### 1. Subir a GitHub

```bash
git init
git add .
git commit -m "Panel Inspector v1.0"
git remote add origin https://github.com/TU_USUARIO/panel-inspector.git
git push -u origin main
```

### 2. Crear sitio en Netlify

1. Ir a https://app.netlify.com
2. "Add new site" → "Import an existing project"
3. Conectar tu repositorio GitHub
4. Build settings:
   - **Build command:** (dejar vacío)
   - **Publish directory:** `public`
5. Click "Deploy site"

### 3. Configurar la API Key (CRÍTICO)

1. En Netlify → Site → **Site configuration** → **Environment variables**
2. Click "Add a variable"
3. Key: `ANTHROPIC_API_KEY`
4. Value: tu API key de Anthropic (empieza con `sk-ant-...`)
5. Guardar → **Trigger deploy** para que tome efecto

### 4. Listo ✓

Tu app estará disponible en: `https://nombre-random.netlify.app`

Puedes configurar un dominio personalizado (ej: `inspector.roxel.cl`)

---

## Uso desde el teléfono

1. Abrir la URL en Chrome/Safari mobile
2. "Agregar a pantalla de inicio" → funciona como app nativa
3. Toca la zona de captura → cámara trasera
4. Completa los campos (ubicación, tipo, inspector)
5. "ANALIZAR TABLERO" → espera ~10-15 segundos
6. Revisa resultados y exporta el informe

---

## Notas técnicas

- El proxy (`netlify/functions/analyze.js`) recibe la imagen y metadata,
  y llama a la API de Anthropic con la key almacenada como variable de entorno.
  **La API key nunca queda expuesta en el frontend.**
- Modelo: claude-sonnet-4-6 (vision habilitada)
- Norma de referencia: RIC Chile / SEC

---

ROXEL Servicios Eléctricos · Valparaíso · Chile
