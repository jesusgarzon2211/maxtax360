# CLAUDE.md — MAXTAX360°
## Especificaciones Técnicas · Para Claude Code
*Leer siempre antes de hacer cualquier cambio al proyecto*

---

## 01 · PROYECTO

**Empresa:** MaxTax360° (Max Tax 360 LLC)
**Tipo:** Landing page estática — HTML + CSS + JS vanilla (sin frameworks)
**URL producción:** https://polite-genie-d61f17.netlify.app/
**Repositorio:** https://github.com/jesusgarzon2211/maxtax360
**Deploy:** GitHub → Netlify auto-deploy (git push = deploy automático)
**WhatsApp:** +14707200373

---

## 02 · STACK TÉCNICO

```
HTML5           Semántico, accesible, SEO-friendly
CSS3            Variables CSS, Grid, Flexbox, animaciones nativas
JavaScript      Vanilla ES6+ — SIN jQuery, SIN frameworks
Fuentes         Google Fonts (Bebas Neue, DM Serif Display, Manrope, JetBrains Mono)
Hosting         Netlify (CDN global, HTTPS automático)
```

**PROHIBIDO agregar:**
- React, Vue, Angular o cualquier framework JS
- Bootstrap, Tailwind u otros CSS frameworks
- jQuery u otras librerías JS innecesarias
- Dependencias npm para la landing (solo el proyecto raíz usa node para skills)

---

## 03 · ESTRUCTURA DE ARCHIVOS

```
C:\maxtax360\
├── index.html              ← Landing page completa (HTML + CSS + JS en un archivo)
├── CLAUDE.md               ← Este archivo (specs técnicas)
├── BRAND.md                ← Sistema visual y marca (para Claude Design)
├── COPY.md                 ← Todos los textos aprobados (para Design y Code)
├── .gitignore
├── .env.example
├── README.md
├── assets/
│   └── images/
│       └── max.png         ← Mascota MAX el zorro (PNG con transparencia)
├── .claude/
│   └── skills/
│       └── frontend-design/  ← Skill oficial Anthropic
└── .agents/
    └── skills/
        ├── impeccable/       ← 23 comandos de diseño avanzado
        ├── copywriting/      ← Copy de ventas
        ├── page-cro/         ← Conversión
        ├── seo-audit/        ← SEO
        ├── social-content/   ← Contenido redes
        └── web-design-guidelines/ ← UX/accesibilidad
```

---

## 04 · COLORES (variables CSS)

```css
:root {
  --black:      #0A0A0A;   /* Dominante 60% */
  --gold:       #F5C518;   /* Acento 25% */
  --cream:      #FAF6ED;   /* Neutro 10% */
  --gold-deep:  #B8860B;   /* Secundario 5% */
  --grey:       #6b6b6b;   /* Texto secundario */
  --line:       #e5dfd1;   /* Bordes sobre cream */
  --white:      #ffffff;
}
```

---

## 05 · TIPOGRAFÍAS

```css
/* Google Fonts import */
@import url('https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Serif+Display:ital@0;1&family=JetBrains+Mono:wght@300;400;500&family=Manrope:wght@300;400;500;600;700&display=swap');

font-family: 'Bebas Neue', sans-serif;      /* Display / Headlines */
font-family: 'DM Serif Display', serif;     /* Acentos editoriales */
font-family: 'Manrope', sans-serif;         /* Body / UI */
font-family: 'JetBrains Mono', monospace;   /* Labels / Datos */
```

---

## 06 · SECCIONES (orden en index.html)

```html
<nav>           navegación sticky + glassmorphism
<section id="ticker">     marquee de credenciales
<section id="hero">       headline + MAX + CTAs
<section id="stats">      3 facts de credenciales
<section id="motores">    dos motores explicados
<section id="servicios">  servicios puntuales
<section id="bookkeeping"> 3 paquetes
<section id="credenciales"> por qué elegirnos
<section id="faq">        accordion preguntas
<section id="contacto">   whatsapp + formulario
<footer>        logo + redes + disclaimer
<div id="whatsapp-fab">   botón flotante
```

---

## 07 · ANIMACIONES ACTIVAS

```javascript
// Scroll reveal — Intersection Observer
// Clase .reveal en elementos → animación al entrar viewport
// Dirección: .reveal-up / .reveal-left / .reveal-right

// MAX float
@keyframes float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-8px); }
}

// Parallax hero background
window.addEventListener('scroll', updateParallax, { passive: true });
speed = 0.35;

// FAQ accordion
// max-height transition 0 → auto via JS calculado
```

---

## 08 · WHATSAPP — TODOS LOS LINKS

**Base URL:** `https://wa.me/14707200373?text=`

Todos los botones de servicio deben tener el mensaje pre-llenado correspondiente.
Ver COPY.md sección 12 para los mensajes exactos de cada servicio.

```javascript
// Función helper
function waLink(mensaje) {
  return `https://wa.me/14707200373?text=${encodeURIComponent(mensaje)}`;
}
```

---

## 09 · FORMULARIO DE CONTACTO

El formulario NO envía a un servidor — construye mensaje WhatsApp y abre wa.me:

```javascript
form.addEventListener('submit', (e) => {
  e.preventDefault();
  const nombre = form.nombre.value;
  const servicio = form.servicio.value;
  const mensaje = form.mensaje.value;
  const texto = `Hola MaxTax360°, soy ${nombre}. Me interesa ${servicio}. ${mensaje}`;
  window.open(`https://wa.me/14707200373?text=${encodeURIComponent(texto)}`, '_blank');
});
```

---

## 10 · MOBILE — HAMBURGER MENU

```javascript
// Implementar hamburger menu para < 768px
// Estado: botón 3 líneas → X al abrir
// Drawer con links + WhatsApp CTA
// Cerrar al hacer clic en cualquier link
// Animación: translateX o fade
```

---

## 11 · MAX EL ZORRO — IMPLEMENTACIÓN

```html
<!-- Contenedor MAX en hero -->
<div class="mascot-container">
  <img src="assets/images/max.png" 
       alt="MAX — Mascota de MaxTax360°" 
       class="mascot-img"
       loading="lazy">
  <div class="chip chip-1">
    <span class="chip-num">20+</span>
    <span class="chip-label">LLCS FORMADAS</span>
  </div>
  <div class="chip chip-2">
    <span class="chip-title">IRS</span>
    <span class="chip-sub">TAX PREPARER REG.</span>
  </div>
</div>
```

```css
.mascot-img {
  height: clamp(200px, 36vh, 380px);
  width: auto;
  display: block;
  background: transparent;
  filter: drop-shadow(0 24px 56px rgba(245,197,24,.22)) 
          drop-shadow(0 4px 14px rgba(0,0,0,.6));
  animation: float 3s ease-in-out infinite;
}
```

**PROBLEMA CONOCIDO:** El PNG actual tiene fondo blanco en algunas versiones.
Si se ve el cuadrado blanco, usar: `mix-blend-mode: multiply` como fix temporal.

---

## 12 · SEO — META TAGS

```html
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MaxTax360° | Tax & Business Services en Español | Florida</title>
<meta name="description" content="Tax Preparer registrado en el IRS. Formación de LLC, ITIN, bookkeeping mensual y taxes para emprendedores latinos en EE.UU. Servicio 100% virtual en español.">
<meta name="keywords" content="tax preparer latino, LLC Florida, ITIN application, bookkeeping español, taxes latinos USA">

<!-- Open Graph -->
<meta property="og:title" content="MaxTax360° | Tax & Business Services">
<meta property="og:description" content="Tu equipo de taxes y bookkeeping en español. Tax Preparer IRS + Enrolled Agent.">
<meta property="og:url" content="https://polite-genie-d61f17.netlify.app/">
<meta property="og:type" content="website">
<meta property="og:locale" content="es_US">
```

---

## 13 · DEPLOY WORKFLOW

```bash
# Después de cada cambio en Claude Code:
git add .
git commit -m "descripción breve del cambio"
git push

# Netlify detecta el push y despliega automáticamente en ~30 segundos
# Verificar en: https://app.netlify.com
```

---

## 14 · MARCO LEGAL — INVIOLABLE

**NUNCA usar en el código (HTML, JS, meta tags, alt text, comentarios):**
- CPA / Certified Public Accountant
- Contador Público Certificado
- Auditoría / Audit
- Garantía de resultados

**SIEMPRE usar:**
- Tax Preparer registrado ante el IRS
- Enrolled Agent certificado (aliada)
- Tax & Business Services
- Bookkeeper / Bookkeeping

---

## 15 · SKILLS DISPONIBLES

Cuando hagas cambios de diseño o código, usar estas skills:

```
frontend-design     → diseño visual, layout, componentes
impeccable          → /polish /animate /audit /critique
page-cro            → optimización de conversión
copywriting         → mejoras de copy
web-design-guidelines → UX, accesibilidad, mobile
```

**Prompt base para Claude Code:**
```
Read CLAUDE.md, BRAND.md, and COPY.md first.
Use skills: frontend-design, impeccable, page-cro, copywriting, web-design-guidelines.
[instrucción específica aquí]
```

---

## 16 · PROBLEMAS CONOCIDOS (pendientes de fix)

```
1. MAX fondo blanco visible en hero → fix con CSS o re-exportar PNG
2. Tarjeta vacía (oliva/dorado) en Servicios Puntuales → eliminar
3. Stats originales débiles → reemplazados en COPY.md sección 04
4. FAQ pregunta 3 menciona "CPA" en título → corregir según COPY.md
5. Hamburger menu mobile → implementar según sección 10
6. Emojis del SO como iconos → reemplazar por SVGs lineales gold
```

---

*Fin · CLAUDE.md · MaxTax360° · Mayo 2026*
*Siempre leer BRAND.md y COPY.md en conjunto*
