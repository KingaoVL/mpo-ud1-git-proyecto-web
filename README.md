# Mi Proyecto Web — Tarea 1: Control de versiones con Git y GitHub

Proyecto web básico desarrollado únicamente con HTML para la **Tarea 1 del Módulo Profesional Optativo (ASIR)**. Su objetivo es poner en práctica el flujo de trabajo con Git y GitHub: inicialización de repositorios, exclusión de archivos con `.gitignore`, desarrollo por ramas, integración mediante Pull Requests con *merge commit* y documentación en Markdown.

## Índice
- [Instalación](#instalación)
- [Estructura](#estructura)
- [Mejoras](#mejoras)
- [Control de versiones](#control-de-versiones)

## Instalación

1. Clona el repositorio en tu equipo:
   ```bash
   git clone https://github.com/KingaoVL/mpo-ud1-git-proyecto-web.git
   ```
2. Entra en la carpeta del proyecto:
   ```bash
   cd mpo-ud1-git-proyecto-web
   ```
3. Abre el archivo `index.html` directamente con cualquier navegador web (doble clic sobre el archivo o desde el menú *Abrir archivo* del navegador).

## Estructura

```text
mpo-ud1-git-proyecto-web/
├── .gitignore      # Excluye la carpeta local .vscode/ del seguimiento de Git
├── index.html      # Página web principal en HTML5 con las mejoras implementadas
└── README.md       # Documentación del proyecto en formato Markdown
```

> La carpeta `.vscode/` existe únicamente en el entorno local para verificar las reglas de `.gitignore` y no se publica en GitHub.

## Mejoras

Las dos mejoras se desarrollaron de forma secuencial en ramas independientes creadas desde `main` actualizada y se integraron mediante Pull Requests con **Create a merge commit**:

1. **Menú de navegación (`feature/menu`):** se añadió un elemento `<nav>` en la cabecera con dos enlaces internos funcionales (`#proyecto` y `#tabla-info`) que dirigen a sus respectivas secciones dentro de `index.html`.
2. **Tabla de información (`feature/tabla`):** se incorporó una tabla HTML (`<table>`) con cabecera (`<thead>`) y cinco filas de datos (`<tbody>`) que resumen los comandos principales de Git utilizados en la práctica.

## Control de versiones

- **¿Para qué sirve Git?** Git es un sistema de control de versiones distribuido que permite guardar un historial completo de los cambios de un proyecto. Gracias a ello se puede saber qué se modificó, cuándo y por qué, recuperar versiones anteriores si algo falla y trabajar de forma ordenada sin ir creando copias manuales de archivos.
- **Diferencia entre Git y GitHub:** Git es la herramienta que funciona en local en tu ordenador para gestionar commits, ramas e historiales. GitHub, en cambio, es una plataforma en la nube que aloja repositorios Git remotos y añade funciones colaborativas como Pull Requests, revisión de código e incidencias.
- **Ventajas de trabajar mediante ramas:** las ramas permiten aislar cada mejora o corrección sin alterar la versión estable de `main`. Así se puede probar cada cambio con tranquilidad, revisar el código antes de integrarlo mediante un Pull Request y mantener un historial limpio y fácil de seguir.
