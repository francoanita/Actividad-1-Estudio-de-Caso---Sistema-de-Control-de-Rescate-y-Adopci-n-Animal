# Actividad #5 - Design System Help Desk

Proyecto de demostración de una biblioteca de componentes de interfaz (UI Kit) para un sistema Help Desk.

## Contenido de la carpeta

- `index.html`: página de demostración con botones, formularios, tarjetas, badges, alertas, tabla y guía de colores.
- `css/styles.css`: estilos reutilizables desarrollados con CSS3 puro.
- `README.md`: descripción e instrucciones para abrir y subir el proyecto.

## Tecnologías utilizadas

- HTML5 semántico.
- CSS3 puro: variables, selectores, modelo de cajas, Flexbox, Grid, pseudoclases y Media Queries.
- No utiliza Bootstrap, Tailwind ni otros frameworks.

## Cómo abrir el proyecto

1. Descargue o clone esta carpeta.
2. Abra el archivo `index.html` con su navegador.
3. Para modificar los estilos, edite `css/styles.css`.

## Cómo subirlo a GitHub

Abra una terminal dentro de esta carpeta y ejecute:

```bash
git init
git add .
git commit -m "Actividad 5: Design System Help Desk"
git branch -M main
git remote add origin URL_DE_TU_REPOSITORIO
git push -u origin main
```

Si el repositorio ya existe y debe trabajar con GitFlow, cree la rama de actividad:

```bash
git checkout -b feature/ui-kit
git add .
git commit -m "Crear biblioteca de componentes UI"
git push -u origin feature/ui-kit
```

Reemplace `URL_DE_TU_REPOSITORIO` por la dirección HTTPS de su repositorio de GitHub. Si ya tiene un repositorio Git configurado, no vuelva a ejecutar `git init` ni `git remote add origin`.

## Componentes incluidos

- Botón primario, secundario y de peligro.
- Campos de texto, fecha/categoría y área de texto.
- Tarjetas de tickets.
- Badges de prioridad alta, media y baja.
- Alertas de éxito, advertencia y error.
- Tabla con encabezado, filas alternadas y efecto hover.
- Diseño adaptable para computadoras, tabletas y celulares.
