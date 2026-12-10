# Resolver problemas de la primera conexión a Vendooly

¿Te has registrado, pero ChatGPT o Claude todavía no te ofrece una respuesta útil? Identifica el paso que falla antes de repetir toda la configuración.

| Paso | Comprobación | Resultado esperado |
| --- | --- | --- |
| 1. Vendooly | Inicia sesión en tu propia organización. | Puedes abrir la aplicación. |
| 2. Seller / Vendor | Autoriza la relación Amazon y región correctas mediante OAuth oficial. | La conexión aparece en la aplicación. |
| 3. Amazon Ads | Autoriza Ads por separado si lo necesitas. | El perfil Ads correcto está disponible. |
| 4. Cliente de IA | Sigue la guía de [Claude](connect-claude.md) o [ChatGPT](connect-chatgpt.md). | El conector remoto está autorizado. |
| 5. Primera lectura | Selecciona vendedor y marketplace y formula una pregunta concreta. | Los datos corresponden al outpost y periodo elegidos. |

Endpoint: `https://mcp.vendooly.com/mcp`. La disponibilidad de conectores personalizados depende del plan y configuración del cliente de IA.

## Prompt de diagnóstico (solo lectura)

> Comprueba únicamente la conexión Vendooly. Indica si puedes descubrir herramientas y listar mis cuentas Seller y marketplaces autorizados. Si falla un paso, distingue autenticación, permisos/plan, datos Amazon no disponibles y error de servicio. No repitas intentos en bucle ni solicites contraseñas, tokens o claves API. No cambies nada en Amazon. Pídeme que seleccione el outpost antes de leer datos operativos.

El descubrimiento público de herramientas y un ping correcto no demuestran acceso a los datos del vendedor.

- Conector ausente: comprueba que el cliente admite MCP remoto con OAuth.
- Autorización denegada: verifica la organización y permisos del administrador de Amazon.
- Seller funciona pero Ads no: comprueba OAuth de Ads por separado y el perfil correspondiente.
- Historial ausente: verifica fuente, fechas y sincronización; la falta de datos no equivale a cero.
- Prueba o suscripción: consulta el estado de facturación y [precios actuales](https://vendooly.com/pricing.html); no presupongas extensiones ni gratuidad permanente.

## Soporte

Escribe a hello@vendooly.com indicando cliente de IA, hora y zona horaria, paso, error no sensible, región/marketplace y si funciona la misma lectura en la aplicación. Oculta credenciales, tokens, códigos OAuth y datos de clientes.

Continúa con la [guía de la primera semana](first-week.es.md) para elegir un flujo repetible. Esta guía no es una prueba en vivo ni garantiza la disponibilidad de herramientas.
