# 🧵 ARA 3129 · Guardián de los Procesos · Colas

![ARA 3129](docs/banner.svg)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

El trabajo espera su turno, para que nada se pierda en la prisa.

## Qué hace
Una cola es una línea de espera para tareas: quien produce añade trabajos y quien ejecuta los retira uno por uno. Suaviza los picos, protege sistemas frágiles y deja claro qué sigue pendiente. Casi toda automatización confiable tiene una cola escondida en algún lugar.

Datos con buscador, cuestionario con puntos guardados, favoritos, notas y un desafío interactivo (Simulador de cola). Interfaz completa en inglés, portugués y español, con preferencia de idioma guardada. Todo vive solo en tu navegador (localStorage).

## Cómo usarlo
Abre `index.html` en cualquier navegador. Sin build, sin cuenta, sin servidor. Repositorio: https://github.com/allyxzs/ara3129

## Pruebas
`node tests/run.mjs`

## Límites honestos
Un conjunto pequeño y curado de datos para aprender y jugar, no una referencia completa. La herramienta interactiva es una simulación local en tu navegador: no se conecta a servicios, cuentas ni credenciales reales y no automatiza nada fuera de esta página. Puntos, favoritos y notas viven solo en este navegador y desaparecen si se borran los datos del sitio. CI y GitHub Pages no se afirman como activos. Si `.github/workflows/` está presente en este repositorio, comprueba su estado en la pestaña Actions; si está ausente, esa ruta de publicación fue rechazada por la integración de GitHub y sigue pendiente. Este README no afirma una página en vivo.

MIT · ARA 31xx · Centro de la familia: https://github.com/allyxzs/ara3199
