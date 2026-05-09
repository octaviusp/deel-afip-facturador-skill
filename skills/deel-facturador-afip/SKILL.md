---
name: deel-facturador-afip
description: "Use when automating AFIP/ARCA Comprobantes en Línea export invoices (Factura de Exportación E) for Deel or another foreign client; browser/DevTools workflow with duplicate checks, summary verification, and PDF archiving."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [afip, arca, argentina, factura, exportacion, browser-automation]
    related_skills: []
---

# DEEL Facturador AFIP — Factura de Exportación E

## Overview

This skill helps an AI agent generate AFIP/ARCA `Comprobantes en Línea` export invoices (`Factura de Exportación E`) quickly and safely through browser automation.

It is intentionally browser/DevTools-first rather than a fully deterministic script. AFIP pages often rely on session state, server-rendered forms, legacy JavaScript, dynamic select options, and confirmation dialogs. A flexible agent can inspect the DOM, adapt selectors, verify the summary, and avoid dangerous duplicate emissions.

Never publish or commit passwords, session cookies, `SESSION_TOKEN`, `SESSION_SIGN`, `JSESSIONID`, private CUIT data, real invoices, or PDFs.

## When to Use

Use when the user wants to generate a recurring export invoice such as:

- `/facturar 3185500`
- `create an AFIP export invoice for Deel for ARS 1,234,567.89`
- `generate Factura de Exportación E for services`

Do not use for tax/legal advice, local invoice types A/B/C, credit notes, or changing fiscal registrations unless the user explicitly adapts the defaults.

## Required Local Configuration

Use local environment variables or a private password manager. Recommended file:

```bash
~/.hermes/afip-facturador.env
```

Minimum variables:

```bash
AFIP_CUIT="..."
AFIP_PASSWORD="..."
AFIP_REPRESENTED_NAME="..."
AFIP_PDF_DIR="$HOME/Documents/afip-facturas"

AFIP_POINT_OF_SALE_VALUE="2"
AFIP_POINT_OF_SALE_LABEL="00002 - address label here"
AFIP_INVOICE_TYPE_CONSULTAS_VALUE="19"
AFIP_INVOICE_TYPE_LABEL="Factura de Exportación E"
AFIP_CONCEPTO_VALUE="2"
AFIP_ACTIVIDAD_VALUE="620100"

AFIP_RECEIVER_COUNTRY_VALUE="212"
AFIP_RECEIVER_COUNTRY_LABEL="ESTADOS UNIDOS"
AFIP_RECEIVER_DOC="..."
AFIP_RECEIVER_TAX_ID="..."
AFIP_RECEIVER_NAME="Deel Inc."
AFIP_RECEIVER_ADDRESS="..."
AFIP_PAYMENT_DESCRIPTION="otros"

AFIP_ITEM_CODE="0001"
AFIP_ITEM_DESCRIPTION="Servicios de software"
AFIP_ITEM_UNIT_VALUE="7"
```

Do not put this env file in git. Keep it chmod 600.

## Amount Parsing

Accept Argentine and machine numeric formats:

- `366.343,29` -> `366343.29`
- `366343,29` -> `366343.29`
- `366343.29` -> `366343.29`
- `1.234.567,89` -> `1234567.89`

Use dot decimal in AFIP raw DOM fields. AFIP usually renders Argentine formatting in the summary.

```python
def parse_ars(raw: str) -> str:
    s = raw.strip().replace('$', '').replace('ARS', '').replace('ars', '').strip()
    if ',' in s:
        s = s.replace('.', '').replace(',', '.')
    return f'{float(s):.2f}'
```

## High-Level Runbook

1. Load private env/config.
2. Open `https://auth.afip.gob.ar/contribuyente_/login.xhtml` or the authenticated RCEL URL.
3. Login with current user-approved credential source.
4. Enter `Comprobantes en línea`.
5. Select represented taxpayer/company if prompted.
6. Before issuing, run duplicate check in `Consultas`.
7. If no duplicate, start `Generar Comprobantes`.
8. Fill PV/type, emission data, receiver data, and operation item.
9. Verify summary text and totals.
10. Generate only after verification.
11. Verify final row in `Consultas` and capture invoice number + CAE.
12. Download/move PDF into `AFIP_PDF_DIR`.

## Duplicate Check

Always check duplicates before issuing.

UI path:

1. RCEL menu -> `Consultas`.
2. Fecha Desde/Hasta: intended date, usually today.
3. Tipo: `Factura de Exportación E` (often value `19` in Consultas).
4. Punto de Venta: configured PV.
5. Tipo Documento: usually `CUIT` for CUIT País.
6. Nro Documento: configured receiver document.
7. Click `Buscar`.
8. Stop if a result row matches the same date, receiver, invoice type, PV, and amount.

Never retry generation after an ambiguous failure until `Consultas` confirms whether an invoice was already created.

## Browser / DevTools Helpers

Inspect current page controls:

```js
[...document.querySelectorAll('input,select,textarea,button,a')].map((e, i) => ({
  i,
  tag: e.tagName,
  id: e.id,
  name: e.name,
  type: e.type,
  value: e.value,
  text: (e.innerText || e.value || e.title || '').trim().slice(0, 120),
  onclick: e.getAttribute('onclick'),
  href: e.href || '',
  selected: e.tagName === 'SELECT' ? [...e.options].find(o => o.selected)?.text : undefined
}))
```

Generic setter:

```js
const set = (sel, val) => {
  const el = document.querySelector(sel);
  if (!el) throw new Error('Missing ' + sel);
  el.value = val;
  el.dispatchEvent(new Event('input', { bubbles: true }));
  el.dispatchEvent(new Event('keyup', { bubbles: true }));
  el.dispatchEvent(new Event('change', { bubbles: true }));
  return el.value;
};
```

## Page 1 — Punto de Venta and Type

On `Puntos de Ventas y Tipos de Comprobantes habilitados para impresión`:

```js
const s = document.querySelector('#puntodeventa');
s.value = AFIP_POINT_OF_SALE_VALUE;
s.selectedIndex = [...s.options].findIndex(o => o.value === AFIP_POINT_OF_SALE_VALUE);
s.dispatchEvent(new Event('change', { bubbles: true }));
if (typeof actualizarDescripcionPVConDelay === 'function') actualizarDescripcionPVConDelay(s.selectedIndex);
if (typeof ajaxFunction === 'function') ajaxFunction();
```

Wait for invoice type options to populate. In some AFIP pages the type select is `#universocomprobante` and values are “universe” values, not the same as the Consultas code `19`. Select by label when possible.

```js
const tipo = document.querySelector('#universocomprobante') || document.querySelector('#tipocomprobante') || document.querySelector('select[name*=tipo], select[name*=comprobante]');
if (tipo) {
  const opt = [...tipo.options].find(o => /Factura de Exportaci[oó]n E/i.test(o.text));
  if (opt) tipo.value = opt.value;
  tipo.dispatchEvent(new Event('change', { bubbles: true }));
}
```

Continue.

## Paso 1 — Datos de Emisión

Set:

- Idioma: Español
- Fecha comprobante: intended date, usually today
- Concepto: Servicios
- Moneda Extranjera: unchecked unless explicitly needed
- Fecha de Pago: intended date/today
- Actividad: configured activity

```js
set('#idconcepto', AFIP_CONCEPTO_VALUE);
set('#actiAsociadaId', AFIP_ACTIVIDAD_VALUE);
const moneda = document.querySelector('#monedaextranjera, #monedaExtranjera, input[name*=moneda]');
if (moneda && moneda.type === 'checkbox') {
  moneda.checked = false;
  moneda.dispatchEvent(new Event('change', { bubbles: true }));
}
```

If AFIP rejects a backdate because later invoices exist, stop and ask the user whether to use today's date. Do not silently change dates.

## Paso 2 — Datos del Receptor

Example fields:

```js
const vals = {
  '#destino': AFIP_RECEIVER_COUNTRY_VALUE,
  '#nrodocreceptor': AFIP_RECEIVER_DOC,
  '#nrodocextranjeroreceptor': AFIP_RECEIVER_TAX_ID,
  '#razonsocialreceptor': AFIP_RECEIVER_NAME,
  '#domicilioreceptor': AFIP_RECEIVER_ADDRESS,
  '#descripcionformadepago': AFIP_PAYMENT_DESCRIPTION
};
for (const [sel, val] of Object.entries(vals)) set(sel, val);
```

If the visible Continue button fails, inspect page functions. A commonly observed function is:

```js
if (typeof validarCampos === 'function') validarCampos();
```

## Paso 3 — Datos de Operación

Fill one service item:

```js
const amount = PARSED_AMOUNT_DOT_DECIMAL;
set('#detalle_codigo_articulo1', AFIP_ITEM_CODE);
set('#detalle_descripcion1', AFIP_ITEM_DESCRIPTION);
set('#detalle_cantidad1', '1');
set('#detalle_medida1', AFIP_ITEM_UNIT_VALUE);
set('#detalle_precio1', amount);
if (typeof calcularSubtotalDetalle === 'function') calcularSubtotalDetalle(1);
if (typeof calcularImporteTotal === 'function') calcularImporteTotal();
({
  subtotal: document.querySelector('#detalle_subtotal21')?.value,
  total: document.querySelector('#imptotal')?.value
});
```

Verify subtotal and total equal the requested amount.

## Paso 4 — Summary Verification

Before final generation, inspect rendered text:

```js
const t = document.body.innerText;
const checks = {
  facturaE: /Factura de Exportaci[oó]n E/i.test(t),
  pv: t.includes(AFIP_POINT_OF_SALE_VALUE.padStart(5, '0')),
  services: /Servicios/i.test(t),
  receiverDoc: t.includes(AFIP_RECEIVER_DOC),
  receiverName: t.includes(AFIP_RECEIVER_NAME),
  item: t.includes(AFIP_ITEM_DESCRIPTION),
  amount: t.includes(EXPECTED_AMOUNT_DISPLAY)
};
({ checks, all: Object.values(checks).every(Boolean), text: t.slice(0, 4000) });
```

Do not generate if any critical field differs.

## Final Generation

Preferred: click the visible `Confirmar Datos...` button and accept any real confirmation dialog.

If the UI click is stuck and the summary was verified, inspect buttons/functions. A commonly observed final submit is:

```js
if (typeof generarComprobante === 'function') generarComprobante();
```

After generation, expect `Comprobante Generado`.

## Verification and PDF Archiving

Verify through `Consultas` after generation. Capture:

- Fecha emisión
- Tipo
- Nro comprobante
- Receiver doc
- CAE
- Importe total
- Internal idComprobante if visible in button onclicks

Open/download the PDF via visible `Ver` / `Imprimir` or direct URL if id is known:

```text
https://fe.afip.gob.ar/rcel/jsp/imprimirComprobante.do?c=<idComprobante>
```

Browser may report `net::ERR_ABORTED` for PDF downloads; search Downloads and move the file:

```python
from pathlib import Path
import shutil, os
pdf_dir = Path(os.environ.get('AFIP_PDF_DIR', str(Path.home() / 'Documents' / 'afip-facturas')))
pdf_dir.mkdir(parents=True, exist_ok=True)
invoice_number = '00000000'
for p in sorted((Path.home() / 'Downloads').glob(f'*{invoice_number}*.pdf'), key=lambda x: x.stat().st_mtime, reverse=True):
    dest = pdf_dir / p.name
    shutil.move(str(p), str(dest))
    print(dest)
    break
```

## Common Pitfalls

1. Do not skip duplicate check.
2. Do not publish credentials, cookies, tokens, real PDFs, or private CUIT/client data.
3. Do not silently change dates if AFIP blocks backdating.
4. Do not use comma decimals in raw price fields.
5. Do not assume a failed click means no invoice; verify in `Consultas`.
6. Do not generate if Paso 4 summary checks fail.
7. Prefer flexible browser automation over a fully deterministic script unless the target AFIP account/page is stable and heavily tested.

## Verification Checklist

- [ ] Private env loaded locally, no secrets in repo
- [ ] Login/session valid
- [ ] Duplicate check done
- [ ] PV/type/concept/activity verified
- [ ] Receiver fields verified
- [ ] Item subtotal and total verified
- [ ] Paso 4 summary verified
- [ ] Final generation observed
- [ ] Consultas row verified and CAE captured
- [ ] PDF archived to configured folder
