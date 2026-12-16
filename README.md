# Facturas MercadoLibre — lista manual (sin navegador)

Herramienta **personal y de uso interno** que lista compras de MercadoLibre y genera una **checklist HTML** para descargar las facturas manualmente.

No es una aplicación pública, no procesa pagos ni ventas y **no está afiliada a MercadoLibre**.

## Qué hace

- Consulta las órdenes del comprador mediante la **API oficial de MercadoLibre** con OAuth.
- Filtra por una terminación de tarjeta configurable usando un mapa local `card_id → terminación`.
- Genera un archivo HTML con:
  - link directo al **producto**;
  - checkbox **“Descargada”**;
  - checkbox **“Sin factura”** para reclamar comprobantes.
- Respeta los PDF que ya existen en carpetas locales, para no volver a listarlos.
- Opcionalmente sirve la lista por `http://127.0.0.1` para guardar los checks automáticamente en un JSON.
- **No descarga PDF automáticamente** y **no abre navegador** en su modo principal.

## Por qué existe

La API de MercadoLibre permite listar compras, montos, fechas y productos, pero:

- no devuelve URLs de facturas PDF;
- no expone los últimos 4 dígitos de la tarjeta;
- no indica si ya se emitió factura.

Por eso la herramienta se limita a armar una lista confiable de compras candidatas y deja la descarga y la verificación en manos del usuario.

## Stack

- Python 3.10+
- `requests`
- API oficial de MercadoLibre (`/orders/search`, `/items/{id}`, OAuth)
- HTML/CSS/JS embebido para la checklist

Estructura mínima:

```text
ml_facturas_api.py
config.example.json
requirements.txt
README_GITHUB.md
```

## Configuración (resumen)

Copiar `config.example.json` a `config.json` y completar:

```json
{
  "api": {
    "client_id": "APP_ID de la app creada en MercadoLibre Developers",
    "client_secret": "CLIENT_SECRET de esa app",
    "redirect_uri": "https://TU_DOMINIO_AQUI",
    "refresh_token": "",
    "user_id": ""
  },
  "filtro": {
    "tarjeta_terminacion": "0000",
    "tarjetas_conocidas": {}
  }
}
```

La app de MercadoLibre debe ser de origen **ML**, con permisos de **lectura** y **offline_access** para obtener `refresh_token`.

> Los archivos reales de configuración con credenciales se mantienen fuera del repositorio.

## Uso

Autorización única:

```bash
python ml_facturas_api.py --config config.json --autorizar
```

Corrida habitual:

```bash
python ml_facturas_api.py --config config.json --meses 3
```

Con guardado automático de los checks:

```bash
python ml_facturas_api.py --config config.json --meses 3 --servir-lista
```

En la primera corrida se genera un `tarjetas_conocidas.json` con los `card_id` detectados. Completando el campo `terminacion` con los dígitos correspondientes, las corridas siguientes filtran automáticamente.

## Salida

La herramienta genera:

- `LISTA_FACTURAS_API.html`
- `tarjetas_conocidas.json`
- `facturas_manual_estado.json`
- `reporte_facturas_api_YYYYMMDD_HHMMSS.json`
- `FACTURAS_PENDIENTES_GENERADO.txt`

## Privacidad y permisos

- Acceso de **sólo lectura** a órdenes e items de la propia cuenta.
- No se substraen ni almacenan datos de terceros.
- Las credenciales y tokens quedan en un archivo local ignorado por Git.
- No se realiza ninguna acción de compra, venta, pago ni devolución.

## Limitaciones

- Los links apuntan al producto; la factura se busca manualmente.
- La terminación de tarjeta se infiere del mapa `card_id → terminación`, porque la API no entrega `last_four_digits`.
- Los `card_id` sin identificar se muestran para revisión en lugar de descartarse.
- La interfaz de MercadoLibre puede cambiar; el código depende de los campos documentados de la API.

## Aviso

Este proyecto es de uso personal y no tiene relación oficial con MercadoLibre ni Mercado Pago.
