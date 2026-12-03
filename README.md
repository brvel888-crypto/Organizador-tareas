# ✔ TaskFlow — Organizador de Tareas y Progreso Diario

Aplicación web responsiva para organizar tareas diarias y visualizar el progreso, desarrollada con **HTML5, CSS3 y JavaScript puro**.

🔗 **Demo:** `[tu-usuario.github.io](https://TU-USUARIO.github.io/organizador-tareas/)`

## 📌 Problemática

Muchos estudiantes y personas con varias responsabilidades olvidan pendientes o no tienen una forma clara de medir su avance diario. Las apps existentes suelen ser pesadas o requieren registro. **TaskFlow** ofrece una solución ligera, sin cuentas ni instalación, que guarda la información directamente en el navegador y muestra el progreso en tiempo real.

## 🛠️ Tecnologías utilizadas

- **HTML5** — estructura semántica (`header`, `nav`, `main`, `section`, `article`, `footer`).
- **CSS3** — Flexbox, CSS Grid, variables CSS, media queries y animaciones.
- **JavaScript (ES6+)** — manipulación del DOM, eventos, delegación de eventos y arreglos.
- **localStorage** — persistencia de tareas y del tema.
- **Git y GitHub Pages** — control de versiones y publicación.

## ✨ Características principales

- Agregar tareas con título, categoría (Estudio, Personal, Proyecto, Hogar) y prioridad (Alta, Media, Baja).
- Validación de campos vacíos o demasiado cortos.
- Marcar tareas como completadas o pendientes (texto tachado).
- Eliminar tareas individuales y limpiar todas las completadas.
- Filtros por estado (Todas, Pendientes, Completadas) y por categoría.
- Panel con totales, completadas, pendientes y barra de progreso en %.
- Guardado automático en `localStorage`.
- Modo claro/oscuro persistente.
- Navegación por secciones: Inicio / Gestor, Cómo funciona y Acerca del proyecto.
- Diseño 100 % responsivo con menú hamburguesa en móvil.

## 📁 Estructura del proyecto

```
organizador-tareas/
├── index.html
├── README.md
├── css/
│   └── styles.css
└── js/
    └── app.js
```

## 🧪 Pruebas realizadas

### Responsividad
| Dispositivo | Ancho | Resultado |
|---|---|---|
| Móvil | 360 px – 600 px | ✅ Menú hamburguesa, diseño en una columna |
| Tablet | 601 px – 860 px | ✅ Formulario sobre la lista |
| Escritorio | > 860 px | ✅ Formulario y lista lado a lado |

Probado con las herramientas de desarrollador de Chrome y Firefox (modo dispositivo).

### Validaciones
- ✅ Intentar agregar una tarea vacía o solo con espacios muestra un mensaje de error.
- ✅ Títulos con menos de 3 caracteres son rechazados.
- ✅ El texto ingresado se muestra con `textContent`, evitando inyección de HTML.
- ✅ "Limpiar completadas" avisa si no hay tareas completadas y pide confirmación.

### Persistencia
- ✅ Las tareas se mantienen al recargar la página (F5).
- ✅ Las tareas se mantienen al cerrar y abrir el navegador.
- ✅ El tema oscuro/claro elegido se conserva.
- ✅ Si `localStorage` contiene datos corruptos, la app inicia con una lista vacía sin errores.

### Consola
- ✅ Sin errores ni advertencias en la consola del navegador.

## 🚀 Cómo ejecutar localmente

1. Clona o descarga el repositorio.
2. Abre `index.html` en tu navegador. No requiere instalación.

## 🌐 Publicar en GitHub Pages

1. Crea un repositorio público en GitHub (ej. `organizador-tareas`).
2. Sube los archivos:
   ```bash
   git init
   git add .
   git commit -m "Proyecto final: TaskFlow"
   git branch -M main
   git remote add origin [github.com](https://github.com/TU-USUARIO/organizador-tareas.git)
   git push -u origin main
   ```
3. En el repositorio ve a **Settings → Pages**.
4. En **Source** selecciona **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guarda.
5. Espera a que termine el despliegue y abre `[tu-usuario.github.io](https://TU-USUARIO.github.io/organizador-tareas/)`.

## 🤖 Uso de Inteligencia Artificial

Durante el desarrollo se utilizó un asistente de IA como **herramienta de apoyo**, no como sustituto del aprendizaje:

- **Planeación:** propuesta inicial de la estructura de carpetas y de los componentes de la interfaz.
- **Generación de código base:** borrador de HTML, CSS y JavaScript con comentarios explicativos.
- **Buenas prácticas:** sugerencias sobre accesibilidad (`aria-label`), seguridad (`textContent`) y delegación de eventos.
- **Documentación:** apoyo en la redacción de este README.

**Mi aportación:** revisé y comprendí cada bloque de código, lo probé en distintos navegadores y dispositivos, hice ajustes de diseño y funcionalidad, y soy capaz de explicar y modificar cualquier parte del proyecto. Las decisiones finales y la validación fueron responsabilidad del autor.

## 👤 Autor

**Tu Nombre** — Proyecto Final de Desarrollo Web
GitHub: [@TU-USUARIO](https://github.com/TU-USUARIO)
