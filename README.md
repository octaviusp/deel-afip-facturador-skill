# DEEL AFIP Facturador Skill

Skill reutilizable para agentes de IA que automatizan la emisión de Factura de Exportación E en AFIP/ARCA Comprobantes en Línea para Deel u otros clientes del exterior.

La idea es que el agente use navegador/Chrome DevTools, no un script rígido, porque AFIP cambia selectores, validaciones y estados de sesión con frecuencia. La skill documenta un flujo rápido, verificable y adaptable:

1. Login en AFIP/ARCA con credenciales provistas por el usuario o variables locales privadas.
2. Entrada a Comprobantes en Línea / RCEL.
3. Chequeo anti-duplicado.
4. Carga de punto de venta, tipo Factura de Exportación E, concepto Servicios.
5. Carga de receptor extranjero.
6. Carga de ítem y monto.
7. Verificación completa del resumen.
8. Emisión sólo después de verificar.
9. Descarga/archivo del PDF.

## Qué incluye

- `skills/deel-facturador-afip/SKILL.md`: skill principal para pegar o instalar en cualquier agente compatible.
- `templates/.env.example`: variables locales sugeridas. No contiene secretos.
- `docs/agent-notes.md`: notas de operación y seguridad.

## Qué NO incluye

- No incluye CUIT, clave fiscal, cookies, tokens ni datos privados.
- No incluye facturas reales ni PDFs.
- No incluye automatización determinística full-script por defecto. Para AFIP conviene mantener el agente flexible con DevTools/browser automation.

## Instalación rápida en Hermes Agent

Copiar la carpeta de skill:

```bash
mkdir -p ~/.hermes/skills/productivity/deel-facturador-afip
cp skills/deel-facturador-afip/SKILL.md ~/.hermes/skills/productivity/deel-facturador-afip/SKILL.md
```

Configurar variables locales privadas:

```bash
cp templates/.env.example ~/.hermes/afip-facturador.env
chmod 600 ~/.hermes/afip-facturador.env
$EDITOR ~/.hermes/afip-facturador.env
```

Importante: no commitear `.env` ni credenciales.

## Uso esperado

Ejemplo de pedido al agente:

```text
/facturar 3185500
```

El agente debería:

- abrir AFIP/ARCA,
- usar las variables privadas locales o pedir login si faltan,
- verificar duplicados,
- completar la factura,
- pedir confirmación si encuentra diferencias o si AFIP bloquea una fecha,
- emitir,
- verificar por Consultas,
- mover el PDF a la carpeta configurada.

## Licencia

MIT
