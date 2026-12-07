# Airzone: integración congelada

Integración personalizada de Home Assistant basada en la integración oficial Airzone incluida en Home Assistant Core **2026.11.3**.

> **Versión candidata: no instalar todavía en el Home Assistant de producción.**
>
> Esta rama contiene la primera copia de la integración oficial y está destinada a documentar el estado inicial del proyecto. Todavía no se ha validado en un Airzone WebServer real ni en versiones posteriores de Home Assistant Core.

## Componentes

- Dominio de la integración: `airzone`. Se mantiene el dominio original.
- Código de la integración: copia de Home Assistant Core 2026.11.3.
- Biblioteca cliente: `aioairzone==1.0.5`, fijada en el manifiesto de esta rama como dependencia Python.
- Dependencia HTTP: `aiohttp`, administrada por el entorno compartido de Home Assistant.
- Firmware del WebServer y versión de su API local: no se modifican.

## Estado de congelación de esta rama

En esta rama, el código de la integración está basado en la versión oficial de Home Assistant Core 2026.11.3 y el manifiesto fija `aioairzone==1.0.5`.

La biblioteca `aioairzone` todavía no está incluida como código privado dentro de esta rama. Por tanto, esta primera versión depende de la resolución de paquetes Python de Home Assistant. La validación posterior detectó un conflicto con la versión de `aioairzone` requerida por versiones más recientes de Home Assistant.

La solución de aislamiento mediante una copia privada de `aioairzone 1.0.5` se está desarrollando en la rama [candidate-ha-2026.11.3](https://github.com/JoC4S/home-assistant-airzone-frozen/tree/candidate-ha-2026.11.3). Esa rama elimina la dependencia global y redirige las importaciones a un espacio de nombres privado.

## Estado de instalación

**No instalar esta rama en el servidor principal.**

La integración personalizada conserva deliberadamente el dominio `airzone`, que coincide con la integración incorporada de Home Assistant. Antes de sustituir la integración oficial es necesario probar en una instalación restaurable que:

1. La entrada de configuración existente se conserva.
2. No aparecen entidades duplicadas.
3. Se mantienen los `entity_id` utilizados por automatizaciones y dashboards.
4. Funcionan los sensores y controles de climatización.
5. Se puede actualizar Home Assistant Core sin sustituir el cliente Airzone congelado.

## Conectividad y firmware

El proyecto está diseñado para comunicarse con el WebServer Airzone mediante su API local. No pretende introducir servicios cloud ni MQTT, y no requiere actualizar el firmware del WebServer.

## Código de origen y licencias

La procedencia del código se documenta en [UPSTREAM.md](UPSTREAM.md). El código de la integración se distribuye bajo Apache License 2.0; se conserva el archivo [LICENSE](LICENSE).

Esta es una copia comunitaria independiente. No está afiliada ni respaldada por Home Assistant ni por Airzone.
