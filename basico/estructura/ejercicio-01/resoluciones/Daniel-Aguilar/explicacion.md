# Razonamiento de la estructura del proyecto

## Idea principal

La estructura separa el proyecto en carpetas según su **propósito**. Cada cosa tiene su lugar, y nadie invade el espacio del otro.

---

## ¿Por qué cada carpeta?

### `src/` — El código fuente
Aquí vive todo lo que hace funcionar el proyecto. Se divide en tres partes:

- `css/` → los estilos visuales (colores, tamaños, fuentes)
- `html/` → las páginas que el usuario ve
- `js/` → la lógica e interacciones

Se separan porque cada uno tiene un rol distinto. Un diseñador trabaja en `css/`, un desarrollador en `js/`, sin pisarse.

---

### `docs/` — La documentación
Todo lo que explica el proyecto: cómo funciona, cómo está hecho, diagramas. No es código, pero es igual de importante. Tenerla aparte evita confundirla con archivos del proyecto.

---

### `assets/` — Los recursos estáticos
Imágenes, íconos, fuentes. Son archivos que no cambian seguido y que el código simplemente usa. Separarlos evita mezclarlos con el código.

---

### `tests/` — Las pruebas
Verifica que el proyecto funcione correctamente. Se mantiene separado del código principal para que sea fácil de encontrar y no interfiera con lo que va a producción.

---

### `README.md` — La puerta de entrada
Es lo primero que alguien lee. Explica de qué trata el proyecto, cómo instalarlo y cómo usarlo.

---

### `.gitkeep` — Carpetas vacías en Git
Git no guarda carpetas vacías, solo archivos. Este archivo vacío es un truco para que la carpeta exista en el repositorio aunque no tenga contenido todavía.

---

## Resumen

| Carpeta | ¿Qué contiene? |
|--------|----------------|
| `src/` | El código que hace funcionar el proyecto |
| `docs/` | La documentación y diagramas |
| `assets/` | Imágenes y recursos estáticos |
| `tests/` | Las pruebas del proyecto |
| `README.md` | La descripción general |

La regla es simple: **si sabes qué tipo de archivo es, ya sabes dónde va.**