# BRAND.md — MAXTAX360°
## Sistema de Identidad Visual y Estrategia de Marca
*Para uso exclusivo de Claude Design · No modificar sin autorización*

---

## 01 · ESENCIA DE MARCA

### Propósito
MaxTax360° existe para que el emprendedor latino en EE.UU. nunca más sienta que el sistema fiscal está en su contra. Lo que para otros es confuso, costoso e intimidante — para nuestros clientes es claro, accesible y resuelto.

### Posicionamiento
**"El equipo tributario que el latino en EE.UU. siempre mereció tener."**

No somos una firma fría y distante. No somos un notario sin credenciales. Somos un equipo registrado ante el IRS, respaldado por Enrolled Agents certificados, que habla tu idioma — literal y figurativamente.

### Promesa de marca
Cuando trabajas con MaxTax360°, no estás solo frente al IRS. Tienes un equipo que entiende tu negocio, habla español, responde en menos de 2 horas, y está contigo los 12 meses del año.

### Personalidad de marca (los 5 arquetipos)
1. **El Experto Cercano** — Sabe más que tú sobre taxes, pero te lo explica como un amigo, no como un académico
2. **El Guardián** — Protege al cliente de errores, multas y mal manejo fiscal
3. **El Emprendedor** — Entiende desde adentro lo que es construir un negocio desde cero
4. **El Latino** — Comparte cultura, idioma, valores y contexto migratorio
5. **El Profesional** — Credenciales reales, procesos ordenados, resultados verificables

---

## 02 · SISTEMA DE COLOR

### Paleta principal

| Nombre | Hex | RGB | Rol | Uso |
|---|---|---|---|---|
| **Onyx Black** | `#0A0A0A` | 10,10,10 | Dominante | Fondos hero, nav, footer, secciones de peso |
| **Signal Gold** | `#F5C518` | 245,197,24 | Acento principal | Precios, números, CTAs, palabras clave en headlines |
| **Soft Cream** | `#FAF6ED` | 250,246,237 | Neutro cálido | Fondos de secciones alternas, texto sobre negro |
| **Deep Gold** | `#B8860B` | 184,134,11 | Acento secundario | Hover states, sombras de gold, variante oscura |

### Regla cromática de secciones
```
HERO          → Onyx Black fondo · Cream + Gold texto
TICKER        → Onyx Black fondo · Gold texto
DOS MOTORES   → Soft Cream fondo · Black texto · Gold acentos
SERVICIOS     → Onyx Black fondo · Cream texto · Gold precios
BOOKKEEPING   → Soft Cream fondo · Black texto · Gold featured card
CREDENCIALES  → Onyx Black fondo · Cream texto · Gold highlights
FAQ           → Onyx Black fondo · Cream texto · Gold iconos
CONTACTO      → Soft Cream fondo · Black texto · Gold CTA
FOOTER        → Onyx Black fondo · Cream/Gold texto
```

### Reglas de uso de color — INVIOLABLES
- **Gold NUNCA** como fondo de sección entera (pierde impacto)
- **Cream** solo en secciones de contenido largo — nunca en hero o footer
- **Negro** siempre con texto Cream o Gold — nunca texto negro sobre negro
- Máximo **3 colores por sección** — nunca los 4 juntos

### Gradientes aprobados
- Hero ambient: `radial-gradient(ellipse 70% 60% at 65% 50%, rgba(245,197,24,0.08) 0%, transparent 65%)`
- Gold glow bajo MAX: `radial-gradient(ellipse 50% 40% at 60% 70%, rgba(245,197,24,0.12) 0%, transparent 60%)`
- Separadores: `linear-gradient(90deg, transparent, #F5C518 50%, transparent)`

---

## 03 · SISTEMA TIPOGRÁFICO

### Stack completo
| Fuente | Rol | Peso | Uso específico |
|---|---|---|---|
| **Bebas Neue** | Display / Headlines | Regular | Titulares de sección, números grandes, CTA principal |
| **DM Serif Display** | Serif editorial | Regular + Italic | Taglines, frases de impacto, elementos de distinción |
| **Manrope** | Body / UI | 300–700 | Todo el texto de párrafo, labels, botones, navegación |
| **JetBrains Mono** | Técnica / Datos | 400–500 | Precios, códigos, etiquetas de categoría, metadata |

### Jerarquía tipográfica
```
H1 Hero:        Bebas Neue · clamp(3.5rem, 8vw, 7rem) · uppercase · leading-none
H2 Sección:     Bebas Neue · clamp(2rem, 5vw, 4rem) · uppercase
H3 Subtítulo:   DM Serif Display Italic · clamp(1.2rem, 2.5vw, 1.8rem)
Body:           Manrope 400 · 0.95rem · leading-1.7
Labels:         JetBrains Mono 500 · 0.6rem · tracking-0.3em · uppercase
Precios:        Bebas Neue · 2.5–4rem · Signal Gold
CTAs:           Manrope 700 · 0.85rem · tracking-0.08em · uppercase
```

### Combinaciones aprobadas
- Titular: Bebas Neue blanco/cream + palabra clave en Signal Gold
- Subtítulo: DM Serif Display Italic en tono atenuado (opacity 0.7)
- Precio: símbolo $ en Manrope pequeño + número en Bebas Neue grande + "/mes" en Manrope gris

---

## 04 · SISTEMA DE COMPONENTES VISUALES

### Cards de servicio (negro)
```
Fondo:          #1a1a1a (ligeramente más claro que negro puro)
Borde:          1px solid rgba(245,197,24, 0.15)
Hover:          borde gold sólido + leve lift (translateY -2px)
Label arriba:   JetBrains Mono · gold · uppercase · tracking amplio
Nombre:         Manrope 600 · cream
Precio:         Bebas Neue · gold · grande
Micro-copy:     Manrope 300 italic · gris atenuado
CTA link:       "CONSULTAR POR WHATSAPP →" Manrope uppercase tracking
```

### Cards de bookkeeping (cream)
```
Fondo base:     white (#FFFFFF) con borde light
Featured card:  Onyx Black fondo + badge "MÁS POPULAR" en gold
Precio:         Bebas Neue · gold-deep (#B8860B) sobre cream / gold sobre negro
Check items:    gold checkmark SVG · Manrope 400
CTA featured:   fondo gold · texto negro · bold
CTA otros:      borde negro · texto negro · hover gold
```

### Stats strip
```
3 columnas separadas por línea gold vertical
Número:         Bebas Neue · 3–4rem · Signal Gold
Label:          JetBrains Mono · 0.6rem · Cream/Gold · uppercase · tracking amplio
Fondo:          Onyx Black
```

### FAQ Accordion
```
Pregunta:       Manrope 500 · cream · padding generoso
Ícono +/×:      Signal Gold · transición suave rotación
Respuesta:      Manrope 300 · cream opacity 0.75 · max-height animado
Separador:      1px solid rgba(245,197,24, 0.1)
```

### Navegación
```
Fondo:          Onyx Black + blur(20px) glassmorphism al scroll
Logo:           "Max" cream + "Tax" gold + "360°" cream
Links:          JetBrains Mono uppercase tracking · cream · hover gold
CTA WhatsApp:   botón gold · texto negro · hover deep-gold
```

### Botón flotante WhatsApp
```
Fondo:          #25D366 (verde WhatsApp oficial)
Ícono:          SVG WhatsApp blanco
Posición:       fixed bottom-right · z-index 9999
Animación:      pulse sutil · escala 1.05 en hover
```

---

## 05 · MAX EL ZORRO — SISTEMA VISUAL

### Estado actual
Las imágenes actuales (8 PNGs) tienen estilo 3D/Pixar con riesgo de copyright. Se usan temporalmente mientras se desarrolla el MAX definitivo.

### Problema técnico actual
El PNG de MAX tiene fondo blanco que se ve sobre el fondo oscuro del hero. Solución recomendada: medallón circular con fondo negro o gold detrás de MAX.

### MAX definitivo (para cuando se rediseñe)
```
Estilo:         Vector flat 2D editorial — The Economist, Monocle, HBR
Especie:        Zorro antropomorfo · esbelto · 7 cabezas de alto
Pelaje:         #F5C518 gold base · plano sombra único más oscuro
Morro:          #FAF6ED cream · parche pequeño
Orejas:         Triangulares puntiagudas · interior negro
Ojos:           Entrecerrados inteligentes · línea curva sutil · NUNCA círculos grandes
Gafas:          Marco rectangular negro · lente con tinte cream · permanentes
Expresión:      Neutral-confiada · sonrisa cerrada sutil · NUNCA dientes
Chaqueta:       #0A0A0A negra · dos solapas · single-breasted
Camisa:         Cream visible en V al cuello
Corbata:        #F5C518 gold solid · nudo Windsor pequeño
Manos:          Siempre sosteniendo algo (libreta, calculadora, bolígrafo)
Cola:           Visible siempre · punta cream · añade movimiento sin romper silueta
```

### Poses disponibles (actuales)
1. Señalando hacia adelante con libro — MEJOR para hero
2. Brazos cruzados pensando — para secciones de credibilidad
3. Con teléfono y café — para secciones de contacto
4. Sosteniendo dinero — para secciones de ahorro
5. Señalando lateralmente — para CTAs

### Uso de MAX en landing
```
Hero:           Lado derecho · max 380px · floating animation sutil
Credenciales:   Aparición discreta o ausente
FAQ:            No usar (MAX no en secciones técnicas)
Contacto:       Opcional, pequeño
```

### Chips flotantes sobre MAX en hero
```
Chip 1 (arriba-izq):  "20+" en Bebas Neue gold + "LLCS FORMADAS" en JetBrains
Chip 2 (abajo-der):   "IRS" en Bebas + "TAX PREPARER REG." en JetBrains
Fondo chip:           #0A0A0A semi-transparente · borde gold sutil · border-radius 6px
```

---

## 06 · ANIMACIONES Y MOVIMIENTO

### Filosofía
Las animaciones refuerzan profesionalismo — nunca distraen. Principio: si la animación llama más atención que el contenido, está mal hecha.

### Animaciones aprobadas
```
Scroll reveal:    opacity 0→1 + translateY 20px→0 · duración 0.65s · ease-out
                  Dirección: up para contenido, left/right para cards alternadas
MAX float:        translateY -8px · duración 3s · ease-in-out · infinite alternate
Ticker:           scrolling horizontal continuo · pause on hover
FAQ:              max-height 0→auto · duración 0.4s · ease-in-out
Nav scroll:       backdrop-filter blur activa al scroll · transición 0.3s
WhatsApp pulse:   scale 1→1.08 · duración 2s · ease-in-out · infinite
Parallax hero:    background translateY a 0.35 velocidad del scroll
Card hover:       translateY -2px · box-shadow gold · duración 0.2s
```

### NO hacer
- Animaciones que tarden más de 1 segundo
- Rotaciones que no tengan propósito
- Bounce effects (infantilizan la marca)
- Parpadeos o flashes
- Efectos de glitch o distorsión
- Parallax agresivo que maree

---

## 07 · PSICOLOGÍA DE CONVERSIÓN

### El cliente y sus miedos
El emprendedor latino que llega a MaxTax360° tiene estos miedos no dichos:
- "¿Me van a cobrar más de lo que vale?"
- "¿Me van a explicar en términos que no entiendo?"
- "¿Son reales o son como los notarios que no saben?"
- "¿Qué pasa si el IRS me manda una carta?"
- "¿Puedo confiar en alguien que no conozco en persona?"

### Elementos de conversión en cada sección

**Hero (0-3 segundos — la decisión de quedarse):**
- Headline bold que habla directamente al problema, no a nosotros
- Credencial visible sin abrumar: "Tax Preparer IRS · Enrolled Agent · En Español"
- Urgencia real: "Respondemos en menos de 2 horas hábiles"
- MAX como elemento de calidez humana, no protagonismo

**Stats (prueba social):**
- NO usar números pequeños que erosionan credibilidad
- Enfocarse en lo cualitativo cuando los cuantitativos son modestos
- Alternativas: "100% en Español" · "IRS Registrado" · "Enrolled Agent Aliado"

**Servicios puntuales (reducción de fricción):**
- Precio visible desde el primer vistazo — sin "consultar precio"
- Micro-copy que neutraliza objeciones debajo del precio
- CTA directo a WhatsApp con mensaje pre-llenado del servicio

**Bookkeeping (valor percibido):**
- Card destacada "MÁS POPULAR" dirige decisión sin forzar
- Beneficio de taxes incluidos desde mes 7 = ahorro real calculable
- Mes a mes sin contrato = reduce miedo al compromiso

**Credenciales (manejo de desconfianza):**
- "No somos un notario. No somos improvisados." — habla directo al miedo
- Link verificable a IRS.gov/taxpros
- Enrolled Agent = la credencial máxima del IRS mencionada explícitamente

**FAQ (resolver objeciones antes de que surjan):**
- Las 5 preguntas que más hace el cliente antes de contratar
- Respuestas cortas, directas, sin tecnicismos
- Cada respuesta termina con una micro-acción sugerida

**Contacto (friction cero):**
- WhatsApp como CTA principal — no email, no formulario genérico
- Formulario como alternativa para el perfil más formal
- "Sin compromisos" — neutraliza el miedo al "me van a presionar"

---

## 08 · REGLAS DE DISEÑO

### Lo que SIEMPRE debe estar
- Logo con símbolo de grado (MaxTax360°)
- WhatsApp button en nav visible siempre
- Botón flotante WhatsApp en mobile
- "Tax Preparer registrado ante el IRS" en algún lugar visible
- "Enrolled Agent certificado" mencionado al menos una vez
- Precios visibles sin necesidad de hacer clic

### Lo que NUNCA debe aparecer
- Palabras: CPA, contador, auditoría, contaduría, firma contable
- Número de PTIN (solo "Registrado ante el IRS" con link)
- Emojis del sistema operativo como iconografía
- Testimoniales inventados o con nombres falsos
- Promesas de "garantía" o "aprobación segura"
- Precios sin especificar claramente qué incluyen

### Iconografía aprobada
- Iconos lineales SVG monocromos (stroke 1.5px) en gold o cream
- Sin emojis nativos como iconos de sección
- Sin stock icons genéricos (evitar los que todos usan)
- Preferir números o tipografía como elementos visuales

---

## 09 · SECCIONES DE LA LANDING (ORDEN Y PROPÓSITO)

```
01 NAV          → Navegación sticky · Logo + Links + WhatsApp CTA
02 TICKER       → Credenciales en movimiento · primera impresión de autoridad
03 HERO         → Headline + Propuesta de valor + MAX + 2 CTAs + micro-credenciales
04 STATS        → 3 números/hechos de prueba social
05 DOS MOTORES  → Explicar la dualidad: puntual vs recurrente
06 PUNTUALES    → 11 servicios con precios · agrupados en 5 categorías
07 BOOKKEEPING  → 3 paquetes comparativos · Starter/Business/Premium
08 CREDENCIALES → Por qué elegir MaxTax360° · Tax Preparer + EA + Latino
09 FAQ          → 5 preguntas frecuentes en accordion
10 CONTACTO     → WhatsApp + Formulario · split layout
11 FOOTER       → Logo + links + redes + disclaimer legal
```

### Categorías de servicios puntuales
```
FORMACIÓN:      LLC + EIN ($350) · LLC + EIN + OA ($497)
DOCUMENTOS:     Operating Agreement ($197)
IDENTIFICACIÓN: ITIN USA ($200) · ITIN Exterior ($300) · EIN solo ($97)
CUMPLIMIENTO:   Annual Report Florida ($200)
ASESORÍA:       Consultoría 1h ($97) · Consultoría 30min ($57)
TAXES:          Individuales ($150-350) · Negocios ($300-600)
```

---

## 10 · COPY APROBADO — FRASES CLAVE

### Headlines de sección (usar exactas)
- Hero: **"Tus taxes y tu negocio, en las mejores manos."**
- Dos Motores: **"¿Necesitas algo puntual o soporte continuo?"**
- Servicios: **"Servicios Puntuales"** + sub: "Precios claros, sin sorpresas."
- Bookkeeping: **"Bookkeeping Mensual"** + sub: "Tu contabilidad en piloto automático."
- Credenciales: **"Credenciales Reales, Resultados Reales."**
- FAQ: **"Lo Que Más Preguntan"**
- Contacto: **"¿Listo Para Empezar?"**

### Taglines aprobados
- "Respondemos en menos de 2 horas hábiles."
- "Sin contratos a largo plazo. Mes a mes."
- "Tax Preparer IRS · Enrolled Agent · En Español"
- "Atendemos clientes en todo el territorio nacional."
- "Servicio 100% virtual en español."
- "Sin sorpresas al final del año."

### Micro-copy de servicios (debajo del precio)
- LLC + EIN: "Todo incluido. Sin sorpresas."
- LLC + OA: "Protección legal completa."
- ITIN: "Con Enrolled Agent certificado."
- Annual Report: "Evita multas del Estado."
- Bookkeeping Business: "El más elegido."
- Consultoría: "Resuelve tus dudas hoy."

### CTAs aprobados
- Principal: "HABLAR AHORA" (→ WhatsApp)
- Secundario: "VER PRECIOS →" (→ scroll a servicios)
- Cards: "CONSULTAR POR WHATSAPP →"
- Bookkeeping: "EMPEZAR AHORA"
- Contacto: "ESCRIBIR POR WHATSAPP"
- Formulario: "ENVIAR POR WHATSAPP →"

### Frases PROHIBIDAS
- "Tu contador en el bolsillo" → usar "Tu bookkeeper en el bolsillo"
- "Firma de contadores" → usar "Equipo de Tax & Business Services"
- "Contaduría" → usar "bookkeeping" o "servicios tributarios"
- "Garantizamos" → usar "trabajamos para que"
- "Auditoría" → no usar bajo ninguna circunstancia

---

## 11 · MOBILE FIRST

### Breakpoints
```
Mobile:   < 768px
Tablet:   768px – 1024px  
Desktop:  > 1024px
```

### Comportamiento mobile crítico
- Nav: hamburger menu (3 líneas) → drawer con links + WhatsApp CTA
- Hero: MAX va DEBAJO del copy, no al lado (stack vertical)
- Stats: 1 columna apilada
- Servicios: 1 card por fila
- Bookkeeping: stack vertical, featured card primero
- WhatsApp FAB: 20% más grande que en desktop (touch target mínimo 48px)
- Formulario: full width

---

*Fin · BRAND.md · MaxTax360° · Mayo 2026*
*Usar junto con COPY.md al prompt a Claude Design*
