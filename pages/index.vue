<script setup lang="ts">
useSeoMeta({
  title: 'Agendamiento de citas para spas, barberías, peluquerías y clínicas',
  description: 'Clichín es el software de agendamiento de citas para spas, barberías, peluquerías, salones de manicure y profesionales de la salud: portal público para que tus clientes reserven solos, recordatorios automáticos, historia clínica con diagnósticos CIE-11 y receta, además de facturación electrónica SRI integrada.',
})
</script>

<template>
  <section class="hero">
    <div class="container">
      <img src="/logo.png" alt="Clichín" class="hero-logo">
      <h1>Agendamiento de citas para spas, barberías, peluquerías y consultorios de salud</h1>
      <p>Tus clientes reservan solos desde un portal público, reciben confirmación y recordatorios por WhatsApp, y cada cita se factura sola. Si eres profesional de la salud, Clichín además lleva la historia clínica completa de cada paciente, con diagnósticos CIE-11 y receta — todo conectado con tu facturación electrónica SRI, inventario y cobros.</p>
    </div>
  </section>

  <main class="container">
    <section class="section feature-rows">
      <div class="feature-row">
        <div class="feature-text">
          <h3 class="feature-title">Reservas solas, sin llamadas ni mensajes manuales</h3>
          <p>Tu portal público de agendamiento: cualquier cliente reserva la hora que quiera, a cualquier hora, sin que tengas que contestar el teléfono.</p>
        </div>
        <div class="feature-image">
          <img src="/brochure/agenda.png" alt="Portal público de agendamiento de Clichín" loading="lazy">
        </div>
      </div>

      <div class="feature-row reverse">
        <div class="feature-text">
          <h3 class="feature-title">Confirmación y recordatorios automáticos</h3>
          <p>Cada cita se confirma y se recuerda sola por WhatsApp o Telegram, para que bajen las inasistencias sin que tengas que escribirle a nadie.</p>
        </div>
        <div class="feature-image">
          <img src="/brochure/whatsapp.png" alt="Recordatorio de cita de Clichín por WhatsApp" loading="lazy">
        </div>
      </div>

      <div class="feature-row">
        <div class="feature-text">
          <h3 class="feature-title">Se factura sola, sin que muevas un dedo</h3>
          <p>Al confirmarse la cita, Clichín emite la factura electrónica autorizada por el SRI automáticamente — no tienes que volver a digitarla.</p>
        </div>
        <div class="feature-image">
          <img src="/brochure/facturas.png" alt="Factura electrónica automática de Clichín" loading="lazy">
        </div>
      </div>
    </section>

    <section class="section">
      <h2>Todo lo que necesita tu negocio</h2>
      <div class="grid">
        <div class="card">
          <h3>Agendamiento de citas</h3>
          <p>Para spas, barberías, peluquerías, salones de manicure y consultorios: tus clientes agendan en línea desde tu portal público, reciben confirmación y recordatorios automáticos, y la cita se factura sola al confirmarse.</p>
        </div>
        <div class="card">
          <h3>Agendamiento para profesionales de la salud</h3>
          <p>Para médicos, odontólogos y psicólogos: historia clínica por paciente con antecedentes, signos vitales, diagnósticos codificados en CIE-11 y receta, con manejo reforzado de datos sensibles de salud.</p>
        </div>
        <div class="card">
          <h3>Facturación electrónica SRI</h3>
          <p>Facturas, proformas, notas de crédito y débito, guías de remisión, retenciones y liquidaciones de compra, autorizadas directamente con el SRI.</p>
        </div>
        <div class="card">
          <h3>Contabilidad NIIF</h3>
          <p>Plan de cuentas NIIF, asientos automáticos al facturar y comprar, y los estados financieros (Balance General, Estado de Resultados, Flujo de Efectivo) listos para la Superintendencia de Compañías.</p>
        </div>
        <div class="card">
          <h3>Inventario</h3>
          <p>Productos, bodegas, proveedores y movimientos de stock conectados directamente con lo que facturas.</p>
        </div>
        <div class="card">
          <h3>Cobros y pagos</h3>
          <p>Pagos en línea con Payphone o transferencia bancaria con comprobante, con aprobación desde el panel de administración.</p>
        </div>
      </div>
    </section>

    <section class="section">
      <h2>Planes</h2>
      <p>Elige el plan según lo que necesita tu negocio. Todos incluyen facturación electrónica SRI, contabilidad NIIF e inventario como base, con <strong>usuarios de tu equipo y mensajes de WhatsApp o Telegram ilimitados</strong>, sin topes por volumen.</p>
      <p class="plans-tax-note"><strong>Todos los precios son más impuestos (IVA).</strong></p>
      <div class="plans-grid">
        <div class="plan-card">
          <span class="plan-badge">Facturación + Inventario</span>
          <h3 class="plan-name">Negocio</h3>
          <p class="plan-price">$4.99<span>/mes + impuestos</span></p>
          <p class="plan-price-alt">o $49.00/año + impuestos (ahorras 2 meses)</p>
          <p class="plan-audience">Comercios y tiendas que solo necesitan facturar y controlar stock.</p>
          <ul>
            <li>Facturación electrónica SRI: facturas, notas de crédito y débito, guías de remisión, retenciones y liquidaciones de compra</li>
            <li>Proformas, con conversión a factura en un clic</li>
            <li>Envío de tus comprobantes por email, WhatsApp o Telegram, sin límite de mensajes</li>
            <li>Contabilidad NIIF: plan de cuentas, asientos automáticos y estados financieros para la Superintendencia de Compañías</li>
            <li>Inventario: productos, bodegas, proveedores y movimientos de stock</li>
            <li>Reportes</li>
          </ul>
        </div>

        <div class="plan-card plan-dark plan-popular">
          <span class="plan-popular-tag">Más elegido</span>
          <span class="plan-badge">Negocio + Agenda</span>
          <h3 class="plan-name">Profesional</h3>
          <p class="plan-price">$9.99<span>/mes + impuestos</span></p>
          <p class="plan-price-alt">o $99.00/año + impuestos (ahorras 2 meses)</p>
          <p class="plan-audience">Para negocios que atienden con cita: abogados, arquitectos y consultores — y también <strong>centros de belleza y estética</strong>: barberías, salones de manicure, peluquerías y spas.</p>
          <ul>
            <li>Todo lo del plan Negocio</li>
            <li>Portal público de agendamiento para que tus clientes reserven solos</li>
            <li>Confirmación y recordatorios automáticos de cada cita</li>
            <li>Gestión de casos/expedientes, anticipos e hitos</li>
            <li>Equipo con roles (Staff): usuarios ilimitados</li>
          </ul>
        </div>

        <div class="plan-card">
          <span class="plan-badge">Agenda + Historia clínica</span>
          <h3 class="plan-name">Salud</h3>
          <p class="plan-price">$24.99<span>/mes + impuestos</span></p>
          <p class="plan-price-alt">o $249.00/año + impuestos (ahorras 2 meses)</p>
          <p class="plan-audience">Consultorios y clínicas.</p>
          <ul>
            <li>Todo lo del plan Profesional</li>
            <li>Historia clínica: antecedentes, diagnósticos (CIE-11), receta y exploración física por paciente</li>
            <li>Resumen de cada consulta enviado al paciente por email</li>
            <li>Manejo reforzado de datos sensibles de salud</li>
          </ul>
        </div>
      </div>

      <h3 class="compare-title">Comparar planes y funciones</h3>
      <div class="compare-table-wrap">
        <table class="compare-table">
          <thead>
            <tr>
              <th scope="col">Funciones</th>
              <th scope="col">Negocio</th>
              <th scope="col" class="col-highlight">Profesional</th>
              <th scope="col">Salud</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>Facturación electrónica SRI</td>
              <td>✓</td>
              <td class="col-highlight">✓</td>
              <td>✓</td>
            </tr>
            <tr>
              <td>Contabilidad NIIF y estados financieros</td>
              <td>✓</td>
              <td class="col-highlight">✓</td>
              <td>✓</td>
            </tr>
            <tr>
              <td>Inventario</td>
              <td>✓</td>
              <td class="col-highlight">✓</td>
              <td>✓</td>
            </tr>
            <tr>
              <td>Reportes</td>
              <td>✓</td>
              <td class="col-highlight">✓</td>
              <td>✓</td>
            </tr>
            <tr>
              <td>Mensajes de WhatsApp/Telegram ilimitados</td>
              <td>✓</td>
              <td class="col-highlight">✓</td>
              <td>✓</td>
            </tr>
            <tr>
              <td>Portal público de agendamiento</td>
              <td>—</td>
              <td class="col-highlight">✓</td>
              <td>✓</td>
            </tr>
            <tr>
              <td>Confirmación y recordatorios automáticos</td>
              <td>—</td>
              <td class="col-highlight">✓</td>
              <td>✓</td>
            </tr>
            <tr>
              <td>Casos/expedientes, anticipos e hitos</td>
              <td>—</td>
              <td class="col-highlight">✓</td>
              <td>✓</td>
            </tr>
            <tr>
              <td>Equipo con roles (Staff) ilimitado</td>
              <td>—</td>
              <td class="col-highlight">✓</td>
              <td>✓</td>
            </tr>
            <tr>
              <td>Historia clínica: antecedentes, CIE-11 y receta</td>
              <td>—</td>
              <td class="col-highlight">—</td>
              <td>✓</td>
            </tr>
            <tr>
              <td>Manejo reforzado de datos de salud</td>
              <td>—</td>
              <td class="col-highlight">—</td>
              <td>✓</td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>

    <section class="section">
      <h2>Complementos</h2>
      <p>Suma funciones extra sobre tu plan activo, según el rubro de tu negocio.</p>
      <p class="plans-tax-note"><strong>Los complementos no se contratan solos</strong> — necesitas tener un plan (Negocio, Profesional o Salud) activo para poder agregarlos.</p>
      <div class="plans-grid">
        <div class="plan-card">
          <span class="plan-badge">Complemento</span>
          <h3 class="plan-name">Tienda online</h3>
          <p class="plan-price">$4.99<span>/mes + impuestos</span></p>
          <p class="plan-audience">Vende tus productos en línea con carrito de compras.</p>
          <ul>
            <li>Tienda pública con carrito de compras, lista para compartir con tus clientes</li>
            <li>Facturación y asiento contable automáticos al confirmarse cada pago</li>
          </ul>
        </div>

        <div class="plan-card">
          <span class="plan-badge">Complemento</span>
          <h3 class="plan-name">Control de pedidos</h3>
          <p class="plan-price">$4.99<span>/mes + impuestos</span></p>
          <p class="plan-audience">Para imprentas, talleres de estampado, floristerías y fábricas artesanales.</p>
          <ul>
            <li>Recibe y gestiona pedidos de trabajo a medida, desde tu panel o desde un formulario público</li>
            <li>Plantilla de columnas configurable según lo que necesites registrar de cada pedido</li>
          </ul>
        </div>
      </div>
    </section>

    <section class="section">
      <div class="highlight">
        <span class="badge">Para contadores</span>
        <p class="plan-price">$0<span>/siempre</span></p>
        <h2>El panel administrativo es gratis, siempre</h2>
        <p>Si eres contador y llevas la contabilidad de varios negocios, Clichín no te cobra por administrar tus clientes desde el panel.</p>
        <ul>
          <li><strong>Una sola cuenta para todos tus clientes.</strong> Te registras una vez como contador y desde ahí creas y administras el perfil de cada empresa que llevas.</li>
          <li><strong>Cambio rápido entre empresas.</strong> Un selector en el panel te deja saltar de una empresa a otra sin cerrar sesión ni volver a autenticarte.</li>
          <li><strong>Cada empresa queda independiente.</strong> Su propia facturación electrónica SRI, su propio inventario, su propia agenda y sus propios clientes — tú solo administras el acceso.</li>
          <li><strong>Acceso administrativo sin costo.</strong> El uso del panel para gestionar a tus clientes como contador no tiene cargo.</li>
        </ul>
      </div>
    </section>

    <section class="section cta-banner">
      <div class="container">
        <h2>¿Listo para dejar de perseguir clientes por WhatsApp?</h2>
        <p>Crea tu cuenta gratis y prueba el agendamiento, la facturación y los cobros en minutos.</p>
        <a href="https://webapp.clichin.app" class="btn-cta">Crear cuenta gratis</a>
      </div>
    </section>

    <section class="section">
      <h2>Legal</h2>
      <p>
        <a href="https://www.mauloasan.com/privacy" target="_blank" rel="noopener">Política de privacidad</a>
        &nbsp;·&nbsp;
        <a href="https://www.mauloasan.com/terms" target="_blank" rel="noopener">Términos y condiciones</a>
        &nbsp;·&nbsp;
        <NuxtLink to="/eliminar-datos">Eliminación de datos</NuxtLink>
      </p>
    </section>
  </main>
</template>
