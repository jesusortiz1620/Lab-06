MyLinks - v1 (vibe coding)
Input
Prompt utilizado:
Crea una aplicación web similar a linktree que tenga botones para mis redes sociales y una sección para mi información de perfil.
Output
Stack generado

HTML5 puro
CSS3 (vanilla, sin frameworks)
Sin JavaScript (página estática)

Estilos
Librería o CSS?

CSS vanilla puro embebido en el HTML

Layout:

✅ Responsive - Media query para móviles (<640px)
✅ Centrado - Flexbox en body para centrado vertical y horizontal
✅ Flexbox - Usado para layout principal y disposición de botones
❌ Grid - No utilizado

Colores:

Gradientes: Sí, extensivamente usados

Fondo principal: linear-gradient(135deg, #667eea 0%, #764ba2 100%)
Instagram: linear-gradient(135deg, #f09433, #e6683c, #dc2743, #cc2366, #bc1888)
Email: linear-gradient(135deg, #EA4335 0%, #FBBC05 100%)


Colores sólidos: Sí, para botones específicos

Twitter: #1DA1F2
LinkedIn: #0077B5
GitHub: #333
YouTube: #FF0000


Cantidad: ~15 colores diferentes entre gradientes y sólidos
Paleta: Morado/violeta como tema principal

Animaciones:

fadeIn - Entrada del contenedor (0.6s)
Transiciones hover en botones (0.3s)
Efecto de slide en pseudo-elemento :before de botones
Transform translateY(-3px) en hover
Box-shadow animado en hover

Recursos
Iconos utilizados:

✅ SVG inline - 6 iconos vectoriales personalizados

Instagram (logo completo)
Twitter (pájaro)
LinkedIn (logo)
GitHub (octocat)
YouTube (play button)
Email (sobre)


Todos con viewBox="0 0 24 24" y fill dinámico

Emojis:

✅ Sí - 1 emoji usado

👤 (silueta de persona) como placeholder de foto de perfil



Imágenes:

❌ No se usaron imágenes externas

Lógica
Librería / Framework / Vanilla JS?

❌ Sin JavaScript - Aplicación completamente estática
Solo HTML + CSS
Interactividad mediante pseudo-clases CSS (:hover, :before)

Tokens

Input: 137 caracteres / 4 = ~34 tokens
Output 1 (artefacto HTML): 10,848 caracteres / 4 = ~2,712 tokens
Output 2 (respuesta chat): 1,012 caracteres / 4 = ~253 tokens
Total: 34 + 2,712 + 253 = ~2,999 tokens
