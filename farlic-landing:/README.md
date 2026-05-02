# FARLIC — Landing Preview

Carpeta autocontenida: HTML + assets reales (video MP4 + 2 PNGs).

## Estructura

```
farlic-landing/
├── farlic-preview.html      ← abrir esto
├── README.md
└── assets/
    ├── hero-loop.mp4         (14 MB — video transición Higgsfield/Seedance)
    ├── farlic-frame-1.png    (poster del hero, también og:image)
    └── farlic-frame-2.png    (background de la sección Ingeniería)
```

---

## Cómo ver el preview

> ⚠️ Abrir `farlic-preview.html` con doble-click **NO funciona** para el video. Los navegadores bloquean autoplay con protocolo `file://` por seguridad. Necesitas servirlo por HTTP local.

### Opción 1 — Python (la más rápida, sin instalar nada)

Si tienes Python instalado (la mayoría de Macs y Linux ya lo tienen):

```bash
cd ruta/a/farlic-landing
python3 -m http.server 8080
```

Luego abre: **http://localhost:8080/farlic-preview.html**

### Opción 2 — Node.js (si prefieres npm)

Una sola línea, sin install global:

```bash
cd ruta/a/farlic-landing
npx serve
```

Te muestra la URL (típicamente `http://localhost:3000`).

### Opción 3 — VSCode

Instala la extensión **Live Server** y haz click derecho sobre `farlic-preview.html` → *Open with Live Server*.

---

## ¿Necesito Vite?

**No para este preview.** El HTML actual usa CDNs (React, Tailwind, Babel, Framer Motion) — funciona en un solo archivo, sin build step, sin `node_modules`.

Vite tiene sentido **solo cuando** quieras:
- Quitar Babel standalone (más rápido en dev)
- Dividir en componentes en archivos separados (`Hero.jsx`, `Footer.jsx`, etc.)
- Hacer build optimizado para producción
- Usar TypeScript

Si llegas a ese punto, el path es:

```bash
npm create vite@latest farlic-landing -- --template react
cd farlic-landing
npm install framer-motion lucide-react
npm install -D tailwindcss @tailwindcss/vite
npm run dev
```

Y migras los componentes del HTML a archivos `.jsx` separados en `src/components/`. Pero te recomiendo no hacerlo todavía — primero valida diseño y copy con el preview actual.

---

## Notas técnicas

- **Ping-pong loop del hero:** el MP4 se reproduce forward (cascada cae) → reverse simulado por rAF (cascada se construye) → loop infinito. La reverse no es nativa de `<video>` en HTML5, así que se simula moviendo `currentTime` con requestAnimationFrame. Funciona perfecto en Chrome/Edge; en Safari y Firefox puede haber leve stutter — para producción seria considerar pre-renderizar un MP4 que ya tenga el ping-pong adentro.
- **Accesibilidad:** se respeta `prefers-reduced-motion` (oculta el video y muestra el frame 1 estático), todos los CTAs son botones semánticos, y el video tiene aria-label descriptivo.
- **Performance:** el MP4 son 14 MB. Para producción, comprimir a ~4-6 MB con HandBrake (H.264, CRF 23, bitrate target 2 Mbps) sin pérdida visual perceptible.
- **Responsive:** todo es mobile-first. Probado en breakpoints de 375px, 768px, 1024px, 1440px.

---

## Próximos pasos sugeridos

1. **Validar copy con cliente FARLIC.** Especialmente los testimoniales (placeholders) y los datos técnicos (verificar que los λ, M1, etc. son los reales del producto).
2. **Comprimir el MP4** antes de cualquier deploy — 14 MB es demasiado peso para un hero.
3. **Reemplazar placeholders de partners** (Vértice, Norte, T+M, Habitar, Solera) con los nombres reales de constructoras que han especificado FARLIC.
4. **Si el cliente aprueba**, migrar a Vite + componentes separados para producción y agregar:
   - Form real de cotización (Formspree o backend propio)
   - Analytics (Plausible / GA4)
   - Sitemap y robots.txt
   - Optimizar imágenes a WebP/AVIF

---

*FARLIC Landing · Framework F.R.A.M.E. · Abril 2026*
