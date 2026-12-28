# Ratatuinxd Battle Royal

Juego web 1 VS 1 en primera persona de Leon (RATATUIN-XD), publicado en su GitHub Pages:

https://ratatuinxdoficial-cmd.github.io/battle-royal/

- Arena urbana al atardecer: cielo morado-naranja, ciudad con ventanas encendidas, contenedores de colores con grafiti X, asfalto y neón.
- Contra la máquina (Fácil / Normal / Difícil) o multijugador online con código de sala de 4 letras.
- Multijugador P2P con PeerJS (WebRTC): no necesita servidor propio ni pago. Solo usa el broker público gratuito de PeerJS para conectar a los dos jugadores; la partida va directa entre sus dispositivos.
- Armas: Pistola, Rifle, Escopeta, Francotirador y Cuchillo, con mira. Selección de armas como Fortnite: barra de 5 casillas siempre visible con rareza por colores (pistola común gris, rifle raro azul, escopeta poco común verde, francotirador épico morado, cuchillo legendario dorado), icono, tecla 1-5 y munición guardada en cada casilla; se toca una casilla o se cambia con teclas 1-5, rueda del ratón, Q o el botón de arma. Armas más reales en primera persona: pistola con corredera y miras, rifle con raíles/punto rojo/cargador curvo/culata, escopeta de corredera de madera con cartuchos, francotirador tipo AWP con visor/cerrojo/bípode y cuchillo de acero con mango de madera; fogonazo en estrella y manos/mangas según el personaje. Granada con daño en área y bomba de humo (con límite y recarga). Sangre roja al impactar. Sonido de disparos sintetizado con WebAudio, seco y potente con eco corto, distinto por arma (sin archivos de audio).
- Rampas subibles a los contenedores con colisión sólida (no se atraviesan por el lado ni por detrás, y bloquean las balas), agacharse con un toque, tienda de ventajas con monedas (sin skins).
- Controles: joystick + arrastrar el dedo para mirar/apuntar (móvil), WASD + ratón (PC).
- Personajes más reales: policía (uniforme azul, gorra con placa, chaleco con «POLICÍA», radio, esposas y botas) contra terrorista (pasamontañas, cinta, camuflaje, chaleco con bolsillos y granadas, mochila y rodilleras), con texturas de piel/tela/camuflaje y brazos y piernas articulados. Contra la máquina y como anfitrión online eres el policía y el rival es el terrorista; si te unes a una sala eres el terrorista y el rival es el policía. En el menú se ven los dos.
- Movimientos estilo Counter-Strike: aceleración, fricción y counter-strafe, velocidad según el arma (cuchillo más rápido, francotirador más lento), hacia atrás más lento, agachado y mira más lentos, control aéreo limitado, zancada con balanceo de cámara y pasos, inclinación al strafear, salto/agachado con caída y aterrizaje, arma con balanceo, lag al girar, retroceso, animación de recarga y de sacar el arma; el rival corre con zancada, se inclina, se agacha con las rodillas flexionadas, salta y apunta con el rifle.
- Todo el juego es un solo `index.html`.

v15 (2026-12-28): HUD estilo Counter Shot Source, pequeno y transparente: radar verde translucido arriba a la izquierda con punto rojo del rival, vida/chaleco abajo a la izquierda sin caja, municion grande abajo a la derecha (30 | 30), botones circulares translucidos, mira verde fina. Sin fila de casillas de armas: un solo boton ARMA abre un menu pequeno translucido para elegir arma y se cierra al tocarla. Arma en primera persona un poco mas grande y baja. Resto tal cual.
