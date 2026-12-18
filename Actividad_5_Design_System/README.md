# Actividad #5 – Librería de Componentes UI (Design System)

**Unidad 3:** Estilo de un documento web y diseño adaptable  
**Proyecto:** Patitas – Sistema de control de rescates y adopciones animales

## 1. Objetivo

Diseñar y desarrollar una biblioteca de componentes visuales reutilizables (UI Kit) con CSS3 puro para mantener una línea gráfica consistente, accesible y adaptable en un sistema de rescate y adopción animal.

## 2. Estructura del proyecto

```text
Actividad_5_Design_System/
├── index.html
├── style.css
└── README.md
```

- `index.html`: contiene la demostración de los componentes.
- `style.css`: contiene las variables, reglas y componentes CSS reutilizables.
- `README.md`: presenta esta guía de instalación y uso.

## 3. Tecnologías y conceptos aplicados

- HTML5 semántico y CSS3 puro.
- Variables CSS declaradas en `:root`.
- Modelo de cajas con `box-sizing: border-box`.
- Selectores de clase, descendientes, pseudoclases y selectores de estado.
- Pseudoclases `:hover`, `:focus-visible`, `:active`, `:focus` y `:valid`.
- Flexbox, CSS Grid y Media Queries para diseño adaptable.
- Accesibilidad básica: etiquetas asociadas a campos, foco visible, navegación por enlaces y roles en mensajes de estado.
- No se utilizan Bootstrap, Tailwind ni frameworks externos.

## 4. Componentes incluidos

| Componente | Clases principales | Uso |
|---|---|---|
| Botón primario | `.btn .btn-primary` | Acción principal, por ejemplo registrar un rescate. |
| Botón secundario | `.btn .btn-secondary` | Acción complementaria. |
| Botón de peligro | `.btn .btn-danger` | Acción delicada, por ejemplo eliminar un registro. |
| Campo de texto | `.form-group input` | Ingresar el nombre del animal u otro dato. |
| Lista desplegable | `.form-group select` | Elegir especie, prioridad o estado. |
| Tarjeta | `.animal-card` | Mostrar la información resumida de un animal. |
| Badge de prioridad | `.badge-high`, `.badge-medium`, `.badge-low` | Identificar prioridad alta, media o baja. |
| Badge de estado | `.badge-success`, `.badge-warning`, `.badge-info` | Identificar el estado del caso. |
| Alertas | `.alert-success`, `.alert-warning`, `.alert-error` | Comunicar resultados y advertencias. |

## 5. Guía básica de uso

### Botones

```html
<button class="btn btn-primary" type="button">Registrar rescate</button>
<button class="btn btn-secondary" type="button">Ver detalles</button>
<button class="btn btn-danger" type="button">Eliminar</button>
```

### Campo de texto y lista desplegable

```html
<div class="form-group">
  <label for="nombre">Nombre del animal</label>
  <input id="nombre" name="nombre" type="text" placeholder="Ingrese el nombre">
</div>

<div class="form-group">
  <label for="especie">Especie</label>
  <select id="especie" name="especie">
    <option value="">Seleccione</option>
    <option>Perro</option>
    <option>Gato</option>
  </select>
</div>
```

### Badge de prioridad

```html
<span class="badge badge-high">Alta</span>
<span class="badge badge-medium">Media</span>
<span class="badge badge-low">Baja</span>
```

### Tarjeta de animal

Para crear otra tarjeta, copie el bloque `<article class="animal-card">...</article>` del archivo `index.html` y cambie el nombre, la información y las etiquetas del animal.

## 6. Personalización de colores

Los colores se modifican una sola vez en el bloque `:root` de `style.css`. Las clases de los componentes utilizan esas variables para conservar la consistencia visual.

## 7. Cómo ejecutar el proyecto

1. Descomprima la carpeta del proyecto.
2. Abra Visual Studio Code.
3. Seleccione **Archivo > Abrir carpeta** y elija `Actividad_5_Design_System`.
4. Abra `index.html`.
5. Ejecute el archivo en un navegador. También puede utilizar la extensión Live Server si está instalada.
6. Modifique `style.css` para cambiar la apariencia y `index.html` para agregar o editar componentes.

## 8. Control de versiones con Git y GitHub

Los siguientes comandos corresponden al flujo solicitado por la actividad. Ejecútelos desde la terminal integrada de Visual Studio Code, dentro de la carpeta del repositorio.

### A. Crear o cambiar a la rama de trabajo

Si todavía no existe la rama:

```bash
git switch -c feature/ui-kit
```

Si ya existe:

```bash
git switch feature/ui-kit
```

### B. Registrar y publicar los avances

```bash
git add index.html style.css README.md
git commit -m "Actividad 5: desarrollar UI Kit para rescates y adopciones"
git push -u origin feature/ui-kit
```

### C. Fusionar feature/ui-kit hacia develop

Primero publique la rama `develop` si aún no existe en el repositorio remoto. Luego:

```bash
git switch develop
git pull origin develop
git merge feature/ui-kit
git push origin develop
```

Si el repositorio utiliza Pull Requests, también puede abrir una solicitud en GitHub desde `feature/ui-kit` hacia `develop` y completar la fusión allí.

> Importante: si ya tiene un repositorio Git configurado, no ejecute nuevamente `git init` ni `git remote add origin`. Antes de fusionar, revise que los cambios estén confirmados y que no existan conflictos.

## 9. Verificación antes de entregar

- [ ] Se visualiza correctamente `index.html` en el navegador.
- [ ] Los tres botones muestran sus estados hover y focus.
- [ ] Los campos input y select muestran el efecto al recibir foco.
- [ ] Las tarjetas muestran información de animales.
- [ ] Se distinguen las prioridades Alta, Media y Baja.
- [ ] Las variables CSS están declaradas en `:root`.
- [ ] El diseño se adapta a pantallas pequeñas.
- [ ] Los archivos están publicados en `feature/ui-kit`.
- [ ] Se realizó la fusión de `feature/ui-kit` hacia `develop`.

**Nota:** La guía técnica y la rúbrica de Recursos de la Unidad 3 deben revisarse también, porque no fueron incluidas entre los archivos proporcionados.
