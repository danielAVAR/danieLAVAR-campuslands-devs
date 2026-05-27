# Manual Técnico — Daniel Aguilar

## 1. Introducción

Este documento describe la arquitectura, decisiones de diseño y guía de mantenimiento del proyecto **Daniel-Aguilar**.

---

## 2. Arquitectura general

El proyecto sigue una estructura MVC ligera sin framework:

| Capa       | Ubicación   | Responsabilidad                        |
|------------|-------------|----------------------------------------|
| Vista      | `src/html/` | Estructura y contenido de la interfaz  |
| Estilo     | `src/css/`  | Presentación visual y responsividad    |
| Lógica     | `src/js/`   | Interacciones y manejo de datos        |
| Recursos   | `assets/`   | Imágenes, fuentes e íconos             |

---

## 3. Convenciones de código

### HTML
- Usar etiquetas semánticas (`<section>`, `<article>`, `<nav>`).
- Todos los atributos `alt` en imágenes deben estar completos.
- Indentación de 2 espacios.

### CSS
- Metodología BEM para nombrar clases.
- Variables CSS definidas en `:root`.
- Mobile-first: escribir estilos base para móvil y luego `@media` para pantallas mayores.

### JavaScript
- ES6+ (sin transpiler).
- Funciones nombradas, evitar funciones anónimas largas.
- Comentarios en bloques lógicos complejos.

---

## 4. Flujo de trabajo

Ver diagrama adjunto: `diagrama-flujo.png`

1. El usuario interactúa con la interfaz HTML.
2. Los eventos son capturados por módulos en `src/js/`.
3. Se actualizan los datos en memoria y se re-renderiza la vista.
4. Los estilos en `src/css/` controlan la presentación final.

---

## 5. Pruebas

Las pruebas se ubican en `/tests/`. Se recomienda ejecutarlas antes de cada commit:

```bash
# Ejemplo con un test runner básico
node tests/daniel-aguilar.test.js
```

---

## 6. Despliegue

El proyecto es estático. Para desplegarlo:

1. Subir el contenido de `src/` y `assets/` al servidor o CDN.
2. Asegurarse de que `index.html` apunte correctamente a los paths de CSS y JS.

---

## 7. Contacto

**Autor:** Daniel Aguilar  
**Correo:** daniel.aguilar@example.com  
**GitHub:** github.com/daniel-aguilar
