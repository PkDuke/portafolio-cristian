# Portafolio Personal — Cristian Villota Vega

Portafolio web minimalista y de alto rendimiento de **Cristian Villota Vega**, Lead 3D Web & Interactive Systems Engineer. Especializado en arquitectura de software 3D para el navegador, WebGPU, Three.js, React 19 y motores CAD de ultra alto rendimiento.

---

## 🚀 Proyectos Destacados Incluidos

1. **AFORO — Motor CAD 3D de Planificación Espacial (En Construcción / Alpha Activa)**
   - Software CAD 2D/3D especializado en diseño técnico de recintos de eventos.
   - Renderizado condicional bajo demanda (0W / 0 FPS en reposo).
   - GPU Instancing masivo con soporte de más de 1.000 elementos simultáneos a **145.5 FPS**.
   - Catálogo de 228 objetos (299 tamaños, 410 variantes) sobre 983 artículos de origen y 276 modelos GLB; 68 pruebas automatizadas (2.944 aserciones).
   - Propuesta lista para vender: PDF de 6 páginas, ficha técnica, cotización con precios del proveedor y Excel. Evoluciona hacia un agente que arma la propuesta desde un cuestionario.
   - Demo en vivo: [https://aforo-web-azure.vercel.app/](https://aforo-web-azure.vercel.app/)
   - Repositorio: [https://github.com/PkDuke/aforo](https://github.com/PkDuke/aforo)

2. **Juego de Lanchas — carreras arcade en el agua para Android (prototipo jugable)**
   - Unity 6.3 LTS URP + C#, agua con olas de Gerstner en HLSL escrito a mano, IA de rivales, turbo, saltos y acrobacias.
   - 60 FPS medidos en Samsung S23 Ultra y Moto G84; 63 pruebas EditMode.

3. **Knowledge Universe — Grafo Mental & Espacio de Trabajo Cósmico Multi-IA**
   - Canvas 3D a **132 FPS** para orquestación interactiva con ChatGPT, Claude y Gemini.
   - Ingesta semántica profunda de documentos PDF y Word.
   - Demo en vivo: [https://knowledge-universe-mvp.vercel.app/](https://knowledge-universe-mvp.vercel.app/)
   - Repositorio: [https://github.com/PkDuke/Knowledge-Universe-MVP](https://github.com/PkDuke/Knowledge-Universe-MVP)

4. **Pipeline WebGPU & Rendimiento Gráfico Extremo**
   - Renderizado por lotes con apenas **2 draw calls** para escenas complejas.
   - Shaders personalizados en GLSL y WGSL.
   - Bucle de renderizado sin recolección de basura (Zero-GC loop).

5. **Apps educativas para niños y jóvenes** (web, Android y Windows)
   - **Future Seed Kids** (antes Mundo Pequeño) — más de 25 juegos para 2 a 4 años con rediseño visual completo: marca bilingüe, 7 personajes, 35 escenarios y 168 ilustraciones nuevas; GSAP, PWA offline + Capacitor, QA visual con Playwright.
   - **Lumbrera** — historias bíblicas interactivas para 8 a 12 años, **publicada en Google Play**; 12 historias en español e inglés, TypeScript, Phaser, ElevenLabs.
   - **El Gran Reto Bíblico** — concurso de 15 preguntas; React + Capacitor + Electron.
     Demo web jugable en [`demos/gran-reto/`](demos/gran-reto/) (build de Vite).
   - **Cíclope · Los Visionautas** — laboratorios de ciencias con IA para grados 6 a 8; React 19 + Capacitor + Supabase (MVP).

6. **Datos & Territorio**
   - **ATLAS Arauca** — observatorio agrícola territorial sobre DANE MGN 2025 (en construcción).
   - **Análisis y Gestión de Datos** — KoBo Toolbox, PRIMES, Power BI y automatización de reportes.

---

## 🎨 Diseño y estructura (rediseño 2026)

- **Bilingüe ES / EN**: el español vive en `index.html`; el inglés en `i18n.js` (cada clave coincide con un atributo `data-i18n`). El idioma se detecta por navegador, se puede forzar con `?lang=en` o `?lang=es` y se recuerda.
- **Tema claro y oscuro**: sigue al sistema y se puede cambiar con el botón del encabezado. Todos los colores son tokens en `style.css`.
- **Sin dependencias ni build**: `index.html`, `style.css`, `main.js`, `i18n.js`.
- **Rendimiento**: fuentes variables autoalojadas en `assets/fonts/` e imágenes WebP en `assets/img/` (los originales siguen en `assets/`).
- **Boceto de la portada**: planta de salón en Canvas 2D que solo dibuja cuando algo cambia (0 FPS en reposo).

---

## 🛠️ Cómo Probar Localmente

Puedes abrir directamente `index.html` en cualquier navegador moderno, o servirlo con cualquier servidor local:

```bash
# Con Bun
bunx serve .

# O con npx
npx serve .

# O con Python
python -m http.server 8080
```

---

## 🌐 Despliegue en GitHub Pages

1. Sube este repositorio a tu cuenta de GitHub (por ejemplo, con el nombre `portfolio` o `pkduke.github.io`).
2. En GitHub, ve a **Settings** > **Pages**.
3. En **Branch**, selecciona `main` y la carpeta `/ (root)`.
4. Haz clic en **Save**. En 1 o 2 minutos estará disponible en:
   - `https://pkduke.github.io/portfolio/` (si el repo se llama `portfolio`)
   - O `https://pkduke.github.io/` (si el repo se llama `pkduke.github.io`).
