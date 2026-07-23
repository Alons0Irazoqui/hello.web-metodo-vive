# Método Vive — Landing Page | Brief para Desarrollador

## 1. Contexto del proyecto

- **Tipo de proyecto:** Landing page.
- El desarrollo se construye sobre una **plantilla base de HTML ya existente**.
- Ya se entregó un **prompt inicial** para adaptar dicha plantilla al negocio.
- **La estructura de secciones de la página es la de la plantilla base.** Este documento no define ni sugiere estructura: es información de negocio, branding y requisitos visuales para que el desarrollador los aplique dentro de la plantilla ya definida.

---

## 2. Información del negocio

Extraída de los materiales en la carpeta `imagenes/`.

| Dato | Detalle |
|---|---|
| **Marca / Método** | Método Vive™ |
| **Tagline / Eslogan** | Integración Emocional Consciente |
| **Nombre del profesional** | Jesús Heredia |
| **Actividad** | Conferencista / Speaker |
| **Libro publicado** | *"Vivir También Se Aprende"*, de Jesús Heredia |
| **Credenciales** | Reconocimientos oficiales en "Integración Emocional Consciente" (entregados en charlas/talleres) |
| **Tipo de audiencia** | Conferencias corporativas/empresariales (keynotes ante público de negocios) y charlas/talleres comunitarios (bibliotecas públicas, grupos de lectura) |
| **Teléfono / WhatsApp** | 998 841 6193 |
| **LinkedIn** | linkedin.com/in/jesus-heredia-vive |

> Nota: no se encontró en las imágenes dirección física, horario ni correo electrónico. Si el desarrollador cuenta con esos datos por otra vía, deberá incorporarlos; de lo contrario, no inventarlos.

---

## 3. Branding (extraído del logo)

### Paleta de colores

| Color | HEX | Uso sugerido |
|---|---|---|
| Negro profundo | `#0B0B0C` | Fondo principal, base de marca |
| Dorado premium | `#D4AF37` | Color principal de acento (texto destacado, líneas, íconos) |
| Bronce | `#9C7A29` | Acento secundario, degradados, hover states |
| Blanco hueso | `#F5F1E8` | Texto sobre fondo oscuro, contraste |
| Gris oscuro | `#1C1C1E` | Superficies secundarias, tarjetas, separadores |

### Tipografía sugerida

- **Encabezados:** fuente serif elegante (ej. Playfair Display o Cormorant Garamond), en línea con el trazo del logo.
- **Cuerpo de texto:** sans-serif limpia y moderna (ej. Montserrat o Inter), para mantener legibilidad y sensación corporativa.

### Identidad visual

- Estética de sello/emblema premium: círculo dorado sobre fondo negro, tipografía en mayúsculas, sensación de exclusividad y autoridad.
- La combinación negro + dorado debe mantenerse como eje visual de toda la página (no introducir paletas de color ajenas a esta identidad).

---

## 4. Estilo visual obligatorio

- Estilo **premium, enterprise y corporativo de marca**.
- Nivel **big tech**: elegante y a la vez minimalista.
- Aplicar la paleta y tipografía definidas en la sección 3 de forma consistente en todo el sitio.

---

## 5. Efectos y animaciones requeridos

- Efectos visuales y **animaciones de scroll** (reveal de elementos al hacer scroll, transiciones suaves).
- **Pantalla de carga (preloader)** con spinner + logo del negocio.
- **Animación en el título del hero**: efecto máquina de escribir, cambio de color en las letras, u otro efecto tipográfico equivalente.

---

## 6. Instrucciones sobre assets

- El **logo** (`imagenes/logo.jpeg`) viene **con fondo negro sólido**: el desarrollador debe **removerle el fondo** (dejarlo en PNG transparente) antes de usarlo en el sitio.
- Las fotografías de conferencias y eventos (charla corporativa, sesiones en biblioteca pública, entrega de reconocimientos) están disponibles en `imagenes/` para uso libre en el sitio, a criterio del desarrollador y respetando la estructura de la plantilla base.
- Verificar la calidad/resolución de cada imagen antes de su uso final; optimizar peso de archivo para web sin perder calidad visual.

---

## 7. Nota para el desarrollador

Este documento es un punto de partida. El desarrollador puede **iterar sobre el proyecto usando Claude Code**, dándole instrucciones las veces que sea necesario, hasta lograr el resultado deseado.

---

## 8. Checklist de tareas

- [ ] Remover el fondo del logo (`imagenes/logo.jpeg`) y exportarlo en PNG transparente.
- [ ] Aplicar la paleta de colores de marca (negro `#0B0B0C` + dorado `#D4AF37` + bronce `#9C7A29`) en toda la plantilla.
- [ ] Implementar la tipografía sugerida (serif para encabezados, sans-serif para cuerpo).
- [ ] Incorporar los datos de contacto (teléfono/WhatsApp 998 841 6193 y LinkedIn) en la plantilla.
- [ ] Incluir la información del negocio (nombre, método, tagline, credenciales, libro) dentro de la estructura ya definida por la plantilla base.
- [ ] Implementar preloader con spinner + logo del negocio.
- [ ] Implementar animación de máquina de escribir / cambio de color en el título del hero.
- [ ] Implementar animaciones y efectos de scroll en la página.
- [ ] Revisar y optimizar las imágenes de la carpeta `imagenes/` antes de integrarlas.
- [ ] Validar el resultado final contra el estilo premium/enterprise/big tech solicitado.
- [ ] Iterar con Claude Code hasta cerrar el resultado final.
