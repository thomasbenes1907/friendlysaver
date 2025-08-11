# Friendly Saver — Landing (ES)

Sitio vitrina (Vite + React + Tailwind). Listo para desplegar en **Vercel** o **Netlify**.

## Desarrollo local
```bash
npm i
npm run dev
```
Visita http://localhost:5173

## Build de producción
```bash
npm run build
npm run preview
```

## Despliegue en Vercel (recomendado)
1. Crea un repositorio nuevo en GitHub.
2. Sube estos archivos.
3. En https://vercel.com importa tu repo → Framework: *Vite* (detecta solo).
4. Deploy. Obtendrás una URL pública tipo `https://friendly-saver-xyz.vercel.app`.

## Despliegue en Netlify
1. **New site from Git** → conecta tu repo.
2. Build command: `npm run build`
3. Publish directory: `dist`
