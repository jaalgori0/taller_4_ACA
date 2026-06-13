# Guía de Integración y Endpoints

Aprende a estructurar la petición HTTP POST para emitir un Documento Tributario Electrónico (DTE) utilizando los entornos de prueba (Sandbox) de InvoixAPI.

## Estructura del Objeto JSON (Payload)

Para emitir una factura, debes enviar una petición a `/api/v1/facturas` incluyendo los datos del cliente y el desglose de los ítems. Selecciona tu lenguaje de programación preferido para ver el ejemplo de implementación:

=== "JavaScript (Fetch API)"
    ```javascript
    const datosFactura = {
      customer_id: "CUST-9921",
      sales_order_id: 43659,
      items: [
        { product_id: 771, quantity: 2, unit_price: 15.50 }
      ],
      metodo_pago: "Tarjeta de Crédito"
    };

    fetch('[https://api.invoix.com/v1/facturas](https://api.invoix.com/v1/facturas)', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/center-json',
        'Authorization': 'Bearer TU_API_KEY'
      },
      body: JSON.stringify(datosFactura)
    })
    .then(res => res.json())
    .then(data => console.log('Factura emitida:', data.numero_control));
    ```

=== "Python (Requests)"
    ```python
    import requests

    url = "[https://api.invoix.com/v1/facturas](https://api.invoix.com/v1/facturas)"
    headers = {
        "Content-Type": "application/json",
        "Authorization": "Bearer TU_API_KEY"
    }
    
    payload = {
        "customer_id": "CUST-9921",
        "sales_order_id": 43659,
        "items": [
            {"product_id": 771, "quantity": 2, "unit_price": 15.50}
        ],
        "metodo_pago": "Tarjeta de Crédito"
    }

    response = requests.post(url, json=payload, headers=headers)
    print("Código de Autorización:", response.json().get("cae"))
    ```

    ---

## Solución de Problemas Frecuentes

En esta sección recopilamos los códigos de error más comunes al integrar la API y cómo resolverlos.

### Códigos de Respuesta Fiscal

| Código | Significado | Causa Probable | Solución |
| :--- | :--- | :--- | :--- |
| `API-401` | No Autorizado | API Key inválida o revocada. | Verifica tu Token Bearer en el panel de control. |
| `API-422` | Error de Valid. | Estructura JSON inválida o falta un campo obligatorio. | Revisa el esquema del payload en la sección superior. |
| `DTE-503` | Error de Firma | El certificado fiscal está caducado o corrupto. | Carga un nuevo certificado `.pfx` válido y vigente. |

!!! danger "Peligro: Modo Producción"
    Nunca utilices las credenciales de Sandbox (pruebas) en el entorno de producción (`api.invoix.com/v1/...`). Esto causará errores críticos y podría rechazar transacciones legales reales.

!!! tip "Consejo para Integraciones GIS"
    Si estás usando las coordenadas geográficas opcionales en el DTE, asegúrate de enviar el formato decimal estándar (ej: `-33.45` para latitud sur), no en formato de grados/minutos/segundos.

---