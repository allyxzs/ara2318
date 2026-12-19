# ARA 2318 — Guía de Barrios · Barrios

![Logo](assets/logo.svg)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

Introducción guiada, un paso a la vez.

## Qué hace

Un barrio conecta destinos cotidianos y vida social.

Marca destinos cotidianos en un croquis e identifica conexiones faltantes.

## Capturas y demostración

![Screenshot](assets/screen.png)

![Demo](assets/demo.gif)

Las capturas reales se generan en el [flujo de pruebas](https://github.com/allyxzs/ara2318/actions).

## Ejecutar localmente

Abre index.html en un navegador moderno. No requiere compilación, cuenta ni clave API.

## Privacidad y límites

Contenido educativo curado, no es un LLM ni mapa en vivo. Idioma y notas quedan en el navegador cuando se admite. Ilustrativo, no sustituye evaluación profesional de ingeniería, accesibilidad o planificación.

## Pruebas

```sh
pip install playwright pillow
python -m playwright install chromium
python test.py
```

ARA 23xx · allyxzs
