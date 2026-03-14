# Diseño Responsivo con React + Vite

Proyecto web desarrollado con **React**, **TypeScript** y **Vite** que implementa un diseño responsivo completo. Incluye un navbar con menú hamburguesa, tarjetas adaptables y secciones de contenido que se ajustan automáticamente según el tamaño de pantalla.

---

## Vista previa

### Escritorio (>1024px)
![Vista Escritorio](./src/assets/vista-escritorio.png)

### Tableta (601px – 1024px)
![Vista Tableta](./src/assets/vista-tableta.png)

### Móvil (≤600px)
![Vista Móvil](./src/assets/vista-movil.png)

---

## Características

- **Navbar responsivo** con menú hamburguesa activado en pantallas ≤600px.
- **Tarjetas adaptables** según breakpoints:
  - 1 columna en ≤600px
  - 2 columnas en 601px – 1024px
  - 3 columnas en >1024px
- Tipografía y márgenes ajustados dinámicamente con media queries.
- Efectos hover en enlaces y tarjetas.
- Estructura de componentes modular: `Header`, `Main`, `Section` y `Footer`.

---

## Tecnologías utilizadas

| Tecnología | Versión |
|---|---|
| [React](https://react.dev/) | ^19 |
| [TypeScript](https://www.typescriptlang.org/) | ~5.8 |
| [Vite](https://vitejs.dev/) | ^7 |
| [Bootstrap 5](https://getbootstrap.com/) | ^5.3 |
| [Font Awesome](https://fontawesome.com/) | ^7 |

---

## Estructura del proyecto

```
diseno-responsive/
├── public/
├── src/
│   ├── assets/          # Imágenes del proyecto
│   ├── components/
│   │   ├── Header.tsx   # Navbar con menú hamburguesa
│   │   ├── Main.tsx     # Contenedor principal
│   │   ├── Section.tsx  # Sección de tarjetas
│   │   └── Footer.tsx   # Pie de página
│   ├── App.tsx
│   ├── App.css
│   ├── index.css        # Estilos globales y media queries
│   └── main.tsx
├── index.html
├── package.json
├── vite.config.ts
└── tsconfig.json
```

---

## Instalación y uso

### Requisitos previos

- Node.js >= 18
- npm >= 9

### Pasos

```bash
# 1. Clonar el repositorio
git clone <url-del-repositorio>
cd diseno-responsive

# 2. Instalar dependencias
npm install

# 3. Iniciar servidor de desarrollo
npm run dev
```

Abre [http://localhost:5173](http://localhost:5173) en tu navegador.

### Otros comandos

```bash
# Compilar para producción
npm run build

# Previsualizar build de producción
npm run preview

# Ejecutar linter
npm run lint
```

---

## Breakpoints responsivos

| Pantalla | Ancho | Columnas de tarjetas |
|---|---|---|
| Móvil | ≤600px | 1 |
| Tableta | 601px – 1024px | 2 |
| Escritorio | >1024px | 3 |
