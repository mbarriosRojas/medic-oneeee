# Médico Online - Landing Page

Landing page estática de alta conversión para Médico Online, una plataforma integral de telemedicina y bienestar humano.

## 🚀 Características

- **Framework**: Astro 5.17.1 (Static Site Generator)
- **Responsive Design**: Mobile-first con CSS Grid y Flexbox
- **HTML5 Semántico**: Estructura accesible y optimizada para SEO
- **CSS Moderno**: Variables CSS, transiciones suaves, diseño profesional
- **GitHub Pages Ready**: Configurado para deploy automático

## 📋 Requisitos

- Node.js 18+ 
- npm o yarn

## 🛠️ Instalación

```bash
# Clonar el repositorio
git clone https://github.com/mbarriosRojas/medic-oneeee.git
cd medic-oneeee

# Instalar dependencias
npm install
```

## 💻 Comandos Disponibles

| Comando           | Descripción                                        |
|-------------------|----------------------------------------------------|
| `npm run dev`     | Inicia el servidor de desarrollo en `localhost:4321` |
| `npm run build`   | Compila el sitio estático en la carpeta `docs/`   |
| `npm run preview` | Previsualiza la build localmente antes del deploy |

## 🏗️ Desarrollo

Para iniciar el servidor de desarrollo:

```bash
npm run dev
```

Abre tu navegador en `http://localhost:4321` y verás la landing page en acción.

## 📦 Build para Producción

Para generar la versión optimizada lista para deploy:

```bash
npm run build
```

Los archivos compilados se generarán en la carpeta `docs/` lista para GitHub Pages.

## 🌐 Deploy en GitHub Pages

1. Asegúrate de que el build esté actualizado:
   ```bash
   npm run build
   ```

2. Haz commit y push de los cambios:
   ```bash
   git add .
   git commit -m "Update landing page"
   git push origin main
   ```

3. Configura GitHub Pages:
   - Ve a Settings > Pages en tu repositorio
   - Selecciona la rama `main`
   - Selecciona la carpeta `/docs`
   - Guarda los cambios

Tu sitio estará disponible en: `https://mbarriosRojas.github.io/medic-oneeee/`

## 📁 Estructura del Proyecto

```
/
├── public/              # Archivos estáticos (favicon, CSS global)
│   ├── favicon.svg
│   └── global.css
├── src/
│   ├── components/      # Componentes Astro reutilizables
│   │   ├── Header.astro
│   │   ├── Hero.astro
│   │   ├── Services.astro
│   │   ├── HowItWorks.astro
│   │   ├── Benefits.astro
│   │   ├── Testimonials.astro
│   │   ├── Contact.astro
│   │   └── Footer.astro
│   ├── layouts/         # Layouts base
│   │   └── Layout.astro
│   ├── pages/           # Páginas del sitio
│   │   └── index.astro
│   └── styles/          # Estilos CSS
│       └── global.css
├── docs/                # Build output (generado automáticamente)
├── astro.config.mjs     # Configuración de Astro
└── package.json
```

## 🎨 Personalización

### Colores

Los colores principales se definen en `src/styles/global.css` usando CSS Variables:

```css
:root {
  --color-primary: #0066cc;
  --color-secondary: #00c896;
  --color-accent: #ff6b6b;
  /* ... más colores */
}
```

### Contenido

Edita los componentes en `src/components/` para modificar el contenido de cada sección.

## 🔧 Configuración de Astro

El archivo `astro.config.mjs` está configurado para GitHub Pages:

```javascript
export default defineConfig({
  output: 'static',        // Generación estática
  outDir: 'docs',          // Output en /docs para GitHub Pages
  site: 'https://mbarriosRojas.github.io',
  base: '/medic-oneeee',   // Base path del repositorio
});
```

## 📱 Secciones de la Landing Page

1. **Hero**: Llamada a la acción principal con estadísticas
2. **Servicios**: 6 servicios médicos principales
3. **Cómo Funciona**: Proceso en 3 pasos
4. **Beneficios**: 6 beneficios clave de la plataforma
5. **Testimonios**: Reseñas de pacientes y métricas de confianza
6. **Contacto**: Formulario de contacto e información
7. **Footer**: Enlaces útiles y redes sociales

## 📄 Licencia

Este proyecto fue creado para Médico Online.

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor, abre un issue primero para discutir los cambios propuestos.
