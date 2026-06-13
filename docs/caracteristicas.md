# Características y Modelo de Datos

InvoixAPI utiliza una arquitectura desacoplada y un modelo relacional estricto para asegurar que cada orden de venta cuente con un respaldo fiscal único y auditable.

## Estructura de Base de Datos (Módulo Facturación)

Para evitar redundancias, el sistema extiende el esquema estándar de ventas agregando una tabla especializada mediante una relación de **uno a uno (1:1)** con la cabecera del pedido original.

| Tabla Origen | Tabla Fiscal Destino | Relación | Campos Clave | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `SalesOrderHeader` | `FacturaElectronica` | 1 : 1 | `SalesOrderID` (PK/FK) | Vincula el pedido del sistema con el documento fiscal legal. |
| `SalesOrderDetail` | `DetalleImpuestos` | 1 : N | `DetailID` / `TaxCode` | Desglosa los impuestos aplicados (IVA, retenciones) por cada producto. |

## Políticas de Seguridad y Entorno

!!! note "Validación Asíncrona"
    El sistema procesa la estructura del JSON de manera asíncrona. Si el ente tributario experimenta intermitencias, InvoixAPI reintenta el envío automáticamente durante 24 horas usando una cola de mensajería segura.

!!! warning "Certificado de Firma Digital"
    Es obligatorio cargar el certificado criptográfico de la empresa en formato `.pfx` o `.p12` a través del panel de administración antes de realizar peticiones al entorno de producción. Nunca almacenes las contraseñas del certificado en texto plano dentro del código.