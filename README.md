# RINCONCD67 Consulting & Supply LLC — Sitio Web Corporativo (`2026-v2`)

Sitio institucional bilingüe (**ESPAÑOL / ENGLISH** con persistencia en `localStorage`) de **RINCONCD67 Consulting & Supply LLC** (`https://www.rinconcd67-consulting-supply-llc.com/`), publicado sobre GitHub Pages (`rinconcd67/rinconcd67-website`, rama `main`). Sin dependencias externas de compilación ni CDNs propietarios de estilo.

---

## 1. Arquitectura de Archivos (`data-site-version="2026-v2"`)

### Páginas principales (SPA + entradas SEO dedicadas por ruta)
- `index.html` — Portada ejecutiva, emblema oficial `SINCE 2021`, Globo 3D interactivo de red comercial en 14 países (17 nodos rotulados) y resumen de las 4 áreas de práctica (`data-initial-view="home"`).
- `ai-consulting.html` — Práctica 01: **Consultoría Estratégica e Investigación y Desarrollo** (`data-initial-view="consulting"`).
- `supply-chain.html` — Práctica 02: **Procurement & Supply Chain Strategic Management**, modelo de agencia/outsourcing/llave en mano, amplio catálogo internacional y muestra interactiva de familias de equipos (`data-initial-view="procurement"`).
- `trading.html` — Práctica 03: **Energy Markets**, cintillo bursátil animado en vivo, arbitraje/brokerage/trading FOB-CIF, 11 fichas técnicas interactivas de derivados comercializados y panel analítico EMII (`data-initial-view="energy"`).
- `academy.html` — Práctica 04: **Academia Virtual — VENUSA Energy Technical Institute** (*En Desarrollo — Lanzamiento Oficial 2027*), hoja de ruta y catálogo bilingüe ilustrado de 17 programas técnicos en Google Classroom (`data-initial-view="academy"`).
- `about.html` — **Quiénes Somos**, Filosofía Organizativa (Misión, Visión, Cómo Conducimos los Negocios), Cómo Trabajamos (`BRAINOS©` como caso aplicado de IA agéntica supervisada por humanos) y Dirección Ejecutiva (`César D. Rincón Godoy`) (`data-initial-view="about"`).
- `contact.html` — **Contacto Directo** conectado a `info@rinconcd67sa-supply-llc.com` (`data-initial-view="contact"`).

### Subpáginas analíticas EMII (integradas con `scripts/emii_ventana_web.py` y `scripts/emii_web_site.py`)
- `markets.html`, `markets-analysis.html`, `diesel-en590.html`, `merey-16.html`, `emii-brief.html` (+ histórico `emii-brief-AAAA-MM-DD.html`).
- `assets/data/emii-live.json` — Alimentación automática generada por `emii_web_site.py` cuando detecta `data-site-version="2026-v2"`, actualizando precios spot y cintillo sin inyectar bloques legacy en la portada.

### Hojas de estilo, scripts y activos gráficos
- `assets/css/site-2026.css` — Hoja de estilos estática autoalojada (paleta institucional `#0A3161` U.S. Flag Blue, `#E5A91A` Amber Gold, `#B31942` Crimson, `#F8F6F1` Ivory).
- `assets/js/app-2026.js` — Motor bilingüe ES/EN, navegación instantánea por pestañas, Globo 3D HTML5 Canvas con recorte hemisférico 3D + resolución Retina (`devicePixelRatio`) + arrastre por ratón/táctil, y modales técnicos de equipos, productos refinados y cursos VENUSA.
- `assets/img/logo-oficial-2026.png` y `assets/img/favicon.png` — Único emblema público autorizado (`SINCE 2021` a color).
- `assets/img/venusa/logo-venusa.png` y `assets/img/venusa/VETI-*.jpg` — 17 banners panorámicos normalizados (`960x228`) de VENUSA Energy Technical Institute.
- `assets/img/equipment/*.jpg` — Fotografías representativas de equipos industriales y suministros.

---

## 2. Reglas Editoriales, Comerciales y de Seguridad Aprobadas por el Board (`2026-11-29`)

1. **Identidad visual y resguardo antifraude:** Publicar **únicamente** el logo oficial a color (`SINCE 2021`). **Prohibido** subir a la web pública los sellos monocromáticos (dorado o tinta húmeda azul), reservados exclusivamente para documentos internos/oficiales.
2. **Posicionamiento multilateral:** Referirse siempre en términos institucionales generales a **organismos multilaterales / multilateral organizations**, entidades públicas y empresas privadas, sin atribuirse nombres ni siglas específicas de organismos multilaterales.
3. **Globo 3D en Portada (`#globe3d`):** Representa exclusivamente nuestra **Global Commercial & Operating Network** desde **Miami HQ** con continentes reconocibles y **los 17 puntos rotulados en ES/EN** (`MIAMI HQ`, `Venezuela`, `Brasil / Brazil`, `São Paulo`, `Houston`, `New York`, `Los Ángeles`, `México`, `Panamá`, `Colombia`, `Caribe`, `España`, `Rotterdam`, `Reino Unido`, `EAU`, `Singapur`, `Asia Oriental`). Sin pestañas de filtro ni widgets/cintillos petroleros en `Home`.
4. **Regla `BRAINOS©`:** Llevar siempre el símbolo **`BRAINOS©`** y mencionarlo **únicamente** dentro de `Quiénes Somos -> Cómo Trabajamos`, explicado como aplicación real de IA agéntica en la gestión empresarial bajo supervisión humana directa (*«la IA propone, los profesionales deciden»*).
5. **Procurement & Supply Chain:** Presentar un **amplio catálogo internacional de productos, equipos, maquinaria, materias primas e insumos farmacéuticos/institucionales** (sin limitar el alcance a «11 líneas»). Las 11 tarjetas fotográficas operan como muestra representativa.
6. **Energy Markets y separación estricta de crudos:** Mantener el cintillo bursátil animado únicamente en `Energy Markets` y subpáginas EMII. **RINCONCD67 no comercializa petróleo crudo:** el portafolio comercializable (11 fichas técnicas) cubre solo refinados, combustibles marinos, GLP/GNL, petroquímicos y tubulares API; `Brent`, `WTI`, `Merey 16` y `Cesta OPEP` figuran estrictamente como marcadores de referencia para **Market Intelligence (EMII)**.
7. **Academia Virtual VENUSA (2027):** Presentada como **En Desarrollo — Lanzamiento Oficial 2027**, exhibiendo sus 17 programas bilingües sobre Google Classroom con banners alineados en cuadrícula uniforme `960x228` y pre-registro prioritario / convenios corporativos.
8. **Perfil Directivo (`Quiénes Somos`):** Integra la reseña ejecutiva y académica de **César D. Rincón Godoy**, referenciando su trayectoria en **PDVSA, en la industria petrolera venezolana e internacional**, sin citar nombres de filiales ni empresas mixtas.
9. **Contacto Directo:** Conectado directamente al buzón oficial `info@rinconcd67sa-supply-llc.com` (sin exponer otros correos internos).

---

## 3. Operación y Despliegue

- **Actualización diaria EMII compatible con `2026-v2`:**
  ```bash
  /Volumes/BRAINOS_BUSINESS/rinconcd67-multiagent/.venv/bin/python3 \
    /Volumes/BRAINOS_BUSINESS/rinconcd67-multiagent/scripts/emii_ventana_web.py \
    --site /Volumes/BRAINOS_BUSINESS/rinconcd67-multiagent/data/web/rinconcd67-website
  ```
- **Dominio y DNS (preservar registros Google Workspace MX/SPF):**
  - Archivo `CNAME`: `www.rinconcd67-consulting-supply-llc.com`
  - Registros `A` (`@`): `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
  - `CNAME` (`www`): `rinconcd67.github.io`
