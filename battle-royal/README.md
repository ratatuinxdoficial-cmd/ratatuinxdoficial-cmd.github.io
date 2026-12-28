# Ratatuinxd Battle Royal

Juego web 1 VS 1 en primera persona de Leon (RATATUIN-XD), publicado en su GitHub Pages:

https://ratatuinxdoficial-cmd.github.io/battle-royal/

- Arena urbana al atardecer: cielo morado-naranja, ciudad con ventanas encendidas, contenedores de colores con grafiti X, asfalto y neón.
- Contra la máquina (Fácil / Normal / Difícil) o multijugador online con código de sala de 4 letras.
- Multijugador P2P con PeerJS (WebRTC): no necesita servidor propio ni pago. Solo usa el broker público gratuito de PeerJS para conectar a los dos jugadores; la partida va directa entre sus dispositivos.
- Armas: Pistola, Rifle, Escopeta, Francotirador y Cuchillo, con mira. El botón de arma abre un menú para elegir directamente la que quieras (no pasa solo a la siguiente). Granada con daño en área y bomba de humo (con límite y recarga). Sangre roja al impactar. Sonido de disparos sintetizado con WebAudio, seco y potente con eco corto, distinto por arma (sin archivos de audio).
- Rampas subibles a los contenedores con colisión sólida (no se atraviesan por el lado ni por detrás, y bloquean las balas), agacharse con un toque, tienda de ventajas con monedas (sin skins).
- Controles: joystick + arrastrar el dedo para mirar/apuntar (móvil), WASD + ratón (PC).
- Personajes: el niño del vídeo (gorra azul al revés con rosa, pelo rizado, camiseta celeste de rayas) contra una rata (orejas redondas rosas, hocico con nariz rosa, bigotes, dientes y cola larga rosa). Contra la máquina y como anfitrión online eres el niño y el rival es la rata; si te unes a una sala eres la rata y el rival es el niño. En el menú se ven los dos.
- Todo el juego es un solo `index.html`.
