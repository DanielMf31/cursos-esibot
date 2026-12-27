# Cursos ESIBot

Los cursos abiertos y gratuitos de **ESIBot, Asociación de Robótica y Telemática** (Universidad de Sevilla), mantenidos
por el Departamento de Programación. Cada curso tiene **teoría por módulos** y **ejercicios resueltos**: para cada
ejercicio, el enunciado, la explicación de por qué se hace así y el código listo para copiar.

**Léelos en: <https://esibot-cursos.monters.org>**

| Curso | Para quién | Empezar |
|:--|:--|:--|
| **Curso de C** | Desde cero. Entender qué hay en memoria y qué pasa al compilar antes que la sintaxis | [Curso de C](https://esibot-cursos.monters.org/Curso_C/00_README) |
| **Curso de Python** | Tras C, o desde cero: de lo básico a clases y archivos, con puente a algoritmos | [Curso de Python](https://esibot-cursos.monters.org/Curso_Python/00_README) |
| **Curso de Arduino** | Electrónica y programación: sensores, actuadores y el ciclo leer, decidir, actuar. Se puede simular sin placa | [Curso de Arduino](https://esibot-cursos.monters.org/Curso_Arduino/00_README) |

## Cómo usarlo

**Para aprender (alumnos):**
1. **La teoría y los ejercicios explicados**, en la web: navegación, buscador y grafo de conceptos.
2. **Para programar**, el repositorio de ejercicios de cada curso (`curso-c`, `curso-python`…): se clona, se ejecuta
   `./setup.sh` y se trabaja en `mi-trabajo/`, que nunca se pisa al actualizar.
3. **Sin conexión**: clona este repositorio y abre `content/` como bóveda en [Obsidian](https://obsidian.md).

**Para dar clase (mentores):** cada curso empieza por su `00_README`, que incluye la guía para impartirlo. La teoría
de cada módulo está en `modelo/` y los ejercicios en `practica/`.

## De dónde sale el contenido

Este repositorio **no se edita a mano** (salvo la portada y la página de entrada de cada curso). La fuente de cada
curso es **su propio repositorio** (`curso-c`, `curso-python`, `curso-arduino`):

```mermaid
flowchart LR
    A["Repositorio del curso<br/>(curso-c, curso-python…)"] -->|espejo| B["Bóveda de documentación"]
    B -->|make sync| C["content/ de este repo"]
    C -->|push a main| D["GitHub Actions:<br/>guardián anti-fugas + Quartz"]
    D --> E["Cloudflare Pages<br/>esibot-cursos.monters.org"]
```

- **Para corregir un error o mejorar un ejercicio**, se cambia en el repositorio del curso y se vuelve a sincronizar.
- **`tools/check-leaks.py`** frena la publicación si `content/` tiene datos personales, claves, referencias a notas
  privadas o enlaces rotos.
- Lo que hay en `content/private/` no se publica (Quartz lo ignora).

## Estructura

```
content/
├── index.md                   portada de la web
├── Curso_C/                   00_README (índice y guía) · modelo/ (teoría) · practica/ (ejercicios)
├── Curso_Python/              igual
├── Curso_Arduino/             igual
└── private/                   no se publica
tools/
├── check-leaks.py             guardián anti-fugas (corre antes de cada publicación)
└── gen_course_exercises.py    genera las notas de ejercicios desde el repositorio del curso
quartz.config.ts               título, dominio y opciones de la web
.github/workflows/             publicación en Cloudflare Pages
docs/                          documentación técnica del proyecto
```

## Trabajar en local

```bash
make setup      # instala dependencias (Node 22)
make run        # sirve la web en local con recarga
make sync       # trae el contenido desde la bóveda (solo en el portátil del mantenedor)
make verify     # la definición de terminado: formato, tipos, pruebas y build
```

## Contribuir

Se aceptan correcciones y mejoras: abre una incidencia o un cambio en el repositorio del curso correspondiente. Cómo
se proponen, se revisan y se aceptan los cambios está en la guía de trabajo del Departamento de Programación de
ESIBot.

## Licencia

Contenido bajo [CC BY 4.0](LICENSE): se puede compartir y adaptar citando la fuente. El código de los ejemplos es de
uso libre.
