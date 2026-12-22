# GOHAN · Onigiri

Sitio web en español e inglés para un restaurante de onigiris hechos a mano en Plaza Mundo Escazú, Costa Rica. El cliente ve la carta, arma su pedido y lo envía listo para confirmar.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat)
![JavaScript sin framework](https://img.shields.io/badge/JavaScript-sin%20framework-F7DF1E?style=flat&logo=javascript&logoColor=black)
![GSAP 3.15](https://img.shields.io/badge/GSAP-3.15-0AE448?style=flat&logo=gsap&logoColor=black)
![Pruebas node:test](https://img.shields.io/badge/Pruebas-node:test-5FA04E?style=flat&logo=nodedotjs&logoColor=white)

![Portada del sitio de GOHAN Onigiri](.github/portada.webp)

## Qué hace

- **Pedido en tres pasos**: elegir, acompañar y confirmar, con cantidades, extras y total en colones.
- **Envío por WhatsApp** con el resumen del pedido ya redactado.
- **Pedido que se puede retomar**: un acceso directo conserva las cantidades y el subtotal mientras se navega.
- **Español e inglés** sin recargar ni perder el producto elegido. La preferencia queda guardada.
- **Portada con profundidad 3D** en CSS que se inclina con el mouse en escritorio y con el desplazamiento en el teléfono.
- **Historia, horario y ubicación** del local, con enlaces a mapa, Instagram y Uber Eats.

## Decisiones técnicas

- **Mejora progresiva.** El menú y el pedido funcionan aunque GSAP no cargue o el navegador bloquee el almacenamiento.
- **Sin CDN para el código.** GSAP y ScrollTrigger se sirven desde `js/vendor`.
- **Movimiento que no estorba.** La animación se pausa fuera de pantalla y con la pestaña oculta; el desplazamiento sigue siendo el nativo.
- **Sin compilación.** Son archivos estáticos listos para publicar.

## Tecnologías

| Área | Herramientas |
| --- | --- |
| Interfaz | HTML, CSS y JavaScript |
| Animación | GSAP 3.15 y ScrollTrigger |
| Pruebas | `node:test`, jsdom 29 y css-tree 3 |
| Automatización | GitHub Actions |

## Estructura

```text
├── index.html          Página completa y datos estructurados
├── css/styles.css      Estilos y diseño adaptable
├── js/
│   ├── app.js          Carta, pedido, idiomas y navegación
│   ├── animations.js   Movimiento con GSAP
│   └── vendor/         GSAP y ScrollTrigger
├── images/             Fotografías e ilustraciones
├── scripts/            Revisión estática y copia de GSAP
├── tests/              Pruebas de la interfaz
└── vercel.json         Cabeceras y caché
```

## Ejecutar en local

Requiere Node.js 22.13 o superior y Python 3 para el servidor local.

```bash
git clone https://github.com/bbaltodanodev-lang/gohan-cr.git
cd gohan-cr
npm ci
npm run dev
```

Se abre en `http://127.0.0.1:4060`.

| Comando | Uso |
| --- | --- |
| `npm run check` | Revisa sintaxis, IDs repetidos, anclas y archivos locales |
| `npm test` | Prueba el pedido, los idiomas, el menú móvil y las animaciones |
| `npm run vendor` | Copia GSAP a `js/vendor` después de actualizarlo |

El CSS y el JavaScript se guardan en caché por mucho tiempo: al cambiarlos hay que subir el parámetro `v` de sus enlaces en `index.html`.

## Calidad y accesibilidad

- `npm run check` y `npm test` corren en GitHub Actions con cada push y pull request.
- Las pruebas cubren totales, cambio de idioma, pedido vacío, menú móvil, movimiento reducido y fallos de almacenamiento.
- Enlace para saltar al contenido, cierre con Escape y foco devuelto al botón del menú.
- Respeta `prefers-reduced-motion`.

GSAP se distribuye bajo su [licencia estándar](https://gsap.com/standard-license/).

## Autor

**Bernal Baltodano**, ingeniero de sistemas y desarrollador full stack en Costa Rica.

[Portafolio](https://bbaltodano-portafolio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/bernal-baltodano) · [GitHub](https://github.com/bbaltodanodev-lang)
