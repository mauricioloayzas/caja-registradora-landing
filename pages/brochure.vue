<script setup lang="ts">
useHead({
  title: 'Brochure',
  meta: [
    { name: 'description', content: 'Clichín: facturación electrónica, agenda, inventario, cobros y comisiones para tu negocio — todo en un solo lugar.' },
  ],
  link: [
    { rel: 'preconnect', href: 'https://fonts.googleapis.com' },
    { rel: 'preconnect', href: 'https://fonts.gstatic.com', crossorigin: '' },
    { rel: 'stylesheet', href: 'https://fonts.googleapis.com/css2?family=Fraunces:ital,wght@0,300;0,500;0,600;0,700;1,500&family=Work+Sans:wght@400;500;600;700&family=Space+Mono:wght@400;700&display=swap' },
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
        pagebreak: { mode: ['css', 'legacy'] },
      })
      .from(brochure.value)
      .save()
  } finally {
    downloading.value = false
  }
}
</script>

<template>
  <div class="stage">
    <div class="toolbar no-print">
      <button type="button" class="btn-download" :disabled="downloading" @click="descargarPdf">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 3v12" /><path d="M7 10l5 5 5-5" /><path d="M5 21h14" /></svg>
        {{ downloading ? 'Generando PDF…' : 'Descargar PDF' }}
      </button>
    </div>

    <main ref="brochure" class="receipt">
      <section class="hero avoid-break">
        <p class="eyebrow">Facturación · Agenda · Cobros</p>
        <h1 class="headline">Tu negocio,<br><em>organizado</em><br>desde el primer clic.</h1>
        <p class="subhead">Clichín reúne la facturación electrónica, el agendamiento de citas y los cobros de tu negocio en un solo lugar — sin hojas de cálculo ni aplicaciones sueltas.</p>
      </section>

      <div class="perforation" />

      <section class="screens">
        <h2 class="section-title">Así se ve Clichín</h2>

        <div class="shot avoid-break">
          <div class="shot-chrome"><span class="dot" /><span class="dot" /><span class="dot" /><span class="shot-url">clichin.app/tu-negocio/dashboard</span></div>
          <img src="/brochure/dashboard.png" alt="Panel principal de Clichín con citas del día y ventas del mes" loading="lazy">
          <p class="shot-caption">Tu día de un vistazo: citas de hoy, ventas del mes y tu semana completa.</p>
        </div>

        <div class="shot avoid-break">
          <div class="shot-chrome"><span class="dot" /><span class="dot" /><span class="dot" /><span class="shot-url">clichin.app/tu-negocio/facturas</span></div>
          <img src="/brochure/facturas.png" alt="Listado de facturas electrónicas en Clichín" loading="lazy">
          <p class="shot-caption">Factura electrónica en segundos, autorizada por el SRI.</p>
        </div>

        <div class="shot avoid-break">
          <div class="shot-chrome"><span class="dot" /><span class="dot" /><span class="dot" /><span class="shot-url">clichin.app/tu-negocio/agenda</span></div>
          <img src="/brochure/agenda.png" alt="Agenda de citas de Clichín en vista de calendario, una columna por profesional" loading="lazy">
          <p class="shot-caption">Agenda en calendario, una columna por profesional y colores por estado de un vistazo. Citas médicas, de belleza, de servicio técnico — lo que sea. Con link público: tus clientes reservan solos, sin llamarte.</p>
        </div>

        <div class="shot avoid-break">
          <div class="shot-chrome"><span class="dot" /><span class="dot" /><span class="dot" /><span class="shot-url">clichin.app/tu-negocio/inventario</span></div>
          <img src="/brochure/inventario.png" alt="Catálogo de productos y servicios en Clichín" loading="lazy">
          <p class="shot-caption">Catálogo de productos y servicios, con su inventario al día.</p>
        </div>

        <div class="shot avoid-break">
          <div class="shot-chrome"><span class="dot" /><span class="dot" /><span class="dot" /><span class="shot-url">clichin.app/tu-negocio/profesionales</span></div>
          <img src="/brochure/profesionales.png" alt="Listado de profesionales y staff en Clichín" loading="lazy">
          <p class="shot-caption">Tu equipo: quién atiende, en qué local y con qué comisión.</p>
        </div>

        <div class="shot avoid-break">
          <div class="shot-chrome"><span class="dot" /><span class="dot" /><span class="dot" /><span class="shot-url">clichin.app/tu-negocio/profesionales/detalle</span></div>
          <img src="/brochure/profesional-detalle.png" alt="Detalle de un profesional en Clichín: especialidad, servicios, firma electrónica y horario de trabajo" loading="lazy">
          <p class="shot-caption">Cada profesional con su especialidad, los servicios que atiende, firma electrónica propia (opcional, para recetas) y su horario de trabajo por sede — hasta con hora de break.</p>
        </div>

        <div class="shot avoid-break">
          <div class="shot-chrome"><span class="dot" /><span class="dot" /><span class="dot" /><span class="shot-url">clichin.app/tu-negocio/inventario/productos</span></div>
          <img src="/brochure/producto-comision.png" alt="Configuración de % de comisión por producto o servicio en Clichín" loading="lazy">
          <p class="shot-caption">Comisión a la medida: define un % distinto por cada servicio (ej. un tinturado paga más que un corte), sin importar qué profesional lo atienda — o deja que cada profesional use su % general de siempre.</p>
        </div>

        <div class="shot avoid-break">
          <div class="shot-chrome"><span class="dot" /><span class="dot" /><span class="dot" /><span class="shot-url">clichin.app/tu-negocio/profile/whatsapp</span></div>
          <img src="/brochure/whatsapp.png" alt="Configuración de WhatsApp Business en Clichín" loading="lazy">
          <p class="shot-caption">Conecta el WhatsApp Business de tu negocio en un clic — recordatorios y avisos automáticos para tus clientes.</p>
        </div>

        <div class="shot avoid-break">
          <div class="shot-chrome"><span class="dot" /><span class="dot" /><span class="dot" /><span class="shot-url">clichin.app/tu-negocio/profile/telegram</span></div>
          <img src="/brochure/telegram.png" alt="Configuración de Telegram como alternativa a WhatsApp en Clichín" loading="lazy">
          <p class="shot-caption">¿Prefieres Telegram? Conecta tu propio bot en 2 minutos, sin cuenta de Facebook de por medio.</p>
        </div>

        <div class="shot avoid-break">
          <div class="shot-chrome"><span class="dot" /><span class="dot" /><span class="dot" /><span class="shot-url">clichin.app/tu-negocio/profile/payment-methods</span></div>
          <img src="/brochure/payment-methods.png" alt="Métodos de pago configurables en Clichín" loading="lazy">
          <p class="shot-caption">Payphone, transferencia bancaria o efectivo — tú decides cómo te pagan tus clientes.</p>
        </div>

        <div class="shot avoid-break">
          <div class="shot-chrome"><span class="dot" /><span class="dot" /><span class="dot" /><span class="shot-url">clichin.app/tu-negocio/profile/electronic-sign</span></div>
          <img src="/brochure/electronic-sign.png" alt="Configuración de firma electrónica del negocio en Clichín" loading="lazy">
          <p class="shot-caption">Sube tu firma electrónica del SRI una sola vez y tus comprobantes salen autorizados automáticamente.</p>
        </div>

        <div class="shot avoid-break">
          <div class="shot-chrome"><span class="dot" /><span class="dot" /><span class="dot" /><span class="shot-url">clichin.app/tu-negocio/reportes</span></div>
          <img src="/brochure/reportes.png" alt="Reportes de Formulario 104 y ATS en Clichín" loading="lazy">
          <p class="shot-caption">Formulario 104, ATS y tus comprobantes — listos para tu contador.</p>
        </div>
      </section>

      <div class="perforation" />

      <section class="features">
        <h2 class="section-title">Qué incluye</h2>
        <ul class="ticket-list">
          <li class="avoid-break">
            <div class="ticket-row"><span class="item-name">Facturación electrónica SRI</span><span class="leader" /><span class="check">✓</span></div>
            <p class="item-desc">Emite comprobantes autorizados, listos para tus clientes y el SRI.</p>
          </li>
          <li class="avoid-break">
            <div class="ticket-row"><span class="item-name">Agenda de citas en línea</span><span class="leader" /><span class="check">✓</span></div>
            <p class="item-desc">Tus clientes reservan solos, a cualquier hora, desde tu perfil público.</p>
          </li>
          <li class="avoid-break">
            <div class="ticket-row"><span class="item-name">Inventario y bodegas</span><span class="leader" /><span class="check">✓</span></div>
            <p class="item-desc">Controla tu stock en tiempo real, en una o varias bodegas.</p>
          </li>
          <li class="avoid-break">
            <div class="ticket-row"><span class="item-name">Cobros con tarjeta y efectivo</span><span class="leader" /><span class="check">✓</span></div>
            <p class="item-desc">Acepta pagos en línea o en el local, todo en un solo registro.</p>
          </li>
          <li class="avoid-break">
            <div class="ticket-row"><span class="item-name">Recordatorios automáticos</span><span class="leader" /><span class="check">✓</span></div>
            <p class="item-desc">Tus clientes reciben un aviso por WhatsApp o Telegram antes de su cita o pago.</p>
          </li>
          <li class="avoid-break">
            <div class="ticket-row"><span class="item-name">Multi-sucursal y roles de staff</span><span class="leader" /><span class="check">✓</span></div>
            <p class="item-desc">Da acceso a tu equipo según lo que cada quien necesita hacer.</p>
          </li>
          <li class="avoid-break">
            <div class="ticket-row"><span class="item-name">Comisiones por servicio</span><span class="leader" /><span class="check">✓</span></div>
            <p class="item-desc">Cada servicio puede pagar su propio % de comisión — un tinturado distinto a un corte, por ejemplo.</p>
          </li>
          <li class="avoid-break">
            <div class="ticket-row"><span class="item-name">Perfil público de tu negocio</span><span class="leader" /><span class="check">✓</span></div>
            <p class="item-desc">Un link propio para que te encuentren y agenden contigo.</p>
          </li>
        </ul>
      </section>

      <div class="perforation" />

      <section class="how">
        <h2 class="section-title">Cómo funciona</h2>
        <ol class="steps">
          <li class="avoid-break"><span class="step-no">01</span><div><h3>Crea tu cuenta</h3><p>Regístrate gratis, sin tarjeta de crédito.</p></div></li>
          <li class="avoid-break"><span class="step-no">02</span><div><h3>Configura tu negocio</h3><p>Agrega tus servicios o productos, horarios y sucursales.</p></div></li>
          <li class="avoid-break"><span class="step-no">03</span><div><h3>Comparte tu perfil</h3><p>Tu link público para que tus clientes te encuentren y agenden.</p></div></li>
          <li class="avoid-break"><span class="step-no">04</span><div><h3>Factura y cobra</h3><p>Todo queda registrado, listo para el SRI.</p></div></li>
        </ol>
      </section>

      <div class="perforation" />

      <section class="cta avoid-break">
        <h2 class="cta-headline">Empieza gratis hoy</h2>
        <p class="cta-sub">Crea tu cuenta en minutos y organiza tu negocio desde hoy.</p>
        <a href="https://webapp.clichin.app/register" class="btn-crear no-print">Crear cuenta gratis</a>
        <p class="cta-login no-print">¿Ya tienes cuenta? <a href="https://webapp.clichin.app/login">Inicia sesión</a></p>
      </section>

      <div class="barcode" />
      <p class="thanks">GRACIAS POR SU PREFERENCIA</p>
      <p class="made-in">Hecho en Ecuador</p>
      <div class="footer-pad" />
    </main>
  </div>
</template>

<style scoped>
.stage {
  --bg: #ECE7DA;
  --paper: #FBF9F3;
  --paper-shadow: rgba(28, 26, 20, 0.18);
  --ink: #1C1A14;
  --ink-muted: #6B6657;
  --accent: #1F6F52;
  --accent-soft: #E1EEE6;
  --accent-contrast: #FBF9F3;
  --dotted: #C9C3AE;
  --font-display: 'Fraunces', Georgia, serif;
  --font-body: 'Work Sans', system-ui, sans-serif;
  --font-mono: 'Space Mono', 'Courier New', monospace;

  background: var(--bg);
  color: var(--ink);
  font-family: var(--font-body);
  min-height: 100vh;
  padding: 28px 16px 64px;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.toolbar {
  width: 100%;
  max-width: 640px;
  display: flex;
  justify-content: flex-end;
  margin-bottom: 16px;
}

.btn-download {
  font-family: var(--font-mono);
  font-size: 0.8rem;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  background: var(--accent);
  color: var(--accent-contrast);
  border: none;
  padding: 12px 20px;
  border-radius: 999px;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  box-shadow: 0 6px 16px var(--paper-shadow);
  transition: transform 0.15s ease, opacity 0.15s ease;
}
.btn-download:hover { transform: translateY(-1px); }
.btn-download:disabled { opacity: 0.6; cursor: wait; transform: none; }
.btn-download svg { width: 15px; height: 15px; }

.receipt {
  position: relative;
  width: 100%;
  max-width: 640px;
  background: var(--paper);
  box-shadow: 0 24px 48px -16px var(--paper-shadow);
  padding: 8px 0 0;
}

.receipt::before,
.receipt::after {
  content: "";
  position: absolute;
  left: 0;
  right: 0;
  height: 11px;
  background-image:
    linear-gradient(135deg, var(--paper) 50%, transparent 50%),
    linear-gradient(45deg, var(--paper) 50%, transparent 50%);
  background-size: 18px 18px;
  background-position: 0 0, 9px 0;
  background-repeat: repeat-x;
}
.receipt::before { top: -10px; }
.receipt::after { bottom: -10px; transform: scaleY(-1); }

.receipt section { padding: 40px 36px; }
@media (max-width: 480px) { .receipt section { padding: 32px 22px; } }

.perforation {
  height: 0;
  border-top: 2px dotted var(--dotted);
  margin: 0 36px;
}
@media (max-width: 480px) { .perforation { margin: 0 22px; } }

.eyebrow {
  font-family: var(--font-mono);
  font-size: 0.72rem;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: var(--accent);
  margin: 0 0 18px;
}

.headline {
  font-family: var(--font-display);
  font-weight: 600;
  font-size: clamp(2.1rem, 7vw, 3.1rem);
  line-height: 1.08;
  margin: 0 0 20px;
  text-wrap: balance;
}
.headline em { font-style: italic; font-weight: 500; color: var(--accent); }

.subhead {
  font-size: 1.05rem;
  line-height: 1.6;
  color: var(--ink-muted);
  max-width: 46ch;
  margin: 0;
}

.section-title {
  font-family: var(--font-mono);
  font-size: 0.78rem;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--ink-muted);
  margin: 0 0 24px;
  display: flex;
  align-items: center;
  gap: 10px;
}
.section-title::after { content: ""; flex: 1; border-top: 2px dotted var(--dotted); }

.ticket-list { list-style: none; margin: 0; padding: 0; }
.ticket-list li { margin-bottom: 22px; }
.ticket-row { display: flex; align-items: baseline; gap: 10px; font-family: var(--font-mono); }
.item-name { font-weight: 700; font-size: 0.92rem; white-space: nowrap; }
.leader { flex: 1; border-bottom: 2px dotted var(--dotted); transform: translateY(-4px); }
.check { color: var(--accent); font-weight: 700; }
.item-desc { margin: 6px 0 0; color: var(--ink-muted); font-size: 0.92rem; line-height: 1.55; max-width: 50ch; }

.steps { list-style: none; margin: 0; padding: 0; display: flex; flex-direction: column; gap: 22px; }
.steps li { display: flex; gap: 18px; align-items: flex-start; }
.step-no { font-family: var(--font-mono); font-weight: 700; font-size: 1.3rem; color: var(--accent); line-height: 1; flex-shrink: 0; }
.steps h3 { font-family: var(--font-display); font-weight: 600; font-size: 1.1rem; margin: 0 0 4px; }
.steps p { margin: 0; color: var(--ink-muted); font-size: 0.92rem; line-height: 1.55; }

.cta-headline { font-family: var(--font-display); font-weight: 600; font-size: clamp(1.7rem, 5vw, 2.2rem); margin: 0 0 10px; text-wrap: balance; }
.cta-sub { color: var(--ink-muted); margin: 0 0 24px; max-width: 44ch; line-height: 1.55; }
.btn-crear {
  display: inline-block;
  background: var(--accent);
  color: var(--accent-contrast);
  font-family: var(--font-mono);
  font-size: 0.85rem;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  text-decoration: none;
  padding: 14px 28px;
  border-radius: 999px;
  box-shadow: 0 6px 16px var(--paper-shadow);
}
.cta-login { margin-top: 16px; font-size: 0.85rem; color: var(--ink-muted); }
.cta-login a { color: var(--accent); font-weight: 600; }

.barcode {
  height: 46px;
  width: 64%;
  max-width: 280px;
  margin: 36px auto 0;
  background-image: repeating-linear-gradient(
    90deg,
    var(--ink) 0px, var(--ink) 2px,
    transparent 2px, transparent 5px,
    var(--ink) 5px, var(--ink) 6px,
    transparent 6px, transparent 11px,
    var(--ink) 11px, var(--ink) 14px,
    transparent 14px, transparent 17px,
    var(--ink) 17px, var(--ink) 19px,
    transparent 19px, transparent 24px
  );
}
.thanks { text-align: center; font-family: var(--font-mono); font-size: 0.74rem; letter-spacing: 0.1em; margin: 18px 0 2px; }
.made-in { text-align: center; font-family: var(--font-mono); font-size: 0.7rem; color: var(--ink-muted); margin: 0 0 28px; }
.footer-pad { height: 24px; }

.shot { margin-bottom: 30px; }
.shot-chrome {
  display: flex; align-items: center; gap: 6px;
  background: var(--accent-soft);
  border: 1px solid var(--dotted);
  border-bottom: none;
  border-radius: 10px 10px 0 0;
  padding: 9px 12px;
}
.shot-chrome .dot { width: 8px; height: 8px; border-radius: 50%; flex-shrink: 0; }
.shot-chrome .dot:nth-child(1) { background: #E5584F; }
.shot-chrome .dot:nth-child(2) { background: #E8B23D; }
.shot-chrome .dot:nth-child(3) { background: var(--accent); }
.shot-url { margin-left: 8px; font-family: var(--font-mono); font-size: 0.68rem; color: var(--ink-muted); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.shot img { display: block; width: 100%; height: auto; border: 1px solid var(--dotted); border-top: none; border-radius: 0 0 10px 10px; }
.shot-caption { margin: 10px 0 0; font-size: 0.86rem; color: var(--ink-muted); line-height: 1.55; }

@media print {
  .no-print { display: none !important; }
}
</style>
