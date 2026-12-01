# Portafolio – Sinapp Valley Techs

Sitio estático (HTML + CSS + JS, sin dependencias). Archivos:

- `index.html` – todo el sitio
- `img/` – capturas de los proyectos

## Antes de publicar

1. Agrega tu GitHub y LinkedIn en la sección de contacto (comentario `Agrega aquí`).
2. Revisa los números del inicio y ajústalos si cambian.

## Idiomas

El sitio es bilingüe (ES/EN). Cada texto aparece dos veces: con `data-l="es"` y con `data-l="en"`.
Al editar un texto, cambia las dos versiones. Para compartir el enlace directo en inglés usa `?lang=en`
(por ejemplo `https://TU_USUARIO.github.io/?lang=en`).

## Publicar en GitHub Pages (gratis)

1. Crea un repositorio en GitHub. Si lo llamas `TU_USUARIO.github.io`, la dirección será `https://TU_USUARIO.github.io`.
2. Sube el contenido de esta carpeta (`index.html` e `img/`) a la raíz del repositorio:

   ```powershell
   cd portafolio
   git init
   git add .
   git commit -m "Portafolio inicial"
   git branch -M main
   git remote add origin https://github.com/TU_USUARIO/TU_USUARIO.github.io.git
   git push -u origin main
   ```

3. En GitHub: **Settings → Pages → Source: Deploy from a branch → `main` / `(root)`** → Save.
4. En 1-2 minutos estará en línea.

### Usar tu dominio (opcional)

Puedes usar un subdominio como `portafolio.sinappvalleytechs.com`:

1. En **Settings → Pages → Custom domain**, escribe el subdominio.
2. En tu proveedor de DNS, crea un registro `CNAME` de `portafolio` apuntando a `TU_USUARIO.github.io`.
3. Activa **Enforce HTTPS**.

## Verlo en tu computadora

```powershell
python -m http.server 5500 --directory portafolio
```

Luego abre http://localhost:5500
