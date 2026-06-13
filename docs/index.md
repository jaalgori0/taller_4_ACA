# Sistema de Facturación Electrónica (InvoixAPI)

Bienvenido a la documentación oficial de **InvoixAPI**, la solución empresarial centralizada para la emisión, validación y firma digital de Documentos Tributarios Electrónicos (DTE). 

Esta plataforma permite a los sistemas ERP y tiendas virtuales integrarse de manera automatizada con los entes reguladores de Hacienda, garantizando el cumplimiento legal y la seguridad en cada transacción fiscal.

## Estructura de la Documentación
Para una correcta integración del sistema en tu entorno de desarrollo, revisa las siguientes secciones:

* **Arquitectura de Datos:** Consulta las [Características del Sistema](caracteristicas.md) para entender el modelo de base de datos relacional y las tablas fiscales.
* **Guía de Integración:** Sigue los pasos de la [Guía de Uso](guia.md) para realizar tus primeras peticiones de prueba a nuestro entorno de Sandbox.

## Flujo General de Emisión
El siguiente esquema muestra el ciclo de vida de una factura electrónica, desde que el cliente realiza la compra hasta que el documento es firmado por la API y validado por la entidad tributaria:

![Flujo de emisión de factura electrónica](img/proyecto.png)