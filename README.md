# Nombre de la CLI de Notas

Descripción corta: CLI para crear, listar, buscar y sincronizar notas desde la terminal.

## Características

- Crear / editar / borrar notas
- Búsqueda por texto y etiquetas
- Persistencia local (JSON/SQLite) y opcional sincronización
- Exportar/Importar, cifrado opcional
- Autocompletado y comandos amigables

## Instalación

1. Clonar:
   git clone <repo>
2. Instalar:
   npm install
3. Link (opcional, macOS/Linux):
   npm link

## Uso

- Crear: notas add "Título" --body "Contenido" --tags trabajo,ideas
- Listar: notas list --tag trabajo
- Buscar: notas find "palabra"
- Exportar: notas export --format md --out ./backup

(Incluir GIF corto o captura en /assets/demo.gif)

## Tests & calidad

- npm test (unit + integration)
- eslint + prettier
- GitHub Actions: CI para test y lint

## Contribución

- Issues/PRs bienvenidos. Incluir guía de contribución.

## Licencia

MIT
