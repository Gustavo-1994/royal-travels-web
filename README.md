# Royal Travels ⚓

> **Destinos a partir de $194.**
> Sitio web de reservas de cruceros donde los usuarios pueden buscar destinos, explorar ofertas y reservar sus próximas vacaciones por el Caribe y el Mediterráneo.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat&logo=bootstrap&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

---

## 📋 Tabla de contenidos

- [Descripción](#-descripción)
- [Vista previa](#-vista-previa)
- [Características](#-características)
- [Tecnologías](#-tecnologías)
- [Estructura del proyecto](#-estructura-del-proyecto)
- [Instalación y uso](#-instalación-y-uso)
- [Secciones de la página](#-secciones-de-la-página)
- [Funcionalidades JavaScript](#-funcionalidades-javascript)
- [Responsive](#-responsive)
- [Autor](#-autor)
- [Licencia](#-licencia)

---

## 📖 Descripción

**Royal Travels** es una landing page de una agencia de cruceros desarrollada con **HTML5, CSS3, JavaScript y Bootstrap**. Permite a los usuarios buscar destinos, consultar las ofertas disponibles, filtrar cruceros por región (Caribe / Mediterráneo) y suscribirse a un boletín de novedades.

El diseño combina una paleta corporativa en tonos azules con botones de acción en amarillo, transmitiendo una imagen fresca y veraniega acorde al sector de viajes.


## ✨ Características

- ✅ **Inicio de sesión** — botón "Iniciar Sesión" en la barra superior.
- ✅ **Buscar ofertas** — menú de navegación con accesos a *Buscar* y *Ofertas*.
- ✅ **Buscador de cruceros** con tres campos:
  - 📍 **Viajar a** — destino del crucero (Cualquier Destino).
  - 🚢 **Salida desde** — puerto de salida (Cualquier Puerto).
  - 📅 **Llegada** — fecha del viaje (Cualquier Fecha).
- ✅ **Sección de destinos destacados** con tarjetas de ofertas y precios desde.
- ✅ **Tabs** para alternar entre *Cruceros al Caribe* y *Cruceros por el Mediterráneo*.
- ✅ **Carrusel** de cruceros con navegación (anterior / siguiente).
- ✅ **Formulario de suscripción** al boletín (Nombre, Apellidos, Correo, País).
- ✅ **Selector de país** y teléfono de contacto en la cabecera.
- ✅ Diseño totalmente **responsive** gracias al grid de Bootstrap.

---

## 🛠️ Tecnologías

| Tecnología | Uso |
|------------|-----|
| **HTML5** | Estructura semántica del contenido |
| **CSS3** | Estilos personalizados, variables y diseño visual |
| **JavaScript (ES6)** | Lógica del buscador, tabs, carrusel y validaciones |
| **Bootstrap 5** | Grid, navbar, cards, tabs, carrusel y formularios |

---

## 📂 Estructura del proyecto

```
royal-travels/
│
├── index.html              # Página principal
│
├── css/
│   └── styles.css          # Estilos personalizados
│
├── js/
│   └── main.js             # Lógica e interactividad
│
├── img/
│   ├── logo.png            # Logo Royal Travels
│   ├── hero-crucero.jpg    # Imagen principal (hero)
│   ├── destinos/           # Imágenes de las tarjetas de cruceros
│   └── preview.png         # Captura de pantalla
│
└── README.md               # Documentación del proyecto
```

---

## ⚙️ Instalación y uso

Al ser un proyecto estático, no requiere instalación de dependencias.

### Opción 1 — Abrir directamente

1. Clona el repositorio:
   ```bash
   git clone https://github.com/Gustavo-1994/royal-travels-web.git
   ```
2. Entra en la carpeta del proyecto:
   ```bash
   cd royal-travels
   ```
3. Abre `index.html` en tu navegador.

### Opción 2 — Con Live Server (recomendado)

En **Visual Studio Code**, instala la extensión *Live Server*, haz clic derecho sobre `index.html` y selecciona **"Open with Live Server"**.

### Bootstrap por CDN

El proyecto carga Bootstrap mediante CDN en el `<head>` de `index.html`:

```html
<link
  href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
  rel="stylesheet"
/>
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
```

---

## 🧩 Secciones de la página

| Sección | Descripción |
|---------|-------------|
| **Navbar** | Logo *Royal Travels*, enlaces *Buscar* y *Ofertas*, botón *Iniciar Sesión*, selector de país y teléfono |
| **Hero** | Imagen del crucero, título *"Destinos a partir de $194"* y botón *Reserva Ya* |
| **Buscador** | Formulario con campos *Viajar a*, *Salida desde*, *Llegada* y botón *Buscar* |
| **Destinos destacados** | Tarjetas: Cruceros de fin de semana, desde Miami, desde Orlando, con precios y *Reserva Ya* |
| **Cruceros por región** | Tabs *Caribe* / *Mediterráneo* con carrusel de cruceros (noches, puerto, barco, precio por persona) |
| **Suscripción** | Formulario de boletín: Nombre, Apellidos, Correo electrónico, País/Ubicación |
| **Footer** | Información de contacto y enlaces |

---

## 🧠 Funcionalidades JavaScript

- **Buscador de cruceros**: captura los valores de *Viajar a*, *Salida desde* y *Llegada*, y muestra/filtra los resultados al pulsar *Buscar*.
- **Inicio de sesión**: apertura de modal o redirección al pulsar *Iniciar Sesión*.
- **Tabs dinámicas**: alternancia entre *Cruceros al Caribe* y *Cruceros por el Mediterráneo*.
- **Carrusel**: navegación entre tarjetas de cruceros con los controles `<` y `>`.
- **Validación de formularios**: comprobación de campos obligatorios en el buscador y la suscripción.

```javascript
// Ejemplo de captura de datos del buscador
const buscarBtn = document.querySelector("#btn-buscar");

buscarBtn.addEventListener("click", () => {
  const destino = document.querySelector("#viajar-a").value;
  const salida  = document.querySelector("#salida-desde").value;
  const llegada = document.querySelector("#llegada").value;

  console.log({ destino, salida, llegada });
  // Lógica para filtrar / mostrar resultados
});
```

---

## 📱 Responsive

Optimizado para los *breakpoints* de Bootstrap:

| Dispositivo | Ancho |
|-------------|-------|
| Móvil | < 576px |
| Tablet | ≥ 768px |
| Escritorio | ≥ 992px |
| Pantallas grandes | ≥ 1200px |

---

## 👤 Autor

**Gustavo Rodriguez**

- GitHub: [@tu-usuario](https://github.com/Gustavo-1994/royal-travels-web)
- LinkedIn: [gustavo rodriguez] https://www.linkedin.com/in/gustavo-rodriguez-684a4b410/


⭐ Si te resultó útil este proyecto, ¡no olvides dejar una estrella en el repositorio!
