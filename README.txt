BEMBOS OPERACIONES WEB - HTML, CSS Y JAVASCRIPT

CONTENIDO
- index.html: estructura de la aplicación
- styles.css: diseño adaptable a móvil y PC
- app.js: pedidos, estados, pausa, respaldo, recuperación, bitácora y CSV
- assets/logo.png: logo incluido en el código original

PRUEBA LOCAL
1. Extrae el ZIP.
2. Abre index.html con Chrome, Edge o Firefox.
3. Registra un pedido con el canal operativo: quedará Integrado.
4. Pulsa Pausar canal digital y registra otro pedido: quedará En cola.
5. Pulsa Preparar respaldo y luego Reanudar y procesar cola: pasará a Recuperado.
6. Usa Exportar CSV para descargar el registro.

DESPLIEGUE PAAS
Es un sitio estático, por lo que no requiere Python, Java, servidor ni base de datos.
Puedes publicarlo en Azure Static Web Apps o Azure Storage Static Website. Para App Service, selecciona publicación Código y despliega los archivos estáticos; necesitarás configurar un servidor web para servirlos.

NOTA
Los datos se guardan en localStorage del navegador y solo están disponibles en ese navegador/dispositivo. No hay backend multiusuario, sincronización entre dispositivos ni conexión a sistemas reales. Para un sistema real se debe añadir API y base de datos central.
