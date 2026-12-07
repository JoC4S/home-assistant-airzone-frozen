# Procedencia del código y versiones

## Integración de Home Assistant

- Versión de referencia: **Home Assistant Core 2026.11.3**.
- Repositorio original: https://github.com/home-assistant/core
- Ruta original: `homeassistant/components/airzone/`
- Etiqueta de origen: `2026.11.3`
- Commit de origen: `92da9f154079459b9e547126f9bd9fce726de16a`
- Requisito de biblioteca en el manifiesto de esta rama: `aioairzone==1.0.5`.

El código de la integración se copió a `custom_components/airzone/` conservando el dominio original `airzone`.

## Biblioteca cliente Python

- Proyecto original: https://github.com/Noltari/aioairzone
- Versión: `1.0.5`
- Publicación: https://github.com/Noltari/aioairzone/releases/tag/1.0.5
- Requisito declarado por la integración de esta rama: `aioairzone==1.0.5`.
- Dependencia de ejecución declarada por aioairzone 1.0.5: `aiohttp`.

En esta rama, la biblioteca se instala como una dependencia Python fijada en el manifiesto; sus módulos fuente no están copiados dentro de la integración. Esta arquitectura inicial presentó un conflicto de requisitos al validar frente a versiones posteriores de Home Assistant Core.

La alternativa con una copia privada de la biblioteca se encuentra en la rama [candidate-ha-2026.11.3](https://github.com/JoC4S/home-assistant-airzone-frozen/tree/candidate-ha-2026.11.3). En esa rama se conserva el código de `aioairzone 1.0.5` en un espacio de nombres privado para evitar que la dependencia global de Home Assistant lo sustituya.

## Licencias y atribuciones

El código de la integración procedente de Home Assistant Core se redistribuye bajo Apache License 2.0; el texto legal original se conserva en el archivo [LICENSE](LICENSE).

Debe conservarse la atribución al proyecto Home Assistant y al autor de la biblioteca Airzone. La biblioteca cliente es un proyecto de Álvaro Fernández Rojas (Noltari).

Este repositorio es un proyecto independiente y no está afiliado ni respaldado por Home Assistant ni por Airzone.
