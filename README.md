# profile-card

Tarjeta de presentación profesional personal — minimalista, responsiva y configurable mediante `config.json`.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)

## Descripción

Sitio estático HTML/CSS publicado en GitHub Pages. Contiene:

- **Perfil profesional** con foto, nombre, título y bio
- **Links directos** a LinkedIn, GitHub y email (copiable)
- **Botones de acción:** descargar vCard + CV en PDF
- **Multiidioma** (español / inglés)
- **Modo oscuro/claro** con persistencia en `localStorage`

**Todos los datos personales se cargan desde `config.json`** — el repo permanece público sin exponer credenciales.

## Inicio rápido

### 1. Clonar o usar como plantilla

```bash
git clone https://github.com/ebAutomationAi/profile-card.git
cd profile-card
```

### 2. Crear `config.json` (local)

Copia `config.example.json` y completa con tus datos:

```bash
cp config.example.json config.json
```

Edita `config.json`:

```json

{
  "profile": {
    "name": "Tu Nombre",
    "email": "tu@email.com",
    "phone": "+34 XXX XXX XXX",
    "title": "Tu Título Profesional",
    "linkedin": "https://www.linkedin.com/in/tu-perfil/",
    "github": "https://github.com/tu-usuario",
    "profileImg": "https://github.com/tu-usuario/profile-card/releases/download/v1.0-assets/photo.png",
    "cvPdf": "https://github.com/tu-usuario/profile-card/releases/download/v1.0-assets/cv.pdf"
  }
}
```

### 3. Preparar binarios (foto + CV)

- **Foto:** PNG/JPG, ~200x200px
- **CV:** PDF

**No los commits al repo.** En su lugar, súbelos a GitHub Releases:

1. Ve a *Releases* → *Create a new release*
2. **Tag:** `v1.0-assets`
3. **Title:** `Assets v1.0`
4. **Attach files:** sube `photo.png` + `cv.pdf`
5. **Publish release**

Copiar URLs de descarga y actualizar `config.json` con ellas.

### 4. GitHub Pages

1. Ve a *Settings* → *Pages*
2. **Source:** Deploy from a branch
3. **Branch:** `main` (o la que uses)
4. **Folder:** `/ (root)`
5. Guarda

Sitio disponible en: `https://tu-usuario.github.io/profile-card/`

### 5. Push

```bash
git add .
git commit -m "Initial profile-card setup"
git push origin main
```

## Estructura de archivos

profile-card/
├── index.html              # Página principal (NO editar datos personales aquí)
├── config.json             # TUS DATOS (local, en .gitignore, PRIVADO)
├── config.example.json     # Plantilla pública (editar esto para mostrar estructura)
├── css/
│   └── style.css           # Estilos
├── .gitignore              # Excluye config.json, img/, docs/
├── LICENSE
└── README.md

## Configuración

### `config.json` (local, no tracked)

Contiene tus datos personales:

- Email
- Teléfono
- URLs de redes sociales
- URL de foto (desde Releases)
- URL de CV (desde Releases)

**Nunca hagas push de este archivo.** Está en `.gitignore`.

### `config.example.json` (plantilla pública)

Muestra la estructura esperada. Úsalo como referencia.

### Datos que puedes editar en el repo

- **Textos traducibles:** edita `index.html`, sección `translations` (es/en)
- **Tech badges:** edita los `<span class="tech-badge">` en `index.html`
- **Bio en múltiples idiomas:** en el objeto `translations`

## Personalización

### Cambiar idioma por defecto

En `index.html`, línea con `let currentLang = 'es';`:

```javascript
let currentLang = 'en'; // Cambiar a inglés
```

### Modificar colores / tema

Edita `css/style.css`. Variables CSS disponibles:

```css
:root {
    --color-primary: #6366f1;
    --color-text: #1f2937;
    /* ... más variables */
}
```

### Añadir más idiomas

Edita el objeto `translations` en `index.html`:

```javascript
const translations = {
    es: { /* ... */ },
    en: { /* ... */ },
    fr: { "status-available": "Disponible", /* ... */ } // Nuevo idioma
};
```

## Seguridad

✅ **Datos públicos:** repo público, no contiene credenciales  
✅ **Datos privados:** `config.json` en `.gitignore`  
✅ **Binarios:** almacenados en Releases, no en el árbol de código  
✅ **Versionado:** historial Git limpio, sin secretos  

**Checklist antes de hacer push:**

- [ ] `config.json` NOT staged (debe estar en `.gitignore`)
- [ ] Foto local NOT en `img/` (referencia desde Releases)
- [ ] CV local NOT en `docs/` (referencia desde Releases)

## Despliegue

GitHub Pages se actualiza automáticamente al hacer push a `main` (o la rama configurada). Cambios visibles en ~1-2 minutos.

## Funcionalidades

### Botón vCard

Descarga un archivo `.vcf` con tus datos de contacto (abre en Contacts/Outlook).

### Copiar email

Click en el icono de sobre → copia email al portapapeles.

### Descargar CV

Link directo a tu PDF en Releases.

### Multiidioma

Toggle EN/ES en la esquina superior derecha.

### Modo oscuro

Toggle 🌙/☀️ en la esquina superior derecha. Se guarda en `localStorage`.

## Créditos

Template original basado en plantillas académicas. Adaptado y refactorizado para:

- Seguridad (datos privados separados)
- Portabilidad (GitHub Pages)
- Mantenibilidad (configuración externa)

## Licencia

MIT — Úsalo libremente, da crédito si lo deseas.

---

**¿Preguntas o problemas?** Abre un issue o contacta en LinkedIn.
