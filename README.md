# Airzone: integración congelada

Integración personalizada de Home Assistant basada en la integración oficial Airzone incluida en Home Assistant Core **2026.11.3**.

> **Versión candidata: no instalar todavía en el Home Assistant de producción.**
>
> Esta versión está preparada para realizar pruebas controladas con un Airzone WebServer con firmware 4.23 y Local API 1.80. Todavía no se ha validado en ese equipo ni se ha probado con versiones posteriores de Home Assistant Core.

## Componentes congelados

- Dominio de la integración: `airzone`. Se mantiene sin cambios.
- Código de la integración: copia de Home Assistant Core 2026.11.3.
- Biblioteca cliente Airzone: código fuente de `aioairzone 1.0.5`, incluido dentro del repositorio en el espacio privado `custom_components.airzone.vendor.aioairzone_frozen`.
- El paquete global de Python `aioairzone` no se declara en `requirements` y la integración no lo importa.
- Dependencias compartidas: Home Assistant proporciona y gestiona `aiohttp`, `packaging` y `probatio`.
- Esta integración no modifica el firmware del WebServer ni la versión de su API local.

## Motivo de incluir aioairzone dentro de la integración

Las futuras versiones de Home Assistant Core pueden requerir una versión global de `aioairzone` distinta de la 1.0.5. Para evitar que esa actualización sustituya la biblioteca utilizada por esta integración, se incluye el código de la versión 1.0.5 bajo un espacio de nombres Python privado.

Los módulos de la integración importan esa copia privada. De esta forma, una actualización de la dependencia global de Home Assistant no cambia el código de cliente Airzone utilizado aquí.

La biblioteca privada sigue utilizando paquetes compartidos que administra Home Assistant, entre ellos `aiohttp` y `packaging`. El flujo de configuración de la integración también utiliza `probatio`. Si Home Assistant cambia estas dependencias compartidas o sus interfaces internas, podría ser necesario comprobar o adaptar la compatibilidad.

## Estado de instalación

**No instalar todavía en el servidor principal.**

Antes de sustituir la integración oficial:

1. Crear una copia de seguridad completa de Home Assistant.
2. Probar esta integración en una instalación independiente.
3. Verificar que la entrada de configuración existente se conserva.
4. Comprobar que no aparecen entidades duplicadas y que se mantienen los `entity_id`.
5. Verificar sensores, controles de climatización, selectores e interruptores.
6. Probar una actualización de Home Assistant Core en la instalación de pruebas.

La integración personalizada conserva deliberadamente el dominio `airzone` para sustituir a la integración incorporada. La sustitución todavía no se ha probado en una instalación real.

## Conectividad y firmware

La comunicación está diseñada para continuar utilizando la API local del WebServer Airzone. Este proyecto no añade comunicación cloud, MQTT ni servicios externos para controlar el equipo. Tampoco requiere actualizar el firmware del WebServer.

## Identidad visual

El icono de la integración se encuentra en `custom_components/airzone/brand/icon.png`, siguiendo la estructura de marca de las integraciones personalizadas de Home Assistant.

## Código de origen y licencias

La procedencia de la integración y de la biblioteca cliente se documenta en [UPSTREAM.md](UPSTREAM.md). La copia de `aioairzone` conserva su licencia Apache 2.0 original en el directorio de la biblioteca.

Consulta [LICENCIA.md](LICENCIA.md) para ver un resumen en español de las licencias y atribuciones.
