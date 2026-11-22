# Ejecutar las apps con Docker

Para iniciar el equipo en CPU usa el `compose.yaml` de la carpeta `Aplicacion/`. La [guía de Docker para el equipo](../DOCKER.md) indica qué carpeta abrir en el ZIP o en el clon y cómo cambiar el puerto.

El `compose.apps.yaml` de la raíz define cliente y equipo y monta el volumen escribible `cliente_runtime` en `/app/Aplicacion_Cliente/.runtime` para la base SQLite del cliente. También puedes seguir la [instalación manual](../../README.md#requisitos-e-instalación-manual). El build Docker y la prueba en Mac físico siguen pendientes de certificación.

[Manual](../../Documentacion/Usar_Walmart_Vision.md) · [Modelo y métricas](../../Documentacion/Modelo_V3_actual.md) · [Pruebas y empaquetado](../../Distribucion/README.md).
