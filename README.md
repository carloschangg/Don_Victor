# Don Victor — Tarjeta digital empresarial

Micrositio single-page (sin scroll, fullscreen) que funciona como tarjeta digital empresarial para **Fiambrería Don Victor** — fiambres, quesos y productos gastronómicos venezolano-argentinos.

Centraliza logo, horarios, ubicación y accesos directos a redes sociales (Instagram, Facebook, WhatsApp) y Google Maps.

## Stack

HTML + CSS + JavaScript vanilla. Sin frameworks, sin build, sin backend.

- **Tipografía:** Playfair Display + Inter (Google Fonts)
- **Iconos:** SVG inline
- **Animaciones:** CSS puras (`floaty` logo, `btnBreathe` botones, `cardIn` entrada)
- **Responsive:** mobile-first con 3 breakpoints (≥720px desktop, ≤720px alto reducido, ≤640px ultra compacto)

## Estructura

```
.
├── index.html      # Toda la tarjeta (HTML + CSS + JS inline)
├── Logo.png        # Logo de la marca
└── README.md
```

## Datos del negocio

- **Dirección:** Riglos 807, CABA, Argentina
- **Horarios:** Martes a Sábado 10:00–20:00 · Domingo y Lunes cerrado
- **Instagram:** [@fiambreriadonvictor](https://www.instagram.com/fiambreriadonvictor)
- **Facebook:** [Fiambrería Don Victor](https://www.facebook.com/share/1Hu6t6pPvJ/?mibextid=wwXIfr)
- **WhatsApp:** [wa.me/message/ICDX73VBNAJLM1](https://wa.me/message/ICDX73VBNAJLM1)

## Desarrollo local

Abrir `index.html` directamente en el navegador. No requiere servidor.

## Deploy

Cualquier hosting estático funciona (Netlify, Vercel, GitHub Pages). Subir los 3 archivos a la raíz.
