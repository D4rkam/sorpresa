# Regalo de Cumpleaños 🎂✨

Una tarjeta y experiencia interactiva de cumpleaños web con música, animación de velas, confeti y un modal de regalo/mensaje personalizado.

## 🚀 Cómo subir este proyecto a GitHub y publicarlo en GitHub Pages

### Paso 1: Crear el repositorio en GitHub
1. Entrá a tu cuenta de [GitHub](https://github.com/) y haz clic en **New repository** (o **Nuevo repositorio**).
2. Asignale un nombre al repositorio (por ejemplo: `regalo` o `feliz-cumpleanos`).
3. Dejá las opciones predeterminadas (Público, sin inicializar con README ni .gitignore ya que ya están creados localmente).
4. Haz clic en **Create repository**.

### Paso 2: Vincular y subir tu código local
Copiá y ejecutá estos comandos en la terminal dentro de esta carpeta (reemplazando `TU_USUARIO` y `NOMBRE_REPO` con tus datos):

```bash
git remote add origin https://github.com/TU_USUARIO/NOMBRE_REPO.git
git push -u origin main
```

*(Si utilizás autenticación SSH en lugar de HTTPS, la URL sería `git@github.com:TU_USUARIO/NOMBRE_REPO.git`)*

---

### Paso 3: Activar GitHub Pages
1. En tu repositorio de GitHub, andá a la pestaña **Settings** (Configuración).
2. En el menú lateral izquierdo, seleccioná **Pages**.
3. En la sección **Build and deployment** -> **Source**, elegí **Deploy from a branch**.
4. En **Branch**, selecciona `main` y en la carpeta elegí `/ (root)`.
5. Tocá **Save** (Guardar).
6. ¡Listo! En 1 o 2 minutos tu sitio estará en vivo en una URL como:
   `https://TU_USUARIO.github.io/NOMBRE_REPO/`

---

## 🛠️ Tecnologías utilizadas
- HTML5
- CSS3 (Animaciones y Responsive Design)
- JavaScript Vanilla (Canvas Confetti & Interacciones Audio/Modal)
