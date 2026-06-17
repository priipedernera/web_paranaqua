# Paranaqua - Agua Mineral Natural

Sitio web oficial de Paranaqua, agua mineral natural de Victoria, Entre Ríos, Argentina.

## 🌊 Descripción

Landing page moderna y responsive para Paranaqua, diseñada para presentar la marca, productos y facilitar el contacto con clientes potenciales.

## ✨ Características

- **Diseño Responsive**: Se adapta perfectamente a dispositivos móviles, tablets y desktop
- **Navegación Suave**: Scroll suave entre secciones con menú hamburguesa en móviles
- **Formulario de Contacto**: Integrado con WhatsApp para comunicación directa
- **Animaciones**: Efectos visuales modernos al hacer scroll
- **Optimizado**: Carga rápida y rendimiento optimizado
- **SEO Friendly**: Meta tags y estructura semántica

## 📁 Estructura del Proyecto

```
web_paranaqua/
├── index.html          # Página principal
├── styles.css          # Estilos CSS
├── script.js           # JavaScript interactivo
├── images/             # Carpeta de imágenes
│   ├── logo.svg        # Logo principal (fondo azul)
│   ├── logo-dark.svg   # Logo para fondos claros
│   ├── logo-icon.svg   # Solo icono de loto
│   ├── favicon.svg     # Favicon del sitio
│   └── water-nature.svg # Ilustración decorativa
└── README.md           # Este archivo
```

## 🚀 Cómo Usar

### Opción 1: Abrir Directamente
1. Navega a la carpeta del proyecto
2. Haz doble clic en `index.html`
3. El sitio se abrirá en tu navegador predeterminado

### Opción 2: Servidor Local (Recomendado)
Si tienes Python instalado:
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

Luego abre tu navegador en `http://localhost:8000`

### Opción 3: Live Server (VS Code)
1. Instala la extensión "Live Server" en VS Code
2. Click derecho en `index.html`
3. Selecciona "Open with Live Server"

## 🎨 Personalización

### Colores
Los colores de la marca están definidos como variables CSS en `styles.css`:
```css
--primary-blue: #1B5E8F;
--secondary-blue: #2E8BC0;
--accent-green: #7BC143;
--accent-cyan: #4ECDC4;
```

### Información de Contacto
Actualiza la información en `index.html`:
- **Teléfono**: Busca `+54 (343) 612-3456` y reemplaza con el número real
- **WhatsApp**: En `script.js`, busca `whatsappNumber` y actualiza
- **Email**: Busca `info@paranaqua.com.ar` y actualiza
- **Dirección**: Busca "Victoria, Entre Ríos" y actualiza con la dirección completa

### Redes Sociales
Los enlaces están en la sección de contacto y footer:
- **Facebook**: Ya configurado con el perfil proporcionado
- **Instagram**: Actualiza el enlace en las secciones correspondientes

### Imágenes

**Logos disponibles:**
- `logo.svg` - Logo completo con fondo azul degradado (para fondos claros/blancos)
- `logo-dark.svg` - Logo con texto oscuro sin fondo (para fondos claros)
- `logo-icon.svg` - Solo el icono de flor de loto (para usos pequeños/circulares)
- `favicon.svg` - Favicon para el navegador

**Ilustraciones:**
1. La carpeta `images/` contiene un placeholder animado (`water-nature.svg`)
2. Puedes reemplazarlo con fotos reales de:
   - Botellas de Paranaqua
   - Fuentes naturales de agua
   - Paisajes de Victoria, Entre Ríos
   - Producto en contexto de uso
3. Tamaño recomendado para fotos: 1200x800px optimizadas para web

## 📱 Secciones del Sitio

1. **Hero**: Presentación principal con call-to-action
2. **Nosotros**: Información sobre la empresa y características del producto
3. **Productos**: Presentación de los diferentes formatos disponibles
4. **Contacto**: Formulario, datos de contacto y ubicación

## 🔧 Tecnologías Utilizadas

- HTML5 semántico
- CSS3 con variables y Flexbox/Grid
- JavaScript vanilla (sin frameworks)
- Google Fonts (Poppins)
- SVG para el logo

## 📞 Integración WhatsApp

El formulario de contacto está integrado con WhatsApp. Cuando un usuario completa el formulario:
1. Los datos se formatean automáticamente
2. Se abre WhatsApp Web/App con el mensaje pre-escrito
3. El usuario puede enviar directamente

**Importante**: Actualiza el número de WhatsApp en `script.js`:
```javascript
const whatsappNumber = '5493436123456'; // Reemplaza con tu número
```

## 🌐 Deployment

### GitHub Pages
1. Sube el proyecto a un repositorio de GitHub
2. Ve a Settings > Pages
3. Selecciona la rama principal
4. El sitio estará disponible en `https://tuusuario.github.io/repositorio`

### Netlify
1. Arrastra la carpeta del proyecto a Netlify Drop
2. El sitio estará live inmediatamente

### Hosting Tradicional
1. Sube todos los archivos via FTP al directorio raíz de tu hosting
2. Asegúrate de que `index.html` esté en la raíz

## 📝 Tareas Pendientes

- [ ] Agregar imagen real de producto en la sección "Nosotros" (`water-nature.jpg`)
- [ ] Actualizar números de teléfono reales
- [ ] Actualizar correos electrónicos reales
- [ ] Actualizar dirección completa
- [ ] Verificar y actualizar enlaces de redes sociales
- [ ] Agregar Google Analytics (opcional)
- [ ] Agregar Google Maps con ubicación (opcional)
- [ ] Optimizar imágenes para web

## 📄 Licencia

© 2026 Paranaqua. Todos los derechos reservados.

## 👥 Soporte

Para consultas sobre el sitio web o la empresa:
- Email: info@paranaqua.com.ar
- WhatsApp: +54 (343) 612-3456
- Facebook: [Paranaqua](https://www.facebook.com/profile.php?id=61553913600896)

---

Desarrollado con 💙 para Paranaqua
