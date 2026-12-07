# Procedencia del código y versiones

## Integración de Home Assistant

- Versión de referencia: **Home Assistant Core 2026.11.3**.
- Repositorio original: https://github.com/home-assistant/core
- Ruta original: `homeassistant/components/airzone/`
- Etiqueta de origen: `2026.11.3`
- Commit de origen: `92da9f154079459b9e547126f9bd9fce726de16a`

El código de la integración se copió a `custom_components/airzone/`. Se conserva el dominio `airzone` y se han redirigido las importaciones de la biblioteca cliente al paquete privado incluido en este repositorio.

## Biblioteca cliente Airzone incluida

- Proyecto original: https://github.com/Noltari/aioairzone
- Versión: `1.0.5`
- Código de origen: https://github.com/Noltari/aioairzone/tree/1.0.5/aioairzone
- Espacio de nombres privado: `custom_components.airzone.vendor.aioairzone_frozen`
- Se conservan los módulos Python originales y sus importaciones relativas.
- Se conserva el marcador de tipado `py.typed`.
- La licencia Apache 2.0 original se incluye en `custom_components/airzone/vendor/aioairzone_frozen/LICENSE`.

La biblioteca incluida importa `aiohttp` y `packaging`. Estos paquetes los proporciona el entorno de ejecución de Home Assistant Core; no se instala una copia independiente para Airzone. La dependencia original de `aiohttp` queda satisfecha mediante el paquete compartido de Home Assistant. Home Assistant Core 2026.11.3 también incluye `packaging` en sus restricciones de paquetes.

Además, el archivo original `config_flow.py` de la integración utiliza `probatio` para validar los esquemas del flujo de configuración. Home Assistant Core 2026.11.3 proporciona también este paquete. Estas dependencias compartidas no están congeladas de forma privada por este proyecto.

## Licencias y atribuciones

El código de la integración procedente de Home Assistant Core se redistribuye bajo la licencia Apache 2.0; se conserva el archivo `LICENSE` en la raíz del repositorio.

El código fuente incluido de `aioairzone` conserva su licencia Apache 2.0 original y la atribución a su autor, Álvaro Fernández Rojas (Noltari). La licencia original se encuentra junto al código de la biblioteca.

Este repositorio es un proyecto independiente y no está afiliado ni respaldado por Home Assistant ni por Airzone.
