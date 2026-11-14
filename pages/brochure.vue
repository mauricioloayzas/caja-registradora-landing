<script setup lang="ts">
useHead({
  title: 'Brochure',
  meta: [
    { name: 'description', content: 'Clichín: facturación electrónica, agenda, inventario, cobros y comisiones para tu negocio — todo en un solo lugar.' },
  ],
  link: [
    { rel: 'preconnect', href: 'https://fonts.googleapis.com' },
    { rel: 'preconnect', href: 'https://fonts.gstatic.com', crossorigin: '' },
    { rel: 'stylesheet', href: 'https://fonts.googleapis.com/css2?family=Anton&family=Oswald:wght@400;500;600;700&family=Work+Sans:wght@400;500;600;700&display=swap' },
  ],
})

const brochure = ref<HTMLElement | null>(null)
const downloading = ref(false)

async function descargarPdf() {
  if (!brochure.value || downloading.value) return
  downloading.value = true
  try {
    if (document.fonts?.ready) await document.fonts.ready
    const html2pdf = (await import('html2pdf.js')).default
    await html2pdf()
      .set({
        margin: 0,
        filename: 'Clichin-Brochure.pdf',
        image: { type: 'jpeg', quality: 0.98 },
        html2canvas: {
          scale: 2,
          useCORS: true,
          ignoreElements: (el: Element) => el.classList?.contains('no-print'),
        },
        jsPDF: { unit: 'mm', format: 'a4', orientation: 'portrait' },
        pagebreak: { mode: ['css'] },
      })
      .from(brochure.value)
      .save()
  } finally {
    downloading.value = false
  }
}

const features = [
  { name: 'Facturación electrónica SRI', desc: 'Emite comprobantes autorizados, listos para tus clientes y el SRI.' },
  { name: 'Agenda de citas en línea', desc: 'Tus clientes reservan solos, a cualquier hora, desde tu perfil público.' },
  { name: 'Inventario y bodegas', desc: 'Controla tu stock en tiempo real, en una o varias bodegas.' },
  { name: 'Cobros con tarjeta y efectivo', desc: 'Acepta pagos en línea o en el local, todo en un solo registro.' },
  { name: 'Recordatorios automáticos', desc: 'Tus clientes reciben un aviso por WhatsApp o Telegram antes de su cita o pago.' },
  { name: 'Multi-sucursal y roles de staff', desc: 'Da acceso a tu equipo según lo que cada quien necesita hacer.' },
  { name: 'Comisiones por servicio', desc: 'Cada servicio puede pagar su propio % de comisión — un tinturado distinto a un corte, por ejemplo.' },
  { name: 'Perfil público de tu negocio', desc: 'Un link propio para que te encuentren y agenden contigo.' },
  { name: 'Colores a tu medida', desc: 'Elige el color de texto, botones y fondo de tu página pública — que se vea como tu marca.' },
]

const shots = [
  { url: 'dashboard', img: 'dashboard.png', alt: 'Panel principal de Clichín con citas del día y ventas del mes', caption: 'Tu día de un vistazo: citas de hoy, ventas del mes y tu semana completa.' },
  { url: 'facturas', img: 'facturas.png', alt: 'Listado de facturas electrónicas en Clichín', caption: 'Factura electrónica en segundos, autorizada por el SRI.' },
  { url: 'agenda', img: 'agenda.png', alt: 'Agenda de citas de Clichín en vista de calendario', caption: 'Agenda en calendario, una columna por profesional y colores por estado. Citas médicas, de belleza, de servicio técnico — con link público para que reserven solos.' },
  { url: 'inventario', img: 'inventario.png', alt: 'Catálogo de productos y servicios en Clichín', caption: 'Catálogo de productos y servicios, con su inventario al día.' },
  { url: 'profesionales', img: 'profesionales.png', alt: 'Listado de profesionales y staff en Clichín', caption: 'Tu equipo: quién atiende, en qué local y con qué comisión.' },
  { url: 'profesionales/detalle', img: 'profesional-detalle.png', alt: 'Detalle de un profesional en Clichín', caption: 'Cada profesional con su especialidad, servicios, firma electrónica opcional y horario por sede.' },
  { url: 'inventario/productos', img: 'producto-comision.png', alt: 'Configuración de % de comisión por producto en Clichín', caption: 'Comisión a la medida: un % distinto por servicio, sin importar qué profesional lo atienda.' },
  { url: 'profile/whatsapp', img: 'whatsapp.png', alt: 'Configuración de WhatsApp Business en Clichín', caption: 'Conecta el WhatsApp Business de tu negocio en un clic.' },
  { url: 'profile/telegram', img: 'telegram.png', alt: 'Configuración de Telegram en Clichín', caption: '¿Prefieres Telegram? Conecta tu propio bot en 2 minutos.' },
  { url: 'profile/payment-methods', img: 'payment-methods.png', alt: 'Métodos de pago configurables en Clichín', caption: 'Payphone, transferencia bancaria o efectivo — tú decides.' },
  { url: 'profile/electronic-sign', img: 'electronic-sign.png', alt: 'Configuración de firma electrónica en Clichín', caption: 'Sube tu firma del SRI una sola vez y factura autorizado siempre.' },
  { url: 'reportes', img: 'reportes.png', alt: 'Reportes de Formulario 104 y ATS en Clichín', caption: 'Formulario 104, ATS y tus comprobantes — listos para tu contador.' },
  { url: 'profile/perfil-publico', img: 'perfil-publico-colores.png', alt: 'Selector de colores del perfil público en Clichín: texto, botones y fondo', caption: 'Elige el color de texto, botones y fondo — tu página pública se ve como tu marca, no como una plantilla genérica.' },
]

const steps = [
  { n: '01', title: 'Crea tu cuenta', desc: 'Regístrate gratis, sin tarjeta de crédito.' },
  { n: '02', title: 'Configura tu negocio', desc: 'Agrega tus servicios o productos, horarios y sucursales.' },
  { n: '03', title: 'Comparte tu perfil', desc: 'Tu link público para que tus clientes te encuentren y agenden.' },
  { n: '04', title: 'Factura y cobra', desc: 'Todo queda registrado, listo para el SRI.' },
]
</script>

<template>
  <div class="stage">
    <div class="toolbar no-print">
      <button type="button" class="btn-download" :disabled="downloading" @click="descargarPdf">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M12 3v12" /><path d="M7 10l5 5 5-5" /><path d="M5 21h14" /></svg>
        {{ downloading ? 'Generando PDF…' : 'Descargar PDF' }}
      </button>
    </div>

    <main ref="brochure" class="brochure">
      <!-- HERO -->
      <section class="panel panel-ink hero avoid-break">
        <div class="inner hero-grid">
          <div class="hero-copy">
            <p class="chevrons">›› ›</p>
            <p class="chevron-label">Facturación · Agenda · Cobros</p>
            <h1 class="display">
              Tu negocio,
              <span class="display-accent">organizado</span>
              desde el primer clic.
            </h1>
            <p class="subhead">Clichín reúne la facturación electrónica, el agendamiento de citas y los cobros de tu negocio en un solo lugar — sin hojas de cálculo ni aplicaciones sueltas.</p>
          </div>
          <div class="hero-shot">
            <div class="angle-frame">
              <img src="/brochure/dashboard.png" alt="Panel principal de Clichín" loading="lazy">
            </div>
          </div>
        </div>
        <p class="wordmark">CLICHÍN</p>
      </section>

      <!-- QUÉ INCLUYE -->
      <section class="panel panel-yellow features page-start">
        <div class="inner">
          <p class="chevron-label chevron-label-ink">Qué incluye</p>
          <ul class="feature-list">
            <li v-for="f in features" :key="f.name" class="feature-row avoid-break">
              <span class="feature-check">✓</span>
              <div>
                <p class="feature-name">{{ f.name }}</p>
                <p class="feature-desc">{{ f.desc }}</p>
              </div>
            </li>
          </ul>
        </div>
      </section>

      <!-- ASÍ SE VE -->
      <section class="panel panel-ink screens page-start">
        <div class="inner">
          <p class="chevron-label">Así se ve Clichín</p>
          <div class="shot-grid">
            <div v-for="s in shots" :key="s.url" class="shot avoid-break">
              <div class="shot-tag">clichin.app/tu-negocio/{{ s.url }}</div>
              <div class="shot-frame">
                <img :src="`/brochure/${s.img}`" :alt="s.alt" loading="lazy">
              </div>
              <p class="shot-caption">{{ s.caption }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- CÓMO FUNCIONA -->
      <section class="panel panel-yellow how page-start">
        <div class="inner">
          <p class="chevron-label chevron-label-ink">Cómo funciona</p>
          <ol class="steps">
            <li v-for="s in steps" :key="s.n" class="step avoid-break">
              <span class="step-no">{{ s.n }}</span>
              <div>
                <h3>{{ s.title }}</h3>
                <p>{{ s.desc }}</p>
              </div>
            </li>
          </ol>
        </div>
      </section>

      <!-- CTA -->
      <section class="panel panel-ink cta page-start avoid-break">
        <div class="inner cta-inner">
          <p class="chevrons">›› ›</p>
          <h2 class="display cta-display">Empieza gratis hoy</h2>
          <p class="subhead">Crea tu cuenta en minutos y organiza tu negocio desde hoy.</p>
          <a href="https://webapp.clichin.app/register" class="chevron-btn no-print">Crear cuenta gratis</a>
          <p class="cta-login no-print">¿Ya tienes cuenta? <a href="https://webapp.clichin.app/login">Inicia sesión</a></p>
          <p class="made-in">Hecho en Ecuador</p>
        </div>
      </section>
    </main>
  </div>
</template>

<style scoped>
.stage {
  --ink: #282828;
  --ink-soft: #3A3A3A;
  --paper: #FFFFFF;
  --bg-light: #F7F7F7;
  --muted-light: #C9C9C9;
  --muted-dark: #6B6B6B;
  --font-display: 'Anton', 'Oswald', sans-serif;
  --font-label: 'Oswald', sans-serif;
  --font-body: 'Work Sans', system-ui, sans-serif;

  font-family: var(--font-body);
}

.toolbar {
  display: flex;
  justify-content: center;
  padding: 20px 16px 0;
}
.btn-download {
  font-family: var(--font-label);
  font-weight: 600;
  font-size: 0.85rem;
  letter-spacing: 0.03em;
  text-transform: uppercase;
  background: var(--ink);
  color: var(--paper);
  border: 2px solid var(--ink);
  padding: 12px 22px;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  clip-path: polygon(0 0, calc(100% - 16px) 0, 100% 50%, calc(100% - 16px) 100%, 0 100%);
  transition: transform 0.15s ease, opacity 0.15s ease;
}
.btn-download:hover { transform: translateY(-1px); }
.btn-download:disabled { opacity: 0.6; cursor: wait; transform: none; }
.btn-download svg { width: 15px; height: 15px; }

/* Repetido (no solo heredado de .stage): html2pdf clona el <main ref="brochure">
   por separado para generar el PDF, sin su ancestro real — si las variables solo
   vivieran en .stage, el clon no las heredaría y los fondos/colores saldrían en
   blanco. Con esto el elemento capturado se basta solo. */
.brochure {
  width: 100%;
  --ink: #282828;
  --ink-soft: #3A3A3A;
  --paper: #FFFFFF;
  --bg-light: #F7F7F7;
  --muted-light: #C9C9C9;
  --muted-dark: #6B6B6B;
  --font-display: 'Anton', 'Oswald', sans-serif;
  --font-label: 'Oswald', sans-serif;
  --font-body: 'Work Sans', system-ui, sans-serif;
}

.panel { width: 100%; }
.panel-ink { background: var(--ink); color: var(--paper); }
.panel-yellow { background: var(--bg-light); color: var(--ink); }

.inner {
  max-width: 920px;
  margin: 0 auto;
  padding: 64px 28px;
}
@media (max-width: 560px) { .inner { padding: 48px 20px; } }

.chevrons {
  font-family: var(--font-display);
  color: var(--paper);
  font-size: 1.4rem;
  letter-spacing: 2px;
  margin: 0 0 18px;
}
.panel-yellow .chevrons { color: var(--ink); }

.chevron-label {
  display: inline-block;
  font-family: var(--font-label);
  font-weight: 600;
  font-size: 0.85rem;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  background: var(--paper);
  color: var(--ink);
  padding: 10px 24px 10px 18px;
  margin: 0 0 32px;
  clip-path: polygon(0 0, calc(100% - 16px) 0, 100% 50%, calc(100% - 16px) 100%, 0 100%);
}
.chevron-label-ink {
  background: var(--ink);
  color: var(--paper);
}

/* HERO */
.hero { padding-bottom: 8px; }
.hero-grid {
  display: grid;
  grid-template-columns: 1.1fr 0.9fr;
  gap: 40px;
  align-items: center;
  padding-bottom: 40px;
}
@media (max-width: 760px) { .hero-grid { grid-template-columns: 1fr; } }

.display {
  font-family: var(--font-display);
  text-transform: uppercase;
  font-size: clamp(2.1rem, 6vw, 3.2rem);
  line-height: 1.25;
  margin: 0 0 20px;
  text-wrap: balance;
}
.display-accent { color: var(--paper); text-decoration: underline; text-decoration-thickness: 4px; text-underline-offset: 3px; }
.panel-yellow .display-accent { color: var(--ink); }

.subhead {
  font-size: 1.02rem;
  line-height: 1.6;
  color: var(--muted-light);
  max-width: 46ch;
  margin: 0;
}
.panel-yellow .subhead,
.panel-yellow .feature-desc { color: var(--muted-dark); }

.angle-frame {
  border: 3px solid var(--paper);
  padding: 6px;
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 36px), calc(100% - 36px) 100%, 0 100%);
}
.angle-frame img { display: block; width: 100%; height: auto; }

.wordmark {
  font-family: var(--font-display);
  text-transform: uppercase;
  font-size: clamp(2.4rem, 9vw, 4.5rem);
  color: var(--ink-soft);
  -webkit-text-stroke: 1px var(--muted-dark);
  text-align: right;
  margin: 0;
  padding: 0 28px 28px;
  letter-spacing: 2px;
}

/* FEATURES */
.feature-list { list-style: none; margin: 0; padding: 0; display: flex; flex-direction: column; gap: 22px; }
.feature-row { display: flex; align-items: flex-start; gap: 14px; }
.feature-check {
  flex-shrink: 0;
  width: 28px; height: 28px;
  background: var(--ink);
  color: var(--paper);
  font-weight: 700;
  display: flex; align-items: center; justify-content: center;
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 8px), calc(100% - 8px) 100%, 0 100%);
}
.feature-name { font-family: var(--font-label); font-weight: 600; font-size: 1.02rem; margin: 0 0 2px; }
.feature-desc { font-size: 0.92rem; line-height: 1.55; color: var(--muted-dark); margin: 0; max-width: 56ch; }

/* SCREENS */
.shot-grid { display: flex; flex-direction: column; gap: 36px; }
.shot-tag {
  display: inline-block;
  font-family: var(--font-label);
  font-size: 0.72rem;
  font-weight: 500;
  letter-spacing: 0.04em;
  color: var(--ink);
  background: var(--paper);
  padding: 6px 14px;
  margin-bottom: -2px;
  clip-path: polygon(0 0, calc(100% - 10px) 0, 100% 50%, calc(100% - 10px) 100%, 0 100%);
}
.shot-frame { border: 2px solid var(--muted-dark); }
.shot-frame img { display: block; width: 100%; height: auto; }
.shot-caption { margin: 12px 0 0; font-size: 0.9rem; line-height: 1.55; color: var(--muted-light); max-width: 68ch; }

/* HOW */
.steps { list-style: none; margin: 0; padding: 0; display: flex; flex-direction: column; gap: 28px; }
.step { display: flex; gap: 20px; align-items: flex-start; }
.step-no { font-family: var(--font-display); font-size: 2.2rem; line-height: 1; color: var(--ink); opacity: 0.35; flex-shrink: 0; }
.step h3 { font-family: var(--font-label); font-weight: 700; font-size: 1.15rem; margin: 0 0 4px; text-transform: uppercase; }
.step p { margin: 0; font-size: 0.95rem; line-height: 1.55; color: #3A3330; }

/* CTA */
.cta-inner { text-align: center; }
.cta .chevrons { text-align: center; }
.cta-display { margin-bottom: 14px; }
.cta .subhead { margin: 0 auto 32px; }
.chevron-btn {
  display: inline-block;
  font-family: var(--font-label);
  font-weight: 700;
  font-size: 0.95rem;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  text-decoration: none;
  background: var(--paper);
  color: var(--ink);
  padding: 16px 20px 16px 28px;
  clip-path: polygon(0 0, calc(100% - 20px) 0, 100% 50%, calc(100% - 20px) 100%, 0 100%);
}
.cta-login { margin: 20px 0 0; font-size: 0.9rem; color: var(--muted-light); }
.cta-login a { color: var(--paper); font-weight: 600; text-decoration: underline; }
.made-in { margin: 40px 0 0; font-family: var(--font-label); font-size: 0.75rem; letter-spacing: 0.1em; text-transform: uppercase; color: var(--muted-dark); }

.avoid-break {
  break-inside: avoid;
  page-break-inside: avoid;
}
.page-start {
  break-before: page;
  page-break-before: always;
}

@media print {
  .no-print { display: none !important; }
}
</style>
