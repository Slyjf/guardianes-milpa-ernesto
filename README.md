# 🌽 Guardianes de la Milpa

Juego de defensa de torres hecho con **HTML5 Canvas y JavaScript puro** en un solo archivo `index.html`, sin librerías ni imágenes externas. Tarea *Vibe Coding* del Tema 6 del diplomado de IA.

## De qué trata
Las plagas bajan por la vereda en zigzag de una milpa salvadoreña rumbo al **troje** donde se guarda el maíz. Cada plaga que llega se come mazorcas (empiezas con 20). Coloca defensas en la hierba, gana granos de oro y mejóralas entre oleadas.

**Plagas**
- 🐛 **Gusano cogollero**: pequeño y rápido.
- 🍄 **Tizón**: mancha de hongo lenta y muy resistente.
- 🦗 **Chapulín**: vuela, aparece desde la oleada 6.

**Defensas** (2 mejoras cada una, se venden al 50 %)
- 🐦 **Torogoz guardián**: disparo rápido, poco daño; alcanza a los voladores.
- 💨 **Fumigadora de neem**: daño en área; no alcanza a los voladores.
- 🍯 **Trampa de melaza**: ralentiza.

## Mejoras opcionales
- 👑 **Gusano Madre** (oleada 10): enorme y lento; al morir se parte en 4 gusanos cogolleros.
- 🌧 **Aguacero**: habilidad que ralentiza a todas las plagas durante 5 s y se recarga cada 60 s.

## Cómo se juega
- Elige una defensa abajo y toca una casilla de hierba (no se puede construir en el camino ni encima de otra defensa).
- Toca una defensa para ver su alcance, mejorarla o venderla.
- **Iniciar oleada** (se desactiva mientras hay una en curso), **x2** y **Pausa**.
- 10 oleadas de dificultad creciente. El récord (oleada máxima) se guarda en el navegador.
- Funciona con ratón o pantalla táctil. Atajos: 1, 2, 3 (defensas), espacio (oleada), P (pausa), Esc.

## Detalles técnicos
- Bucle con `requestAnimationFrame` y *delta time*.
- Sonidos generados con Web Audio API.
- Lienzo adaptable a móvil.
- Código comentado en español.

## Publicar
1. Sube esta carpeta a un repositorio **público** de GitHub con `index.html` en la raíz.
2. En Vercel: *Add New → Project*, importa el repositorio, deja *Framework Preset: Other* y pulsa *Deploy*.
