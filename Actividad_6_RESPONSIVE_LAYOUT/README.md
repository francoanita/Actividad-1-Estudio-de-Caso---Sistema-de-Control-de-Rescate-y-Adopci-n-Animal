# Actividad 6 – Diseño adaptable y Layout

Proyecto académico **Help Desk Data Center**, desarrollado con HTML5 y CSS3.

## Archivos del proyecto

- `index.html`: página principal con resumen y categorías.
- `reportar.html`: formulario para registrar incidentes.
- `tickets.html`: resumen y tabla de tickets.
- `style.css`: estilos compartidos, componentes reutilizables y diseño responsive.

## Cómo visualizar

1. Descargue o clone esta carpeta.
2. Abra `index.html` en un navegador web.
3. Use el menú para navegar entre Inicio, Reportar Incidente y Tickets.
4. Para probar el diseño adaptable, reduzca el ancho de la ventana o active la vista móvil de las herramientas del navegador.

## Características aplicadas

- Variables CSS en `:root`.
- `box-sizing: border-box`.
- Flexbox y CSS Grid.
- Media Queries para tabletas y celulares.
- Estados `:hover` y `:focus`.
- Tarjetas, botones, formularios, tabla, badges y alerta informativa.
- Una sola hoja de estilos compartida por las tres páginas.

## Publicar en GitHub

Desde la terminal, dentro de esta carpeta:

```bash
git init
git add .
git commit -m "Actividad 6: diseño responsive Help Desk"
git branch -M main
git remote add origin URL_DE_TU_REPOSITORIO
git push -u origin main
```

Si la actividad requiere trabajar en la rama `feature/responsive-layout`, puede crearla con:

```bash
git checkout -b feature/responsive-layout
git add .
git commit -m "Implementar diseño adaptable"
git push -u origin feature/responsive-layout
```

## Nota

Los datos de tickets son ejemplos demostrativos. El formulario y la búsqueda representan la interfaz visual; no están conectados a una base de datos ni realizan operaciones reales de almacenamiento.
