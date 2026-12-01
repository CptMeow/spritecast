<h1 align="center"><img src="docs/banner.gif" alt="SpriteCast" width="100%"></h1>

<p align="center"><b>Entra una ilustración. Sale un personaje de juego.</b><br>
Un generador de sprites 2D para Claude Code, isométricos o de scroll lateral: caminatas en 8 direcciones, acciones y pixel art<br>
con el ángulo de cámara de tu juego, una sombra 3D bajo cada fotograma, los props que van a su lado -<br>
y, sin Tripo ni un modelo 3D de cada uno, personajes, monstruos y gente del pueblo dibujados sobre el maniquí 3D de SpriteCast.</p>

<p align="center"><a href="https://github.com/Sunghwan0112/spritecast/stargazers"><img src="https://img.shields.io/github/stars/Sunghwan0112/spritecast?style=social" alt="GitHub stars"></a></p>

<h2 align="center">🆕 Ahora se dibuja sobre un maniquí 3D</h2>

<p align="center"><img src="docs/levelup.gif" alt="Un maniquí 3D liso camina y blande un palo magenta, junto a Rain Girl dibujada tres veces sobre él al subir de nivel - impermeable y paraguas, caballera, caballera superior - cada movimiento igual" width="100%"></p>

<p align="center"><b>La gran actualización (0.32).</b> Cada movimiento se dibuja sobre el propio maniquí 3D de SpriteCast - sin Tripo, sin un modelo 3D de tu personaje.<br>
El modelo de imagen sigue la pose del maniquí <b>y sus proporciones</b> - su altura, el largo de sus extremidades, su complexión - así que el maniquí decide la forma de tu personaje y cómo se mueve.<br>
Por eso el maniquí es lo más importante, y cada uno se hace con cuidado.<br>
Un paseo, cualquier movimiento de Mixamo (ataques, un saludo), una espada en la mano, las poses entre dos movimientos, la estela de un golpe - directo a Godot, Phaser, Unity y Aseprite.<br>
<b>Un juego de guías, tantos aspectos como quieras:</b> Rain Girl sube de nivel - armadura nueva, espada más larga - y cada movimiento sigue igual.</p>

<p align="center"><img src="docs/anime-wave.gif" alt="Una joven con vestido celeste, estilo anime, entra caminando, se gira hacia nosotros al detenerse y levanta el pulgar - dibujada sobre el maniquí de mujer" width="72%"><br><i>Una mujer con vestido de verano, en un estilo anime actual, sobre el maniquí de mujer: su paseo, luego un giro hacia nosotros al detenerse y un pulgar arriba - <b>dibujada sobre movimientos libres CC0</b> (Universal Animation Library de Quaternius) unidos en uno con <code>compose.py</code>, enderezados y apoyados en el suelo al trasladarlos. Los movimientos de Mixamo se pueden seguir usando, pero la mayoría ya se hace solo con la skill: el trabajo va más rápido. El giro y el pulgar son 4 fotogramas cada uno (una hoja cada uno, $0.12), elegidos en <code>bodyedit.py</code>.</i></p>

<p align="center"><b>¡Gracias a <a href="https://quaternius.com">Quaternius</a>!</b> Su Universal Animation Library 1 y 2, libre (CC0), viene ahora incluida en <code>skills/spritecast/motions</code>: paseos, esperas, combate, granja y más, lista para usar. Si te sirve, apoya a Quaternius en <a href="https://www.patreon.com/quaternius">Patreon</a>.</p>

<p align="center"><img src="docs/rain-girl-fight.gif" alt="La chica de la lluvia en guardia, cortando, un combo con salto y un disparo a dos manos" width="72%"><br><i>La chica de la lluvia luchando con movimientos gratuitos: una guardia, el ataque y el combo de espada de Quaternius horneados en uno con <code>compose.py</code> para que cada corte vuelva a la guardia, y luego un disparo con la pistola incluida (<code>props/pistol.glb</code>, hecha con Tripo) sujeta con las dos manos. El corte amarillo y el fogonazo son los nuevos efectos suaves; la boca del cañón se marcó en los fotogramas dibujados en <code>bodyedit.py</code>.</i></p>

<p align="center"><b>Revísalo a ojo y arréglalo sin volver a dibujar.</b> Un modelo de imagen puede dar de vez en cuando un fotograma raro en un movimiento. <code>bodyedit.py</code> reproduce toda la secuencia, un movimiento tras otro, y te deja quitar un fotograma, copiarlo, cambiar el orden, ajustar las proporciones y borrar el blanco sobrante, viendo el resultado al instante.<br>Casi siempre no hay nada que arreglar; cuando lo hay, lo ves y lo corriges aquí en lugar de pagar otro dibujo. El proceso ya iguala automáticamente, hasta cierto punto, las cabezas entre movimientos; si una sigue sin cuadrar, o las piernas o el torso salen de otro largo que en la hoja anterior, también se ajustan aquí: no es mucho trabajo, y con las nuevas versiones de GPT Image las proporciones probablemente se mantendrán mejor de una hoja a otra.<br><img src="docs/bodyedit.png" alt="bodyedit.py: los fotogramas del paseo, el orden de reproducción con mover, copiar y quitar, y todos los movimientos encadenados" width="80%"></p>

<p align="center"><img src="docs/lizard-walk.gif" alt="Un maniquí gris de lagarto con las patas de colores camina por un prado soleado, y detrás lo sigue un varano dibujado sobre él" width="100%"><br><i><b>Nuevo en 0.33: un lagarto.</b> Patas abiertas a los lados, cola larga, el cuerpo ondulando en S - ajustado al diseño (aquí un varano: patas x1,2, cuerpo x1,16).</i></p>

<p align="center">Maniquíes hoy: un hombre, una mujer, un niño, una niña, un niño pequeño, un animal de cuatro patas que se ajusta a cualquier complexión y un lagarto. <b>Vendrán más tipos, uno a uno.</b></p>

<p align="center">
<a href="#lo-que-puedes-hacer">Lo que puedes hacer</a> ·
<a href="#personajes-que-caminan">Personajes</a> ·
<a href="#sin-tripo-un-andar-sobre-el-maniquí-3d-de-spritecast">Sin Tripo</a> ·
<a href="#un-juego-de-scroll-lateral-una-orientación-y-monstruos-dibujados-en-2d">Scroll lateral</a> ·
<a href="#pixel-art-tamaño-arcade">Pixel art</a> ·
<a href="#props-y-escenario">Props</a> ·
<a href="#instalación">Instalación</a> ·
<a href="#preguntas-frecuentes">Preguntas frecuentes</a> ·
<a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.pt-BR.md">Português</a>
</p>

![GPT solo: una dirección, siempre la misma pierna delante, sin sombra. SpriteCast: el mismo personaje caminando en ocho direcciones sobre el suelo del juego, cada una con su sombra; una fila de acciones a partir del mismo 3D, el golpe lanzando agua; en pixel art; y para un juego de scroll lateral, un lobo de piedra, un ciervo, un guardia, una herbolaria, la heroína y un lagarto, cada uno andando junto al maniquí sobre el que se dibujó](docs/hero.es.gif)

<p align="center"><i>El mismo modelo de imagen, la misma hoja de personaje. Izquierda: lo que salió al pedirle a GPT una caminata. Derecha: lo que aporta el 3D.<br>Abajo: las criaturas y la gente de un juego de scroll lateral - la heroína también -, cada una junto al maniquí liso sobre cuyo andar se dibujó.</i></p>

![un carrito de ramen callejero como modelo 3D desde cuatro lados, y esos mismos cuatro lados como sprites en pixel art junto al pequeño personaje en píxeles](docs/pixel-props.es.png)

<p align="center"><i>Y cosas, no solo personas: cualquier objeto en pixel art, desde cualquier lado, a la escala del personaje. <a href="#props-en-pixel-art-cualquier-objeto-desde-cualquier-lado">Cómo</a>.</i></p>

```
claude plugin marketplace add Sunghwan0112/spritecast
claude plugin install spritecast@spritecast
```

Luego solo pide: *"Aquí está mi personaje (hero.png). Haz que camine en 8 direcciones."*
**Para probarlo gratis, sin clave**, pídele a Claude *"prueba SpriteCast"*.

Un modelo de imagen (el de OpenAI, con tu propia clave) hace el dibujo. El cuerpo, el movimiento, el ángulo y la sombra salen del 3D, así que
cada fotograma es la misma persona, y de verdad camina.

**Todo con el mismo ángulo.** Lo que hace que un juego isométrico parezca hecho por IA rara vez es un sprite malo: son cosas vistas desde cámaras distintas, una al lado de otra. Un personaje dibujado desde arriba, de pie sobre una baldosa cuadrada puesta plana, junto a un corazón y una poción de frente sacados de un pack de iconos. Dibuja todo con la misma vista iso y la misma luz - el personaje, los árboles y el suelo, y también el corazón y la poción que recoge, cada uno desde su propio modelo 3D con su sombra - y el juego deja de parecer un collage. (Lo que va pegado a la pantalla, como sus corazones arriba, puede quedar de frente: dibujado desde el mismo corazón 3D.)

![la misma escena: a la izquierda el juego antes - una baldosa de hierba cuadrada y un corazón y una poción de frente de un pack de iconos; a la derecha ahora - un prado 3D, y el corazón y la poción hechos con modelos 3D al ángulo del juego, con sus sombras](docs/one-angle.png)

<a name="cost"></a>Gratis y MIT: pagas a OpenAI y a Tripo directamente (1 crédito de Tripo = $0.01), al autor no le llega nada, y cada paso de pago muestra su coste y espera tu OK. Un personaje que camina cuesta unos **$3** con su propio modelo 3D - o unos **$0.55** dibujado sobre el maniquí 3D de SpriteCast, sin Tripo -, un objeto unos centavos y un monstruo de un juego de scroll lateral unos **$0.18**; las guías 3D, el acabado, el suelo (un prado, un camino, charcos), las sombras 3D, las transparencias, las poses de criaturas, el viento, la exportación a Phaser y Godot y la prueba no cuestan nada.

<details><summary>lo que cuesta cada cosa</summary>

| | das | recibes | aprox. |
|---|---|---|---|
| **Un personaje que camina** | una ilustración | un paseo en 8 direcciones, vistas de pie, una sombra por fotograma | **$2.9** (dibujo $2.1 + Tripo $0.75) |
| **Un personaje que camina, sobre un maniquí 3D** | una descripción y una imagen de tu juego | un andar en 8 orientaciones visto desde arriba (o de lado), dibujado sobre el maniquí 3D de SpriteCast, sin hacerle un modelo 3D propio | **$0.54** ($0.06 el diseño + $0.06 por orientación) |
| **Otra acción** | un nombre (Tripo: rápido) o un FBX de Mixamo (más natural) | correr, saltar, cortar, lanzar... en 8 direcciones | **$0.8-1.5** por acción (dibujo $0.7-1.4 + Tripo $0.10; un FBX: gratis) |
| **Pixel art** | un personaje que camina | sprites de unos 100 px de alto | **$1.35** un paseo en 8 direcciones ($0.075 por hoja) |
| **Un animal** | una ilustración | un paseo a cuatro patas en 8 direcciones | **$2.8** (dibujo $2.5 + Tripo $0.30) |
| **El protagonista de un juego de scroll lateral** | una ilustración | un andar y la vista de pie vistos de lado (se dibuja una orientación, la otra es su espejo), sus acciones | **$1.1** (dibujo $0.33 + Tripo $0.75), cada acción ~$0.3 |
| **Un monstruo o alguien del pueblo de un juego de scroll lateral** | una descripción y una imagen de tu juego | un diseño, un andar dibujado sobre las poses de un maniquí, una hoja de cuatro momentos (recibir un golpe, deshacerse) | **$0.18** ($0.06 por imagen; sin modelo 3D propio) |
| **Sentarse** | un personaje que camina | sentado en 8 direcciones, sobre tus objetos | **$0.22** (cuatro direcciones: $0.11) |
| **Un objeto o un NPC en pose** | una descripción | un sprite, su sombra, su ancla | **$0.08** (+ $0.09 por dirección extra) |
| **Un objeto en pixel art** | una descripción | sprites desde cada lado, a la escala del personaje pixel | **$0.28** por un lado (Tripo $0.20 + $0.08 por lado) |

Son las cifras que cada script muestra antes de gastar; las facturas han salido un poco por debajo (el dibujo de un objeto: $0.068).

</details>

**¿Sin clave de API? Dibuja a mano en la app de ChatGPT.** `pixelart.py CHAR.json --manual` (o `SPRITECAST_DRAW=manual` para cualquier paso) no llama a la API y no cuesta nada: cada hoja se vuelve una tarea en una página local (127.0.0.1:8790) que muestra qué enviar. En un chat nuevo de ChatGPT (el plan gratuito sirve, dentro de sus límites) envías dos mensajes: primero las imágenes de referencia, a las que solo responde «ready», y luego la guía con el prompt. Guardas la respuesta y se toma sola de tu carpeta de Descargas. Probado con el paseo de la chica de la lluvia: con la guía sola, el mismo personaje en los 8 fotogramas; enviando antes las referencias (3 fotogramas) salieron también los botones del impermeable. Sigue siendo algo más sencillo que con la API, y puede que haya que redibujar uno o dos fotogramas.

## Lo que puedes hacer

![un guardia del castillo caminando en 8 orientaciones visto desde arriba, cada una junto al maniquí liso sobre cuyo andar se dibujó, cada uno con su sombra](docs/mannequin-walk.gif)

<p align="center"><b><a href="#sin-tripo-un-andar-sobre-el-maniquí-3d-de-spritecast">Sin Tripo</a></b>: un andar en 8 orientaciones dibujado sobre el maniquí 3D de SpriteCast a partir de un diseño, unos $0.55, sin hacer un modelo 3D del personaje.</p>

| | |
|---|---|
| ![caminando en 8 orientaciones](docs/character-walk.gif) | ![corriendo, saltando y dando tajos con un paraguas](docs/actions.gif) |
| **[Una caminata en 8 orientaciones](#personajes-que-caminan)** a partir de una ilustración, una sombra por fotograma | **[Acciones](#más-acciones-correr-saltar-dar-tajos)**: correr, saltar, dar un tajo, o cualquier clip de Mixamo |
| ![sprites en pixel art lanzando bolas de nieve en cinco direcciones sobre un suelo isométrico](docs/pixel-throw.gif) | ![un gato atigrado naranja con impermeable amarillo caminando en 8 orientaciones](docs/animal-walk.gif) |
| **[Pixel art](#pixel-art-tamaño-arcade)**, de unos 100 px de alto, con cosas que se sostienen y se lanzan | **[Animales de cuatro patas](#animales-de-cuatro-patas)**, sin comprar un rig |
| ![la chica de la lluvia sentada en diez asientos distintos](docs/seats.png) | ![guía → sprite](docs/showcase.png) |
| **[Sentarse](#sentarse)** en tus props, con el reposabrazos que queda delante de ella calculado en 3D | **[Props](#props-y-escenario)** a su tamaño real, todos en un mismo suelo |
| ![una silla pavo real de ratán en pixel art bajo el sol, un día gris, una bombilla desnuda, una lámpara delante y detrás y una luz grande arriba, sobre un suelo de roble iluminado por cada una - cada sombra horneada desde su modelo 3D, el tejido dejando pasar la luz](docs/indoor-shadows.png) | ![un árbol en pixel art desde dos lados meciéndose con el viento - grupos de hojas moviéndose un píxel cada vez, el tronco quieto, una ráfaga inclinando la copa - y los mismos grupos en colores, sacados de su modelo 3D](docs/sway.gif) |
| **[Sombras horneadas desde el modelo 3D](#light-shadow-wind)**: el sol, un día gris o una lámpara que colocas tú | **[Viento en las hojas](#light-shadow-wind)**, rama a rama, desde el mismo modelo |
| ![un juego de scroll lateral: la niña de la lluvia en la puerta del castillo con un guardia y una herbolaria, un lobo de piedra en el adarve, una nube de tormenta sobre una pasarela de madera](docs/side-game.png) | ![un lobo de piedra, un jabalí y un ciervo andando, cada uno a su paso](docs/creature-walk.gif) |
| **[Un juego de scroll lateral](#un-juego-de-scroll-lateral-una-orientación-y-monstruos-dibujados-en-2d)**: se dibuja una orientación, la otra es su espejo | **[Monstruos y personas dibujados en 2D](#un-juego-de-scroll-lateral-una-orientación-y-monstruos-dibujados-en-2d)** sobre el andar de un maniquí, sin un modelo 3D para cada uno |

## Cosas que puedes pedir

- *"Aquí está mi personaje (hero.png). Haz que camine en 8 direcciones."*
- *"Añade correr y saltar. Y un lanzamiento: aquí tienes un clip de Mixamo (Throw.fbx); ponle una bola de nieve en la mano."*
- *"Nuestro juego es pixel art. Haz que camine y lance como sprites en píxeles, de unos 96 px de alto."*
- *"Haz que se siente, y ponla en este sillón."*
- *"Haz un NPC tendero, un anciano con una chaqueta de punto marrón, en cuatro direcciones."* (una figura en pose: basta con una descripción)
- *"Haz una estantería isométrica, de 1.8 m de alto, llena de libros, en el estilo cozy."*
- *"Estamos haciendo un juego de scroll lateral. Haz que camine y ataque vista de lado."*
- *"Haz un lobo, un jabalí y un guardia del pueblo para él, sin un modelo 3D para cada uno."*
- *"Aquí tienes un prop de mi juego (props/barrel.png). Haz una caja a juego en ese estilo."*

## Por qué funciona

Un modelo de imagen no puede mantener un cuerpo y una pose de un fotograma al siguiente. Si le pides una caminata con palabras, te da ocho dibujos bonitos
que no caminan: la parte izquierda de la imagen de arriba, tal como salió:

| GPT solo | SpriteCast |
|---|---|
| la misma pierna delante en los ocho fotogramas | las piernas salen de una caminata 3D |
| los brazos se sacuden al azar | los brazos se balancean contra las piernas |
| la cámara a la altura de los ojos | la cámara de tu juego (30° hacia abajo por defecto) |
| sin sombra | la propia sombra del cuerpo 3D, fotograma a fotograma |

Así que SpriteCast nunca se lo pide. **El 3D hace el movimiento; el modelo de imagen solo vuelve a dibujar** cada fotograma renderizado con el aspecto
de tu ilustración. Después, cada dibujo se ajusta de nuevo sobre su render y se compara con él: un fotograma dibujado en otra pose se marca y se puede
volver a dibujar, nunca se fuerza para que encaje. Los props funcionan igual, con bloques a tamaño real en lugar del rig.

## Hecho con SpriteCast

Dos juegos pequeños hechos como ejemplo, cada uno en más o menos un día, con todas sus imágenes hechas con SpriteCast: para mostrar lo que puedes construir con él.

### Rain Girl: pixel art isométrico

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl/"><img src="docs/rain-girl-play.gif" alt="Rain Girl: una niña con impermeable amarillo entre árboles, rocas y arbustos en pixel art, con monstruos de fuego rojos, verdes y morados y suelo en llamas" width="100%"></a></p>

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl/"><b>▶ Juégalo en el navegador</b></a> &nbsp;·&nbsp; <a href="https://github.com/Sunghwan0112/rain-girl">el código del juego</a><br>Sin instalar nada y sin cuenta.</p>

<p align="center"><i>Rain Girl, un pequeño juego de acción en pixel art: una niña con impermeable amarillo apaga monstruos de
fuego con el agua de su paraguas antes de que arda el bosque.</i></p>

- **La niña.** Una ilustración; un modelo de Tripo con esqueleto, renderizado con la cámara del juego (2:1, 30° hacia abajo): caminar
  con el paraguas, el golpe y de pie, en las cuatro direcciones diagonales (`"facings": 4`), cada fotograma redibujado como pixel art de
  96 px. El agua que lanza es el efecto del golpe, renderizado en 3D y dibujado igual; el bucle de pie es `idleclip.py`.
- **El bosque.** Siete objetos - un árbol, un árbol medio quemado, un árbol quemado, un arbusto, un tocón quemado, una roca, setas -
  cada uno un modelo de Tripo renderizado desde cuatro lados a la escala de la niña (74 px por metro: un árbol de 2,4 m mide unos
  175 px) y dibujado como pixel art: 28 sprites. El juego muestra cada objeto desde un lado al azar; un árbol que arde pasa a medio
  quemado y luego a quemado, desde el mismo lado.
- **Una sola luz, ningún sombreado a mano.** Los 28 reciben la luz desde arriba a la derecha, como sus guías 3D. Abajo, cada lado de
  cada objeto:

<details><summary>los 28 sprites sobre la hierba del juego</summary>

![los 28 sprites sobre la hierba del juego: cuatro lados de un árbol, un árbol medio quemado, un árbol quemado, un arbusto, un tocón, una roca y setas, todos iluminados desde arriba a la derecha](docs/rain-girl-props.png)

</details>

- **El combo.** Dos movimientos de Mixamo de una misma serie - un tajo hacia abajo y un revés giratorio - llevados a su rig, el hachazo
  convertido en un tajo de espada en arco, el segundo empezando en la última pose del primero (`motion.py`), dibujados como pixel art en
  cuatro direcciones, con agua que se desvanece al doble de su altura. Pulsa otra vez durante el tajo y sigue el revés: un anillo a su alrededor tan ancho como su alcance.
- **Los efectos.** Golpes, fuegos apagados, bolas de fuego en vuelo y al chocar, objetos recogidos y los anillos del revés son efectos de
  [PVFX Foundry](https://nerijs.itch.io/pvfx-foundry) (CC0), que ahora viene con SpriteCast: 253, y `fxpack.py` para encontrar uno y exportarlo
  al tamaño y en los colores de tus sprites. Un anillo a su alrededor se corta por la mitad: la mitad lejana detrás de ella, la cercana delante.

![Rain Girl de cerca: el tajo hacia abajo y el revés giratorio con su anillo de agua, agua estallando en los monstruos de fuego, sus bolas de fuego volando, una poción y un corazón recogidos](docs/fx-in-game.gif)

<details><summary>32 de los 253 efectos que vienen con SpriteCast</summary>

![32 de los 253 efectos que vienen con SpriteCast: salpicaduras, golpes, fuego, explosiones, hielo, rayos, sagrado, sombra, arcano, naturaleza, viento, estelas de espada, una bola de fuego en vuelo, objetos](docs/fx-pack.png)

</details>

- Más - una sola paleta, la niña oscureciéndose a la sombra de los árboles, la cobertura que para una bola de fuego, el viento: [cómo se hizo](docs/guide/rain-girl.md) (en inglés).

### The Castle Wall: un juego de scroll lateral

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl-castle-wall/"><img src="docs/castle-wall-play.gif" alt="The Castle Wall: la niña de la lluvia en la puerta del castillo con un guardia y una herbolaria, un lobo de piedra en el adarve, una nube de tormenta sobre una pasarela de madera, lluvia" width="100%"></a></p>

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl-castle-wall/"><b>▶ Juégalo en el navegador</b></a> &nbsp;·&nbsp; <a href="https://github.com/Sunghwan0112/rain-girl-castle-wall">el código del juego, y cómo se hizo cada imagen</a><br>Sin instalar nada y sin cuenta.</p>

La misma niña en un mundo pintado de scroll lateral: caza lo que la lluvia ha despertado en la muralla de un castillo, ronda tras
ronda, cada una más difícil que la anterior. Así se hicieron sus imágenes:

| | cómo |
|---|---|
| **La protagonista** - andar, dos cortes con agua, un salto, un corte en el aire, una escalera, un agarre; recibir un golpe, agotada | su diseño sobre el maniquí de niña (`creature.py`), en tres aspectos según sube de nivel - las mismas guías dibujadas tres veces; los dos últimos dibujados en 2D a partir de su imagen de pie |
| **Cinco monstruos** - un lobo de piedra, un jabalí, un ciervo, un charco, una nube de tormenta | un diseño cada uno, un andar sobre el maniquí ajustado a él, una hoja para cuando recibe un golpe (`creature.py`) |
| **Tres personas del pueblo** - un guardia, una herbolaria, un niño | lo mismo, sobre el hombre, la mujer y el niño calvos |
| **El escenario** - la muralla, el cielo, las colinas lejanas, el suelo, escaleras, pasarelas | pintado en 2D; la muralla y los faroles, dibujados sobre sus propios modelos 3D vistos como los personajes |

Todos van sobre el maniquí - la protagonista, los monstruos y la gente del pueblo - dibujados a 8 fotogramas por hoja, el valor por defecto, sin problemas: andares en un sentido y movimientos que no giran.

Ni la protagonista, ni los monstruos, ni la gente del pueblo tienen un modelo 3D propio; cómo se dibujaron: [Un juego de scroll lateral](#un-juego-de-scroll-lateral-una-orientación-y-monstruos-dibujados-en-2d).

## Personajes que caminan

Hay dos formas de hacer un andar: **sobre el maniquí 3D de SpriteCast** - sin hacer un modelo 3D del personaje, sin Tripo, unos $0.55 por 8
orientaciones ([abajo](#sin-tripo-un-andar-sobre-el-maniquí-3d-de-spritecast)) - o **con su propio modelo 3D** hecho con Tripo, unos $3: lo que necesita un personaje que va a llevar un
arma y atacar.

![una ilustración → 3D → fotogramas dibujados → una caminata en 8 orientaciones](docs/character.es.png)

Dale una ilustración de un personaje (de frente, erguido, sin pose) y obtienes una caminata en 8 orientaciones (8 fotogramas cada una) y 8 vistas en reposo, con el aspecto de esa
ilustración. El movimiento sale del 3D ([por qué](#por-qué-funciona)):
1. Se dibuja un turnaround a partir de la ilustración.
2. [Tripo](https://www.tripo3d.ai) hace el modelo 3D a partir de él, le pone un rig y le da una caminata y un idle.
3. La caminata se renderiza con la cámara del juego (gratis), cada fotograma con la propia sombra del cuerpo 3D, aplastada contra el suelo
   en la dirección de la luz.
4. El modelo de imagen dibuja sobre los renders, 4 fotogramas por llamada. Primero se dibuja el frente y todas las demás orientaciones lo siguen, así
   sigue siendo la misma persona.
5. Cada fotograma se ajusta de nuevo sobre su render, se estabiliza el tamaño de la cabeza y se limpian los bordes. Obtienes tiras, una sombra por fotograma
   (los pies la tocan, un pie levantado proyecta la suya) y un ancla.

```
$PYTHON skills/spritecast/scripts/charpipe.py turnaround hero.json --yes   # then 3d (model, rig, renders) and draw (then finish, preview by themselves)
```
Por defecto se dibujan las ocho orientaciones. Un diseño que es igual por ambos lados puede usar `"mirror": true` para voltear las orientaciones oeste
a partir de las este (cada una con su propia sombra): unos $0.66 menos, ~$1.4 de dibujo en vez de $2.1.
O `"facings": 4`: solo las cuatro diagonales (sureste, suroeste, noreste, noroeste), más o menos la mitad del dibujo (un paseo: ~$1 en vez de ~$2; en pixel art ~$0.7 en vez de ~$1.35) - o `"facings": "cardinal"`: solo sur, este, norte y oeste, para un juego que se mueve arriba, abajo, a izquierda y derecha. En los dos casos el personaje sigue caminando en las ocho direcciones: el personaje exportado muestra la orientación dibujada más cercana en cualquiera de las ocho y la mantiene, así que caminar en línea recta de lado no parpadea.

Con tu propio GLB con rig (`"rig_glb"`), salta directamente a `render`. Lo que cuesta un personaje: [la tabla de arriba](#cost).

Más opciones (varios atuendos, el vídeo de vista previa, Meshy, el personaje de ejemplo con su esqueleto): [docs/guide/characters.md](docs/guide/characters.md#walking-characters) (en inglés).

### Sin Tripo: un andar sobre el maniquí 3D de SpriteCast

![un guardia del castillo caminando en 8 orientaciones visto desde arriba, cada una junto al maniquí liso sobre cuyo andar se dibujó, cada uno con su sombra](docs/mannequin-walk.gif)

SpriteCast trae maniquíes 3D lisos: un hombre, una mujer, un niño y un perro, calvos y grises, con el brazo derecho (en el perro, la pata
delantera derecha) en rojo y la pierna derecha en amarillo, el brazo izquierdo en azul y la pierna izquierda en verde. `creature.py` renderiza caminando, con la cámara del juego, el que nombra tu descripción (gratis), y el modelo de
imagen dibuja tu personaje sobre sus poses: un diseño y luego una imagen por orientación. Sin Tripo y sin hacer un modelo 3D del personaje: un andar
en 8 orientaciones cuesta unos $0.54.

```
$PYTHON skills/spritecast/scripts/creature.py mannequin guard.json   # gratis: el maniquí caminando, una guía por orientación; luego design y walk (primero una orientación: --only south-east)
```
- `"view": "above"`: 8 orientaciones (o 4) vistas desde arriba, para un juego isométrico o cenital. `"view": "side"` (por defecto): una
  orientación para un juego de scroll lateral ([abajo](#un-juego-de-scroll-lateral-una-orientación-y-monstruos-dibujados-en-2d)).
- Pixel art: no sobre el maniquí - haz el modelo 3D propio del personaje con Tripo (abajo).
- El guardia de arriba se dibujó a partir de un solo diseño visto de lado: el mismo hombre en las ocho orientaciones - su capa, sus hebillas
  y sus llaves -, las del norte de espaldas. Cada fotograma trae un ancla (el suelo bajo él) y cuánto avanza en un paso, así que los pies
  no resbalan - y su **sombra**: la sombra 3D del propio maniquí, renderizada con un sol más grande (4,5°) para que sea nítida a sus
  pies y se abra suave más lejos - su capa y su pelo, que el maniquí calvo no tiene, quedan dentro de esa suavidad. Es suave porque la forma del
  personaje no es la del maniquí; para una sombra más nítida que siga al personaje exactamente, haz su propio modelo 3D con Tripo desde el
  principio - aunque no estamos seguros de que una sombra importe tanto.
- **El tamaño del sol** (`"sun_disc"`, su radio en grados, **4,5° por defecto**): si la silueta del personaje se parece a la del maniquí (ropa ceñida, pelo corto), basta un sol
  más pequeño - `"sun_disc": 2`, o el 0,27 del sol real - y la sombra sale más nítida. Abajo, una misma sombra en cuatro tamaños: arriba
  la del maniquí, debajo el guardia con su capa - a 0,27° la sombra es la del maniquí calvo; a 4,5° (por defecto) la capa queda dentro.

  ![la sombra del mismo fotograma de andar con un sol de 0,27, 2, 4,5 y 8 grados de radio: arriba bajo el maniquí, abajo bajo el guardia con capa - la sombra nítida del sol pequeño es la del maniquí calvo, la de 4,5 grados es lo bastante suave para contener la capa](docs/shadow-sun-sizes.png)

**Cuándo hacer su propio modelo 3D: pixel art.** El maniquí es para sprites pintados - de lado o desde arriba, un arma en la mano, ataques
de Mixamo. Para pixel art, de lado o desde arriba, haz el modelo 3D propio del personaje con Tripo ([arriba](#personajes-que-caminan)) y
dibújalo con `pixelart.py` - nuestro juego [Rain Girl](https://sunghwan0112.github.io/rain-girl/) se hizo exactamente así. Reducido a
píxeles de sprite, el maniquí le deja al modelo de imagen demasiado poco que seguir: lo que sostiene queda en una línea de un píxel (en una
prueba el 3D levantaba el paraguas hacia delante y tres fotogramas de ocho lo dibujaron colgando), y las piernas de un andar salieron mal.

<details><summary>pixel art hecho sobre el modelo 3D propio del personaje: Rain Girl con su paraguas en cuatro orientaciones</summary>

![Rain Girl caminando en pixel art en cuatro orientaciones vistas desde arriba, con el paraguas en la mano y la sombra de su propio modelo 3D - dibujada sobre su modelo de Tripo, como en el juego](docs/pixel-iso-tripo.gif)

</details>

### Animales de cuatro patas

El rig de Tripo para animales de cuatro patas camina mal (sin columna, con los hombros colgando del cuello), así que un animal no lleva un rig comprado.
Con `"kind": "animal"` basta con el modelo 3D (Tripo, ~30 créditos): su esqueleto se deduce de la malla (las patas, el
lomo, la cabeza, la cola y hacia dónde mira), camina con el paso de un gato o de un perro, y recibe el mismo dibujo, ajuste y
sombras 3D que una persona.

El turnaround se dibuja a cuatro patas, cada pata separada de las demás, la cola estirada hacia atrás; ropa, solo ajustada (un chaleco de punto, no una
capa ni una bufanda: todo lo que cuelga se mueve con la pata más cercana). Revisa los renders antes de dibujar: cuatro patas, la cabeza hacia delante, la cola
detrás. Si al modelo de Tripo le sale una pata de más, hazlo de nuevo o usa Meshy (`"modeler": "meshy"`).

<details><summary>un gato atigrado naranja con impermeable amarillo caminando en 8 orien…</summary>

![un gato atigrado naranja con impermeable amarillo caminando en 8 orientaciones](docs/animal-walk.gif)

</details>

El gato está en [`examples/tabby_cat`](examples/tabby_cat): un atigrado naranja con un pequeño impermeable amarillo (el de la chica), su diseño,
turnaround, spec, tiras, sombras y hoja: 30 créditos de Tripo y unos $2.5 de dibujo, incluidos los redibujados y las pruebas de diseño. Sus
fotogramas se ajustan a sus renders con 0.76-0.97 (noreste y noroeste mezclados fotograma a fotograma con `"mix"`, ver reference/character.md).

### Un juego de scroll lateral: una orientación, y monstruos dibujados en 2D

Para un juego de plataformas o un RPG visto de lado, `"view": "side"` pone la cámara a la altura de los ojos, justo de lado. Se dibuja
UNA orientación - caminando hacia la derecha - y la otra es su espejo: un andar y la vista de pie son 3 hojas (~$0.33) donde ocho
orientaciones piden 18. Por defecto el cuerpo está girado 45° hacia quien mira, así se ven los dos ojos y un golpe que cruza el cuerpo no
queda escondido detrás (`"turn": 0` para un perfil estricto). Las acciones funcionan como antes: un corte con su agua, un salto (`"air"`), una escalera que se sube de
espaldas (`"face": "away"`).

**Los monstruos, los animales y la gente del pueblo no necesitan un modelo 3D cada uno.** `creature.py` dibuja un diseño con el
aspecto de una imagen de tu juego, y luego su andar sobre las poses de un **maniquí** liso que viene con SpriteCast - un perro
gris, o un hombre, una mujer o un niño calvos, con las extremidades cercanas en rojo y amarillo y las lejanas en azul y verde - y cualquier otra cosa
que haga (recibir un golpe, deshacerse, un salto) como una hoja de cuatro momentos dichos con palabras. Unos $0.06 por imagen.

- **Una criatura de cuatro patas.** Primero se estira el maniquí del perro hasta el largo de pata, el fondo de cuerpo y el cuello
  del propio diseño (gratis). Dibujados sobre el perro tal cual, un jabalí y un ciervo salieron con patas de perro; ajustado, cada
  uno conservó su complexión. Los 8 fotogramas de un lobo de piedra salieron a menos de 3 px del lugar del maniquí.
- **Una persona.** El diseño se dibuja de pie como está el maniquí, y luego andando sobre sus poses. Un guardia con capa y una
  herbolaria con falda conservaron hebillas, llaves y trenza en los 8 fotogramas.
- **El pixel art** no se dibuja sobre el maniquí: haz el modelo 3D propio del personaje con Tripo ([por qué](#sin-tripo-un-andar-sobre-el-maniquí-3d-de-spritecast)).
- **En el juego** el fotograma del andar se lee de la distancia recorrida (`step` px por paso completo), así las patas y los pies
  no resbalan.

<details><summary>un jabalí y un ciervo: el diseño, el andar dibujado sobre el perro tal cual, y sobre el perro con sus proporciones</summary>

![un jabalí y un ciervo: el diseño, el andar dibujado sobre el perro tal cual (patas de perro), y sobre el perro con sus proporciones](docs/creature-fit.png)

![un lobo de piedra, un jabalí y un ciervo andando, cada uno a su paso](docs/creature-walk.gif)

![un maniquí calvo de hombre y otro de mujer andando, y un guardia con capa y una herbolaria dibujados sobre sus poses](docs/people-mannequin.png)

</details>

Lo que se apoya con las patas hacia los lados ya tiene maniquí: un lagarto (`"mannequin": "lizard"`, ajustado al largo de pata y al
fondo de cuerpo del diseño, como el perro). Las ocho patas de una araña, todavía no.

**¿Un maniquí o su propio modelo 3D?** Como con cualquier personaje: [cuándo hacer su propio modelo 3D](#sin-tripo-un-andar-sobre-el-maniquí-3d-de-spritecast).
Detalles: [reference/creature.md](skills/spritecast/reference/creature.md).

**El escenario visto de lado también se dibuja sobre un modelo 3D.** La muralla que hay detrás es un prop: un modelo de Tripo hecho
con palabras, renderizado de lado y a nivel (`"camera": {"pitch": 6, "yaw": 90}`) e iluminado, y luego dibujado encima. Dibujada sobre
bloques grises vistos desde 12° de altura, sus partes de arriba salieron como suelos anchos - vistas desde arriba junto a personajes
vistos de lado; sobre bloques grises a 6° salió plana (una guía sin luz no le da al modelo de imagen nada con qué modelar la piedra).
Desde su propio modelo iluminado tiene las ménsulas, los lados de los merlones y sus sombras.

### Más acciones: correr, saltar, dar tajos

Además de caminar, un personaje puede correr, saltar o blandir algo. Enuméralas en la spec, `"actions": ["run", "jump", {"name": "slash",
"hold": "umbrella"}]`: el rig recibe esas animaciones de Tripo (unos 10 créditos cada una; están run, jump, slash, shoot, dive, climb, fall,
hurt y turn), y cada una se renderiza, se dibuja y se termina en 8 orientaciones como la caminata, en sus propias tiras con una sombra por
fotograma. Un tajo necesita algo en la mano: `"hold"` lo construye con formas simples y lo pone en la mano, así que se mueve en
cada fotograma (por ahora un paraguas, una pistola o una pistola de agua; la mano derecha, o `"hand": "left"`). Con tu propio modelo con rig, cualquier clip que tenga puede ser una acción. Un objeto en la mano se le describe al
modelo de imagen pieza a pieza, con más cuidado el extremo de la mano (el mango, el primer tramo del palo), que es pequeño y queda pegado
al cuerpo, y es donde, si no, el modelo se lo inventa.

**Cuál usar: Tripo para ahorrar tiempo, Mixamo cuando importa el resultado.** Tripo da los movimientos en un paso, sin descargar nada, y caminar, correr o saltar (con las manos vacías) salen bien con él. Cuando el resultado importa más que el tiempo, recomendamos [Mixamo](https://www.mixamo.com/#/?page=1&query=melee&type=Motion%2CMotionPack) (gratis, con una cuenta de Adobe), sobre todo para ataques: los movimientos capturados se ven más naturales, hay miles, y los ataques de una misma serie empiezan y terminan en la misma guardia, así que se enlazan en combos (`motion.py link`). Lleva un poco más: descarga uno (FBX Binary, 30 fps, Without Skin) y `addclip.py hero.json Move.fbx name` lo pasa al esqueleto del personaje, gratis. La pega: Mixamo no tiene API, así que SpriteCast no puede descargar de él - tienes que ir al sitio, mirar los movimientos y descargarlos tú; Claude te da el enlace de búsqueda. Nunca pongas los FBX en un repositorio público.

![la chica de la lluvia corriendo, saltando y dando un tajo con su paraguas; el tajo visto de lado](docs/actions.gif)

**Casi todo sale a la primera.** La caminata, la carrera y el salto de la chica de la lluvia se ajustan a sus renders 3D con 0.78 o más en todos los fotogramas, todo
dibujado una sola vez. El tajo con el paraguas es más difícil (algo fino que gira alrededor del cuerpo): un arma dibujada en el sitio equivocado se vuelve a dibujar
sola, y lo que queda se ajusta un poco menos donde ella se agacha mucho: una pose dibujada algo más erguida, que en movimiento se lee bien.
Esos fotogramas se te listan para que los mires; guárdalos o vuelve a dibujarlos.

**Algo que se lleva todo el tiempo, en cualquiera de las dos manos** (lo pediste). Pon `"hold"` en la propia spec en lugar de en una acción,
`"hold": {"kind": "watergun", "hand": "left"}`, y el personaje lo lleva durante la caminata, las vistas en reposo y cada acción.
Abajo, una pistola de agua en la mano izquierda: la guía 3D arriba, los fotogramas dibujados debajo.

<details><summary>una pistola de agua llevada en la mano izquierda</summary>

![una pistola de agua llevada en la mano izquierda: caminando al oeste, caminando al este y corriendo, la guía 3D encima de los fotogramas dibujados](docs/carry-left-hand.es.gif)

</details>

- **Se queda en esa mano.** Un personaje con algo en una mano no es igual por ambos lados, así que ningún fotograma se hace nunca
  volteando otro: al voltearlo, el objeto cambiaría de mano. (`"mirror": "never"` pide lo mismo para cualquier personaje que no sea
  simétrico: un parche en el ojo, una sola manga.) A cada hoja se le dice qué mano y dónde tiene el objeto su render, y después cada
  fotograma se compara con su render: de los 24 fotogramas de arriba, se te señaló uno para que lo revisaras.
- **La mano se cierra sobre el mango.** Los dedos de un rig están estirados, y un dibujo encima de eso tiene una mano abierta junto a una pistola
  flotando. Así que la guía dobla la propia mano que sujeta: el mango entra en el puño, los cuatro dedos lo rodean por un lado y
  el pulgar por el otro, cada dedo doblado solo hasta que toca. Un mango grueso lleva una mano más abierta; uno demasiado grueso para
  rodearlo con la mano se adelgaza.
- **Mira la mano antes de dibujar nada.** En un fotograma el agarre son unos pocos píxeles, así que el paso gratuito `render` también guarda la mano
  desde todos los lados, de cerca (`render/hand-walk.png`), e imprime a qué distancia del mango queda cada yema. Corrígelo ahí, sin coste.
- Un objeto que ya forma parte de tu propio modelo con rig: `"hold": {"in_model": true, "words": "In the LEFT hand: a black pistol."}`.

El ejemplo de arriba costó unos $0.7 de dibujo (8 hojas: la caminata desde tres lados y la carrera desde uno).

<details>
<summary><b>Otros tamaños: 512, 64 y 32 px a partir de los mismos dibujos</b></summary>

**Cualquier tamaño que necesites** (lo pediste): los fotogramas salen de 256 px de alto, y `charpipe.py pack CHAR.json --px 64` genera otro juego a
cualquier altura a partir de los mismos dibujos (por encima de 256 también queda nítido, los fotogramas se guardan con el detalle propio de los dibujos): tiras, sombras y `character.json` a ese tamaño, en `out-64px/`, sin
volver a dibujar nada y dejando `out/` como está (`"frame_px"` en la spec fija el valor por defecto). Abajo, 512, 256 (por defecto), 64 y 32 px de alto, cada uno mostrado al mismo tamaño (ampliado píxel a píxel). A 64 se leen el pelo, el impermeable,
las botas y el paraguas; a 32 la pose y los colores se mantienen, pero la cara casi desaparece: un simple redimensionado, nada hecho para ese tamaño
todavía (ver la [Hoja de ruta](#hoja-de-ruta)).

![la carrera, el salto y el tajo a 512, 256 (por defecto), 64 y 32 px de alto, mostrados al mismo tamaño](docs/actions-small.gif)

</details>

### Efectos en un golpe: agua, fuego, hojas

Un golpe puede dejar algo en el aire. Añade `"trail"` a la acción, `{"name": "slash", "hold": "umbrella", "trail": "water"}`, y
obtienes el efecto como un sprite propio, superpuesto al cuerpo. **Es gratis y no se vuelve a dibujar nada**: el rig 3D sabe dónde está la
punta del paraguas en cada momento, así que el efecto se calcula a partir de esa trayectoria. A un tajo que ya tienes se le puede añadir sin tocar
sus fotogramas.

<details><summary>el tajo con paraguas de la chica de la lluvia con ocho efectos</summary>

![el tajo con paraguas de la chica de la lluvia con ocho efectos: plain, wind, water, fire, leaves, petals, snow, sparkle](docs/effects.gif)

</details>

- **Sigue el movimiento real.** Un modelo de imagen al que se le pide un tajo se inventa un arco y lo repite; un efecto de stock es una forma pegada
  en cada golpe. Aquí la banda y las piezas salen de la trayectoria que sigue el paraguas de este personaje en esta acción, vista desde cada una
  de las 8 orientaciones, y el cuerpo y el paraguas tapan la parte que pasa por detrás. Cambia el movimiento y el efecto cambia.
- **Once aspectos**: `plain`, `wind`, `water`, `fire`, `drops`, `flames`, `leaves`, `greenleaves`, `petals`, `snow`, `sparkle`. Los colores,
  las cantidades y las velocidades se pueden cambiar, un aspecto nuevo es una entrada más en un archivo, y puedes dar tus propias imágenes pequeñas para que se
  esparzan (`"image": "mine.png"`).
- **Las piezas siguen volando de un fotograma a otro.** Una hoja se suelta una vez, el golpe la arrastra un poco, gira, se mece y se posa en el
  suelo: la misma hoja en cada fotograma, no una dispersión nueva cada vez.
- **El agua y el fuego se mueven como un solo cuerpo** (lo pediste). El agua sale como una lámina, se estira en hilos, se rompe en gotas y deja
  bruma; la llama es blanca amarillenta en el centro, naranja, y luego un borde rojo que se oscurece al enfriarse, con ceniza que sube flotando.
- **El agua parece agua.** El agua fina es pálida y transparente, la profunda más oscura, con un borde brillante y un reflejo de la
  misma luz que el personaje; las gotas rápidas se dibujan alargadas en su dirección, y unas cuantas revientan en el suelo en un anillo y una salpicadura.
- **Solo el golpe en sí.** No sale nada mientras se levanta el paraguas: el tramo rápido del movimiento se detecta solo.
- **Más fotogramas que el cuerpo.** El cuerpo se dibuja 8 veces, pero el agua tiene 24 fotogramas de efecto (tres por cada uno) y el fuego 16 (dos), reproducidos
  más rápido encima: a 8, la lámina estaba entera en un fotograma y ya eran gotas en el siguiente. Se reparten alrededor de cada
  fotograma del cuerpo (un tercio antes, en él, un tercio después), así el agua acompaña al paraguas dibujado en vez de adelantarse.
- **También en pixel art**, al tamaño del sprite: lo sólido mantiene bordes duros, la bruma sigue siendo transparente.

![El combo de dos golpes de la niña de la lluvia en pixel art de 96 px, con agua y con fuego: la estela del golpe y los anillos del pack de efectos (fxpack --set water-swing, fire-swing)](docs/combo-water-fire.gif)

Un combo en pixel art - el tajo hacia abajo y el revés giratorio de Rain Girl en cuatro direcciones, con su agua y el anillo del revés (`motion.py`, `fxpack.py`; los dos movimientos de Mixamo: "El combo de Rain Girl como preset" en [Pixel art](#pixel-art-tamaño-arcade)):

![El combo de Rain Girl en pixel art en cuatro direcciones: el tajo hacia abajo y luego el revés giratorio con su espiral de agua, un anillo a su alrededor y otro en el suelo](docs/combo-pixel.gif)

**Siendo sinceros:** estos efectos se calculan, no se pintan, así que son limpios más que dibujados a mano. La trayectoria
es la del objeto en la mano, así que una acción necesita algo en la mano. Hechos y revisados solo en el tajo con paraguas.

### Unir dos animaciones: entrar en un golpe y salir de él

Una caminata no termina en la primera pose de un ataque, y un ataque no termina en la de la caminata: si se reproducen una tras otra, el cuerpo salta.
El rig 3D genera los fotogramas intermedios (lo pediste): `{"name": "ready", "between": ["walk", "slash"], "frames": 3}` y
`{"name": "recover", "between": ["slash:end", "walk"], "frames": 4}`. Abajo, todo dibujado: camina con su paraguas, baja a
la postura (3 fotogramas del rig), golpea con el efecto de agua, vuelve a subir (4 más) y sigue caminando.

<details><summary>la chica de la lluvia caminando con su paraguas, bajando a una postura…</summary>

![la chica de la lluvia caminando con su paraguas, bajando a una postura, blandiéndolo con una salpicadura de agua y bruma, volviendo a subir y siguiendo su camino](docs/loop-2d.gif)

</details>

- **Cómo.** El rig reproduce las dos animaciones a la vez, cada una detenida en un momento, y pasa de una a otra, suavizando la entrada y
  la salida. `"slash:end"` empieza desde la última pose de un ataque en lugar de la primera.
- **Gratis de renderizar, se dibuja como cualquier acción**: una hoja para tres o cuatro fotogramas, unos $0.08.
- **Míralas unidas**: `charpipe.py loop hero.json --only walk,ready,slash,recover --facing south-east` (gratis) genera un GIF como el
  de arriba con los fotogramas terminados, así se ve un fotograma que salta antes de volver a dibujar nada. Un set en
  pixel art se puede corregir así también, con todos los fotogramas seguidos en el [editor de píxeles](#pixel-art-tamaño-arcade) (`--join`).
- **¿Un fotograma mal? Dibújalo solo.** `charpipe.py frame hero.json --only slash --facing south-east --frame 5 --yes` (~$0.08) vuelve a dibujar
  solo ese fotograma; `"frame_words"` en la acción le dice al modelo de imagen lo que el render de ese fotograma no puede. El fotograma 5 de arriba tenía el
  puño izquierdo flotando sobre el paraguas cinco veces seguidas; tras decirle que la mano queda casi oculta detrás de la cabeza, salió bien.
- **El objeto en la mano se queda en la mano.** Para que también esté en la caminata, la caminata lo lleva (aquí, una acción sobre el clip de la
  caminata con el paraguas); si no, aparecería de la nada en el primer fotograma intermedio.

### Pixel art (tamaño arcade)

<details><summary>cinco orientaciones de la chica de la lluvia lanzando una bola de niev…</summary>

![cinco orientaciones de la chica de la lluvia lanzando una bola de nieve, cada bola volando en su propia dirección sobre un suelo isométrico](docs/pixel-throw.gif)

</details>

Para un juego dibujado en píxeles (un beat 'em up de scroll lateral, uno de lucha, un plataformas arcade), el mismo personaje como pixel art de verdad, de unos 100 px
de alto: un color por píxel, una paleta de unos 40, un contorno oscuro, sin desenfoque, y la sombra 3D de cada fotograma. No es un redimensionado de los fotogramas
pintados: el orden es al revés.

![un fotograma de cuatro maneras: el render 3D, la guía pixelada, el dibujo del modelo, el sprite](docs/pixel-steps.es.png)

El render 3D se pixela para formar una guía, el modelo de imagen la vuelve a dibujar como pixel art, y el dibujo se **lee de nuevo sobre la cuadrícula en la que
el modelo lo dibujó** (la cabeza con líneas de cuadrícula propias, para que sobrevivan los ojos y la boca) y luego el render lo dimensiona y lo coloca.

```
$PYTHON skills/spritecast/scripts/pixelart.py hero.json                        # the plan and its cost - spends nothing
$PYTHON skills/spritecast/scripts/pixelart.py hero.json --clips walk,throw --yes
```
Unos $0.075 por hoja: una caminata en las ocho orientaciones son 18 hojas (unos $1.35); el lanzamiento de arriba, cinco orientaciones, fueron 14.

**Cuántos fotogramas van en una hoja se calcula solo:** `pixelart.py` mide los renders y pone los que caben - cuatro en una caminata, dos si lleva algo, uno en un golpe largo (por eso un ataque cuesta más que una caminata); el plan lo muestra antes de gastar nada.

- **Cosas que se sostienen y se lanzan.** `"hold": {"kind": "snowball", "until": "auto"}` lo pone en la mano y lo suelta cuando la mano
  se mueve más rápido. `pixel.json` dice entonces en qué fotograma, en qué punto del fotograma, en qué dirección y a qué velocidad (suficiente para que tu motor genere
  el proyectil), y recibes la bola, su forma en vuelo y un estallido de 4 fotogramas. La imagen de arriba son esos datos reproducidos.
- **Cualquier animación de Mixamo**, llevada al rig como en [Más acciones](#más-acciones-correr-saltar-dar-tajos): el lanzamiento
  de arriba entró con `addclip.py hero.json Throw.fbx throw`.
- **Combos que enlazan.** `motion.py` une un ataque con el siguiente como lo hacen los juegos: el segundo empieza en la pose en que acaba el
  primero, sin tocar el golpe; además devuelve al suelo los pies de un clip importado y convierte un hachazo en un tajo de espada en arco. Gratis, sobre el rig - [la receta, de Mixamo al juego](skills/spritecast/reference/character.md).
- **El combo de Rain Girl como preset.** Descarga tú los dos movimientos de Mixamo, con los ajustes de [Más acciones](#más-acciones-correr-saltar-dar-tajos) y sin reducción de fotogramas clave: [Standing Melee Attack Downward](https://www.mixamo.com/#/?page=1&query=Standing+Melee+Attack+Downward&type=Motion%2CMotionPack) y [Standing Melee Attack Backhand](https://www.mixamo.com/#/?page=1&query=Standing+Melee+Attack+Backhand&type=Motion%2CMotionPack). `motion.py preset hero.json rain-girl-combo` les hace los mismos cambios con los mismos números y pone las dos acciones en la especificación. El preset guarda solo los cambios, nunca los movimientos - [qué se cambió](docs/guide/pixel-art.md#pixel-art-arcade-size) (en inglés).
- **Se revisa a sí mismo.** Cada fotograma se compara con su render (la pose, el objeto en la mano); `--redraw` vuelve a dibujar las hojas marcadas
  y se queda con el mejor dibujo. Los 40 fotogramas del lanzamiento pasaron todos tras un redibujado.
- **Y luego un editor de píxeles para el último detalle.** No todo el pixel art se consigue con reglas. `pixeledit.py hero.json` abre cada fotograma en
  el navegador: borrado mágico de una mancha de blanco sobrante, lápiz, cambiar un color, mover una selección, copiar una cara buena en los otros
  fotogramas. Añade cualquier color a la paleta; y los propios fotogramas se pueden copiar (un intermedio sobre el que dibujar: de 8 fotogramas salieron 9),
  borrar y mover: la sombra y los datos del juego los siguen. Los retoques se guardan y se vuelven a aplicar en cada build posterior.
  Las animaciones que se reproducen una tras otra se pueden abrir como una sola, para ver el bucle entero y corregir donde salta:
  `pixeledit.py hero.json --join walk,ready,slash,recover --facing south-east`.

<details><summary>el editor de píxeles</summary>

![el editor de píxeles: un fotograma sobre una cuadrícula, el fotograma anterior mostrado tenue, las herramientas, y cuánto hizo la IA y cuánto se hizo a mano](docs/pixel-edit.png)

</details>

Y el render 3D del que se dibujó el fotograma se puede mostrar al lado (tecla `3`) o tenue debajo, así puedes ver qué debería ser un píxel
dudoso antes de tocarlo:

<details><summary>el editor de píxeles con un personaje de 64 px a punto de lanzar una b…</summary>

![el editor de píxeles con un personaje de 64 px a punto de lanzar una bola de nieve, visto de lado, a la izquierda, y el render 3D del mismo fotograma a la derecha](docs/pixel-edit-character.png)

</details>

Cuánto queda para hacer a mano: muy poco. Para los 40 fotogramas del lanzamiento, unos 6 minutos de dibujo con IA y 2 de recorte con IA; después, el único
trabajo a mano fue el borrador mágico: un clic en cada mota de blanco sobrante, en 10 de los 40 fotogramas (131 píxeles, el 0.15 % de los
sprites). No se tocó ninguna cara: están como las dejó el pipeline. El build imprime esas cifras cada vez.

**Un juego más difícil, y lo que hizo la mano.** Si el personaje lleva algo (un arma, un paraguas), los detalles de eso necesitan un
pequeño retoque a mano: unos pocos píxeles por fotograma, con un borrador y un lápiz, sin saber dibujar. El mismo bucle que el de "Unir
dos animaciones", en pixel art - cuatro animaciones
unidas, 23 fotogramas. Solo se retocó a mano el paraguas: la punta y el borde igualados de un fotograma a otro. El personaje no; solo se
borraron unas pocas motas blancas sobrantes. En total, 1,196 píxeles de 51,442 (2.3 %), por alguien que no dibuja, en unos minutos. Lo que lo hizo rápido, y lo que más importa en pixel art: ver los 23 fotogramas seguidos, en reproducción, no uno por uno; corregir es
lograr que ninguna parte cambie mucho de píxeles de un fotograma al siguiente. Sin corregir: en dos
fotogramas de la caminata el paraguas está dibujado con un ángulo y una longitud algo distintos de los del 3D.

- **El editor muestra dónde tiene las cosas el 3D** (tecla `4`): el objeto en la mano en rojo y el contorno del cuerpo en azul, sobre el fotograma que
  estás dibujando, así un paraguas dibujado demasiado largo o con el ángulo equivocado se ve al instante.

<details><summary>el editor de píxeles con el paraguas 3D en rojo y el contorno del cuer…</summary>

![el editor de píxeles con el paraguas 3D en rojo y el contorno del cuerpo 3D en azul sobre un fotograma de la caminata: el paraguas dibujado coincide con el rojo](docs/pixel-edit-shapes.png)

</details>

**Cuántos colores.** Un juego sale con unos 40 colores. `--colours 16` le da 16 como máximo (8 es el mínimo), y
`--palette` le da a cada píxel su color más cercano en una paleta fija: una de las 15 que vienen con el skill, por nombre
(`--palette pico8`; `--palette list` las muestra), o tu propio archivo en un formato que lea Aseprite: `.png` `.gif` `.bmp` `.pcx`, `.hex`
(Lospec), `.gpl`, `.pal`, `.act`, `.col`, `.aseprite`. Las dos son gratis: no se vuelve a dibujar nada, los mismos dibujos se leen con
otra paleta. Los props aceptan las mismas dos opciones. Hasta 16 el personaje aguanta bien; a 8 los colores cercanos se funden (sus piernas azul marino
se vuelven negras), y una paleta sin nada parecido a uno de sus colores cambiará ese color: mira el resultado antes de quedártelo.

<details><summary>los mismos tres sprites con los 43 colores por defecto, con --colours …</summary>

![los mismos tres sprites con los 43 colores por defecto, con --colours 32, 16 y 8, y en la paleta PICO-8 de 16 colores](docs/pixel-colours.es.png)

</details>

Las paletas que vienen incluidas, sobre los mismos dos sprites (un abrigo amarillo necesita un amarillo en la paleta; `c64`, `gameboy`,
`slso8` y `sweetie16` no tienen ninguno):

<details><summary>la chica de la lluvia y el carrito de ramen en cada una de las 15 pale…</summary>

![la chica de la lluvia y el carrito de ramen en cada una de las 15 paletas: aap64, apollo, c64, cga, db16, db32, endesga32, endesga64, gameboy, nes, pico8, resurrect64, slso8, sweetie16, zx](docs/pixel-palettes.png)

</details>

*Las paletas son de sus autores: AAP-64 de Adigun A. Polack, Apollo de AdamCYounis, DawnBringer 16/32 de DawnBringer, Endesga 32/64
de ENDESGA, Resurrect 64 de Kerrie Lake, SLSO8 de Luis Miguel Maldonado, Sweetie 16 de GrafxKid; tomadas de
[Lospec](https://lospec.com/palette-list).*

**Tamaños.** 96 px es el tamaño para un personaje de proporciones normales. **64 px funciona para un personaje diseñado pequeño** (de unas tres
cabezas de alto, con su propio modelo 3D) y sale de unos 70 px. Por debajo de eso, nunca se le pide al modelo de imagen: no se ciñe a tan
pocos cuadros (se probó 32 px de cuatro maneras). `--px 32` dibuja a 64 y genera el juego de 32 a partir de él, gratis: el mismo movimiento y los mismos fotogramas, con
caras más toscas. 64 es el que sale bien.

<details><summary>el personaje pequeño caminando y lanzando en ocho orientaciones a 64 p…</summary>

![el personaje pequeño caminando y lanzando en ocho orientaciones a 64 px, y el juego de 32 px generado a partir de él](docs/pixel-small.gif)

</details>

Los dos juegos están en [`examples/rain_chibi`](examples/rain_chibi): el diseño de tres cabezas dibujado a partir de la chica de la lluvia, su turnaround, la
spec, `pixel64/` (caminata y lanzamiento en ocho orientaciones, 128 fotogramas, cada uno con su sombra; no se tocó ningún píxel a mano) y `pixel32/` generado a partir de él. Su lanzamiento es un clip de Mixamo añadido con `addclip.py --clear-head 55`; el clip y el
rig no están en el repo.

<details><summary>el mismo personaje pequeño de cinco maneras</summary>

![el mismo personaje pequeño de cinco maneras: dibujado a 64 px, un juego de 32 px generado a partir de él, y tres formas de pedirle 32 px al modelo de imagen](docs/pixel-sizes.es.png)

</details>

**¿Por qué no pedir 32 px?** El modelo de imagen (GPT) dibuja sus "píxeles" a un tamaño
propio (al pedirle cuadros de 8 px los dibujó de entre 7.4 y 10.8) y con 32 cuadros, un cuadro desviado es un ojo perdido. Arriba: la fila superior
es lo que dibuja a 64; las tres filas rojas son 32 px pedidos directamente, cada una con una disposición de hoja distinta, todas de la misma caminata; la
fila verde es el set de 32 hecho a partir del de 64. Los detalles: [reference/pixel.md](skills/spritecast/reference/pixel.md).

Los sprites de arriba están en [`examples/rain_girl/pixel`](examples/rain_girl/pixel): el lanzamiento en cinco orientaciones, una caminata en dos y el
tajo con paraguas como tiras, sus sombras, la bola de nieve con su forma en vuelo y su estallido, y `pixel.json` con los datos del lanzamiento.

### Props en pixel art: cualquier objeto, desde cualquier lado

<details><summary>un carrito de ramen callejero como modelo 3D desde cuatro lados, y eso…</summary>

![un carrito de ramen callejero como modelo 3D desde cuatro lados, y esos mismos cuatro lados como sprites en pixel art](docs/pixel-props.es.png)

</details>

Lo mismo que con un personaje, pero para una cosa: su guía 3D se pixela, el modelo de imagen la vuelve a dibujar como pixel art sobre la misma cuadrícula,
y el dibujo se lee de nuevo sobre esa cuadrícula y se lleva al tamaño de la guía. El ángulo es el de la cámara, así que una cosa girada de cuatro maneras son
cuatro sprites de UNA sola cosa: el mismo techo, las mismas ruedas, cada lado con lo que le corresponde.

```
$PYTHON skills/spritecast/scripts/isoprop.py model cart.json --yes    # Tripo makes the 3D model from the description (~20 credits)
$PYTHON skills/spritecast/scripts/isoprop.py render cart.json         # free: the guide from each side ("views": [0, 90, 180, 270])
$PYTHON skills/spritecast/scripts/proppixel.py cart.json --yes        # ~$0.08 a side → out-pixel/sprite-<side>.png
```

- **Un modelo 3D de verdad es lo que hace que los lados salgan bien.** Solo con bloques, el modelo de imagen no sabe qué cara tiene qué:
  una máquina recreativa salió con la pantalla en la cara equivocada en una de cuatro vistas. El carrito de arriba es un modelo de Tripo; los cuatro lados
  coincidieron con él en el primer dibujo. Una sola vista de algo simple (una silla, una caja) está bien a partir de bloques.
- **La misma escala que el personaje.** `--ppm` son píxeles por metro: la altura del personaje en píxeles dividida entre su altura en metros
  (54 para el personaje pequeño de ejemplo), así el prop y el personaje están en un mismo suelo con el mismo tamaño de píxel.
- **El recorte lo terminas tú.** El aire bajo un techo y entre radios lo limpia el recorte con IA; lo que deje, ábrelo en el
  mismo editor de píxeles que los personajes (`pixeledit.py cart.json`), los cuatro lados como cuatro fotogramas. Al carrito de arriba se le terminaron así 122 píxeles.
- El carrito está en [`examples/ramen_cart`](examples/ramen_cart): la spec, el modelo de Tripo, las cuatro guías
  y los cuatro sprites.

<a name="light-shadow-wind"></a>
### Luz, sombra y viento desde el modelo 3D

El modelo que dio al objeto sus lados también sabe dónde se tapa la luz y dónde están sus ramas. Por eso su sombra, la luz de una
lámpara en el suelo y el viento en sus hojas se calculan a partir de él: gratis, en tu ordenador y sin dibujar.

- **Su sombra, horneada desde su modelo 3D** (gratis, unos segundos, sola): la luz del sol y la del cielo sobre el suelo, cada una
  según lo que el objeto deja ver - oscura de cerca (bajo el carrito, alrededor del pie de un tronco) y más pálida donde cae desde
  lo alto (la de una copa, con luz entre sus hojas), en cinco pasos de pixel art. El sol es la propia luz de la guía, así que el sombreado dibujado en el objeto
  y la sombra en el suelo concuerdan. `--shadow overcast` (o `"shadow": "overcast"` en la spec) para un día gris: sin sol, solo la
  penumbra suave alrededor. `out-pixel/shadow-<lado>.png` y dónde va en `pixel.json`; se dibuja debajo del sprite.

![el carrito desde cuatro lados, cada uno con su sombra horneada desde el modelo 3D; abajo, la sombra de un árbol al sol (oscura junto al tronco, suave bajo la copa) y en un día gris (solo suave, alrededor)](docs/prop-shadows.png)

- **Cuánta fuerza tiene la sombra** (gratis): `"shadow_strength"` en la especificación, o `--shadow-strength` - la sombra como si se
  pusiera esa cantidad de veces sobre sí misma. Tal como la da la luz (1) la sombra es correcta pero floja: sobre suelo oscuro se pierde,
  y el sprite parece flotar en vez de estar de pie en el suelo. El pixel art dice las cosas un poco más fuerte de lo que son, así que
  **los sprites en pixel art usan 1.5 por defecto**, objetos y personajes por igual (71 % en lo más oscuro en lugar de 56 %). En un
  suelo claro donde pese demasiado, pide 1; en suelo muy oscuro, 2. El editor de luz tiene un control deslizante para esto.

<details><summary>el mismo árbol y la niña de la lluvia con sus sombras a fuerza 1, 1.5 …</summary>

![el mismo árbol y la niña de la lluvia con sus sombras a fuerza 1, 1.5 y 2: sobre hierba oscura y lluviosa la sombra a 1 casi se pierde y ambos parecen flotar, a 1.5 están de pie en el suelo; sobre un suelo claro 1 ya se ve bien y 2 pesa demasiado](docs/shadow-strength.gif)

</details>

- **En interiores, una lámpara donde la pongas.** `--lamp -1,2.4,-0.2 --lamp-size 0.03` (metros desde el pie del objeto: a la
  derecha, hacia arriba, hacia quien mira; el tamaño de la propia lámpara) - la sombra cae lejos de ella, más larga cuanto más baja
  cuelga, nítida con una bombilla desnuda y suave con una pantalla grande, y se desvanece con la luz sobre el suelo. También sale su luz
  sobre el suelo: `light-<lado>.png`, más fuerte justo debajo, con la sombra del objeto recortada y los pasos tramados - se pone
  sobre el suelo en modo suma (ADD). La lámpara misma sale como pixel art (`lamp.png`) y su sitio en cada lado
  queda en `pixel.json`: un juego dibuja el suelo, su luz, la sombra, el objeto y la lámpara tal como los mostró el editor. Sin ella, el sol.
  **Las partes que dejan pasar luz** (un tejido de mimbre, hojas, una red) en el modelo están pintadas, no caladas:
  `"see_through": [{"colour": "#c8955a", "open": 0.35}]` deja pasar esa parte de la luz por lo que tiene ese color. Una silla
  pavo real de ratán ([`examples/rattan_peacock_chair`](examples/rattan_peacock_chair)) bajo seis luces:

<details><summary>una silla pavo real de ratán en pixel art bajo el sol, un día gris, un…</summary>

![una silla pavo real de ratán en pixel art bajo el sol, un día gris, una bombilla desnuda, una lámpara delante y detrás y una luz grande arriba, sobre un suelo de roble iluminado por cada una - cada sombra horneada desde su modelo 3D, el tejido dejando pasar la luz](docs/indoor-shadows.png)

</details>

- **Mueve la luz tú mismo**: `lightedit.py PROP.json` abre una página en tu ordenador: arrastra la lámpara por el suelo, súbela con
  la rueda, cambia su tamaño - la sombra y la luz de la lámpara en el suelo se redibujan al momento; Guardar hornea todos los lados con ella y la deja en la spec.
  **Tu propia lámpara**: carga su imagen (un PNG recortado a la escala del objeto), haz clic donde sale su luz - se queda donde la
  arrastres, delante o detrás del objeto como corresponde, y su luz sale de ahí. La sombra, el brillo y la luz del suelo, en pixel art
  (pasos, tramados) o suaves (degradados, para un juego en otro estilo: `"light_style": "smooth"`).

![el editor de luz en marcha: una lámpara de pie en pixel art arrastrada dando toda la vuelta a una silla de ratán sobre un suelo de baldosas - la sombra de la silla gira hacia el lado opuesto a la lámpara, más larga y más corta, la luz de la lámpara en el suelo va con ella, y la lámpara pasa por detrás y por delante de la silla](docs/light-editor.gif)

<details><summary>una lámpara de pie en pixel art movida alrededor de la silla de ratán …</summary>

![una lámpara de pie en pixel art movida alrededor de la silla de ratán en el editor: delante a la derecha, detrás a la izquierda, y en suave](docs/own-lamp.png)

</details>

- **El viento, también desde su modelo 3D** (`"sway": "leaves"` en la spec, o `propshade.py PROP.json --sway leaves`; gratis): una copa
  son ramas, no una lámina. Cada píxel de hoja toma el punto del modelo que muestra, los puntos se agrupan por su lugar en 3D - las
  ramas de delante aparte de las de detrás - y cada grupo se mueve entero, de píxel en píxel, los lejanos primero; el tronco no se
  mueve. Sin deformar el dibujo ni dibujar fotogramas a mano. Sale `sway-<lado>.png` (12 fotogramas x calma / brisa / ráfaga: una
  fila en bucle), `clumps-<lado>.png` con el lugar 3D de cada grupo para moverlos tú, y `preview-sway.gif`. El árbol está en
  [`examples/forest_tree`](examples/forest_tree).

![un árbol en pixel art desde dos lados meciéndose con el viento - grupos de hojas moviéndose un píxel cada vez, el tronco quieto, una ráfaga inclinando la copa - y los mismos grupos en colores, sacados de su modelo 3D](docs/sway.gif)

- **Dónde estorba, desde el mismo modelo** (gratis, horneado con la sombra): `solid-<side>.png` es donde un personaje no puede pisar:
  la huella del objeto, cortada del modelo cerca del suelo (el pie de un tronco, una mesa por sus cuatro patas). Con
  `"collide": {"cover": [0.55]}` sale además lo que detiene algo que vuela a esa altura: un tronco para una bola de fuego, la copa de
  arriba no. Cada una viene con su posición y un contorno para un polígono de colisión. Y **un personaje se oscurece a su sombra**:
  cada sombra dice cómo leerla para un punto sobre el suelo, así que sus pies, su cintura y su cabeza toman cada uno lo que hay entre
  ellos y el sol.
- **A tu motor**: `export.py PROP/out-pixel` escribe un módulo de Phaser 3 y una escena de Godot 4: la sombra, la luz de una lámpara,
  el viento, la huella como polígono de colisión y `shade()` / `cover()` para preguntar (abiertos y comprobados en Phaser 3.90 y
  Godot 4.7; Unity y Aseprite, por ahora solo para personajes). Lo pequeño también se mece: las setas cabecean
  (`"sway": "caps"`, [`examples/forest_mushrooms`](examples/forest_mushrooms)).

<details><summary>dos árboles en pixel art y tres grupos de setas exportados a Phaser, s…</summary>

![dos árboles en pixel art y tres grupos de setas exportados a Phaser, sobre la hierba: sus sombras horneadas, las copas meciéndose al pasar una ráfaga, la niña del impermeable caminando y oscureciéndose a la sombra de un árbol, bolas que vuelan a la altura de la rodilla (una detenida por un tronco, otra pasando bajo la copa) y, al final, lo que el modelo dice que estorba: rojo donde no se puede pisar, azul lo que detiene algo en el aire](docs/prop-scene.gif)

</details>

### Cosas que se transparentan y criaturas que se mueven

Una llama, un fantasma, una gota de agua deberían dejar ver el suelo: más en una punta delgada que en lo grueso. Con `"translucent": "fire" | "ghost" | "water"` en la especificación de un objeto, el alfa de cada píxel sale de **lo grueso que es ahí su propio modelo 3D** (la luz pasando como por un medio), en unos pocos pasos fijos para que siga siendo pixel art; los ojos y la boca se mantienen. Un `"pulse"` hace que las partes finas se desvanezcan de vez en cuando durante una animación, así la llama ondula en vez de parpadear. Gratis.

![un monstruo de fuego, un fantasma y una gota de agua tal como se dibujaron y con alfa según el grosor de su modelo 3D: las puntas de la llama, la cola y los brazos del fantasma y el borde del agua transparentes](docs/translucent.png)

**Algo que se mueve sin esqueleto** (la cola de un fantasma, sus bracitos): `proprig.py` encuentra unos huesos en el propio modelo (una cadena a lo largo de la cola, los brazos donde salen del cuerpo) y renderiza un ciclo de poses con tu cámara (gratis; míralas primero); `propanim.py` las dibuja como pixel art **cuatro fotogramas por hoja**, para que coincidan (~$0.08 por hoja), y hornea el alfa pose a pose. Se exporta a Phaser y Godot como el viento en un árbol.

<details><summary>el ciclo del fantasma: la cola ondula como la de un caracol, los brazos se mueven, las partes finas se desvanecen a ratos</summary>

![el ciclo de 8 fotogramas del fantasma sobre la hierba](docs/creature-loop.gif)

</details>

### El suelo: un prado, un camino, charcos

El suelo sobre el que están tus sprites, con la misma cámara y la misma luz - **gratis**, nada dibujado por un modelo de imagen: `ground.py meadow GROUND.json` planta un prado de **hierba, helechos, flores silvestres y trébol en 3D** (vienen con el skill: hechos con Tripo, MIT) según una densidad gaussiana - zonas espesas y ralas, no una alfombra uniforme - con un camino de tierra, dos rodadas y grava 3D, lo ilumina con el sol de los objetos (la sombra de cada planta sobre las otras) y lo convierte en pixel art **con la paleta de tus propios sprites**. Una sola imagen de todo el mapa: sin baldosa, así que sin repetición ni cuadrícula.

![el mismo suelo de tres maneras: una baldosa cuadrada repetida, con la cuadrícula a la vista; las matas de una baldosa esparcidas por una densidad gaussiana; el prado 3D con un camino de grava](docs/ground.png)

- **Pies en la hierba.** Las plantas también vienen cortadas en tiras según sus raíces (`ground-front.png` / `.json`): dibuja una tira sobre quien esté detrás y los pies de tu personaje quedan en la hierba, y el pie de un árbol también ([cómo, con código Phaser](skills/spritecast/reference/ground.md)).
- `ground.py terrain`: las suaves subidas y bajadas del suelo según un mapa de alturas 3D, iluminadas por el mismo sol, sobre todo lo que hay en el suelo.
- `ground.py puddles`: cinco charcos, de grande a casi seco (una forma que se encoge, para que se seque suave) - un hueco poco profundo de agua oscura con el cielo y la sombra de los árboles al ángulo de la cámara, y un borde mojado.
- `ground.py grass2d`: sin 3D - las matas de una baldosa de hierba sin costuras recortadas y esparcidas igual (un segundo).
- **¿No es pixel art?** `"style": "smooth"` en la especificación (y `--smooth` para `translucent.py` / `propanim.py`): el mismo suelo, transparencias y criaturas que se mueven con luz, color y alfa continuos, bordes suaves - para un juego ilustrado.

<details><summary>sus pies y el pie de un árbol en la hierba; los charcos</summary>

![sus botas tras las briznas que tiene delante, y las raíces de un árbol en la hierba](docs/ground-feet.png)

![cinco charcos de grande a casi seco, hundidos en la hierba](docs/ground-puddles.png)

</details>

### Sin dibujo: los renders 3D como fotogramas

Con `"draw": false` en la spec, ningún modelo de imagen dibuja los fotogramas: los propios renders del modelo 3D (con sombreado toon, con su propia textura) son
los fotogramas, con las mismas sombras 3D y anclas. El modelo de imagen solo dibuja el turnaround (~$0.09); con tu propio GLB con rig
(`"rig_glb"`; un animal: su modelo, `"model_glb"`) no dibuja nada en absoluto. Un personaje cuesta entonces el turnaround y el 3D
(75 créditos de Tripo, un animal 30): dos OK, y listo en cuanto termina `3d`. Lo que pierdes es nitidez: sin líneas dibujadas, una cara más simple,
la textura del modelo tal como vino (pelaje y pliegues más borrosos).

<details><summary>la misma chica y el mismo gato caminando</summary>

![la misma chica y el mismo gato caminando: solo los renders 3D frente a los fotogramas dibujados](docs/render-vs-drawn.es.gif)

</details>

<details><summary>primer plano a los píxeles propios de las tiras</summary>

![primer plano a los píxeles propios de las tiras: solo 3D frente a dibujado](docs/render-vs-drawn-zoom.es.png)

</details>

## Sentarse

![La chica de la lluvia sentada en 8 orientaciones, y en el sillón de ejemplo bajo su pieza delantera](docs/sitting.png)

Una vez que un personaje camina, pídele a Claude *"haz que se siente"*. Su modelo 3D se dobla en postura sentada (muslos horizontales, rodillas dobladas, manos sobre los
muslos) en 8 orientaciones gratis; revisas esos renders y luego se dibujan como las vistas en reposo (dos hojas, unos $0.22). Se
sienta sobre nada: la silla de tu juego va debajo de ella. `character.json` recibe un bloque `sit`: para cada orientación, el archivo, el **punto de asiento**
(ponlo sobre el asiento de la silla; una fracción del fotograma, como `anchor`), la altura del asiento y la sombra. Para ponerla en uno de
tus props, `seat.py` la coloca sobre su asiento y calcula la **pieza delantera del prop para ella** (un reposabrazos, el respaldo de un banco de iglesia, el
respaldo de un banco) a partir de las alturas 3D de ambos, sin pintar nada:

<details><summary>La chica de la lluvia sentada en diez asientos</summary>

![La chica de la lluvia sentada en diez asientos: un sillón desde cuatro lados, el sillón de Tripo, una silla de comedor desde ambos lados, un banco de iglesia, un banco curvo desde ambos lados](docs/seats.png)

</details>

Encuentra la altura del asiento y hacia dónde mira, y la echa hacia atrás hasta que sus rodillas llegan al borde del asiento. Si queda un poco desplazada,
arrástrala en la página de retoque (abajo).
Los detalles: [reference/sitting.md](skills/spritecast/reference/sitting.md).

```
$PYTHON skills/spritecast/scripts/charpipe.py sit <name>.json            # free: the seated renders
$PYTHON skills/spritecast/scripts/charpipe.py sit <name>.json --draw     # ~$0.22: drawn and finished
$PYTHON skills/spritecast/scripts/seat.py <prop>.json <name>.json --height 1.3   # free: on a prop, its front piece worked out
```

## Retoques a mano

![Tres asientos: la pieza delantera calculada automáticamente junto al mismo asiento pintado y movido a mano](docs/touchup.png)

Los pasos automáticos te llevan casi hasta el final; el último tramo se hace mejor a ojo. **Pintar a mano es más preciso que cualquiera de los
pasos automáticos**: arriba, el respaldo del banco de iglesia tapaba a la chica entera hasta que se pintó y se la subió, y los respaldos de la silla de comedor y del
sillón la cortaban por donde no era. Los recortes tampoco son perfectos: un poco de papel que queda entre un brazo y el cuerpo, una camisa
blanca que el recorte tomó por el papel. Pídele a Claude que
abra la página de retoque (o ejecuta `$PYTHON skills/spritecast/scripts/touchup.py <spec>.json`): todas las imágenes terminadas de ese prop o
personaje, pintadas en el navegador y guardadas sobre la marcha.

| color | hace |
|---|---|
| rojo | borra: lo vuelve transparente |
| verde | restaura: esos píxeles se toman del propio dibujo (activa "drawing under" para verlo) |
| azul (props) | la **pieza delantera**: lo que queda delante de un personaje dentro del objeto: los postes cercanos de un arco, el techo de un cenador, el reposabrazos cercano de una silla |
| ⬠ polígono (P) | haz clic en las esquinas y ciérralo (doble clic, Enter, o la primera esquina): se rellena con el color con el que pintas, o se borra |
| 🪑 (un asiento) | arrastra al personaje sentado (o usa las flechas); al soltar se rehacen el asiento y su pieza delantera desde ahí |

Luego `touchup.py <spec>.json --apply` (las tiras de un personaje se vuelven a empaquetar). Un prop con pieza delantera recibe `sprite-front.png` y
`"front"` en `sprite.json`: dibuja el sprite detrás de quien esté dentro y la pieza delantera por encima. `finish` vuelve a aplicar lo pintado
solo; una imagen que se ha vuelto a dibujar después de pintarla guarda lo pintado aparte en lugar de aplicarlo sobre un dibujo distinto.

**Los sprites en píxeles** tienen su propio editor, píxel a píxel: ver [Pixel art](#pixel-art-tamaño-arcade).

## Props y escenario

![guía → sprite](docs/showcase.png)

Pídele a un modelo de imagen "un sillón isométrico" y obtienes una imagen bonita con un ángulo un poco equivocado. Pídelo otra vez y obtienes un
ángulo equivocado distinto y un tamaño distinto. Pon diez en un mismo suelo y nada encaja.

SpriteCast le da al modelo una guía difícil de malinterpretar (y cuando la malinterpreta, se te avisa):
1. Claude construye el objeto con bloques simples a su **tamaño real en metros**.
2. Los bloques se renderizan con la **cámara exacta** de tu juego.
3. El modelo de imagen solo vuelve a dibujar esa guía en tu **estilo artístico**.
4. El dibujo se recorta y se **ajusta a la caja de la guía**, así su tamaño y su huella son los de la guía; un dibujo cuyo contorno
   no sigue la guía se marca, no se fuerza. También recibe una sombra horneada y un punto de anclaje para tu motor.

Los props salen pintados (el aspecto `cozy`: sombreado suave, contornos finos), o en el estilo de una imagen tuya.

## Cómo va una sesión

![cómo va una sesión](docs/session.png)

Describes el prop. Claude solo pregunta lo que falta: el tamaño, la orientación, la vista de tu juego, tu estilo. Renderiza la
guía gratis y te la muestra. Te dice el coste y espera tu OK. Luego recibes `sprite.png`, `shadow.png` y
`sprite.json`.

## Ejemplos

Todos en [`examples/`](examples), cada uno con su spec y los archivos que produjo (los dibujos en bruto como WebP, para que el repo sea pequeño).

| | | |
|---|---|---|
| ![](examples/reading_armchair/preview.png) | ![](examples/potted_monstera/preview.png) | ![](examples/arcade_cabinet/preview.png) |
| `reading_armchair`: 9 bloques: asiento, respaldo, brazos, patas | `potted_monstera`: una maceta, y la planta dada como un solo volumen | `arcade_cabinet`: su frente mira abajo a la izquierda |

<details><summary>cuatro orientaciones y una vista cenital</summary>

![cuatro orientaciones y una vista cenital](docs/views.png)

</details>
`armchair_four_ways`: `views: [0, 90, 180, 270]`. Las vistas posteriores se dibujan con la primera como referencia, así sigue siendo el mismo
sillón. `arcade_cabinet_topdown`: `camera: "topdown"`. `reading_armchair_tripo`: el mismo sillón a partir de un modelo de Tripo (abajo).

Los modelos 3D de los ejemplos (`reading_armchair_tripo`, y las mallas y rigs de los personajes que caminan) se generaron con la API de [Tripo](https://www.tripo3d.ai).

## Más detalle: primero un modelo 3D (Tripo)

<details><summary>bloques frente a un modelo de Tripo como guía</summary>

![bloques frente a un modelo de Tripo como guía](docs/tripo.png)

</details>

Los bloques bastan cuando lo que importa es dónde están las cosas y qué tamaño tienen. Para más detalle (brazos curvos, patas cónicas, botones,
tallas), deja que [Tripo](https://www.tripo3d.ai) haga primero un modelo 3D de verdad a partir de la descripción. Se hace tan alto como dicen los bloques y
mantiene sus propias proporciones (la huella que entonces ocupa se escribe en `sprite.json`; `"shape": "box"` lo comprime en la caja de los bloques
en su lugar), y se convierte en la guía. El modelo de imagen dibuja entonces sobre una forma real, y la sombra
3D es la del propio modelo.

```
$PYTHON skills/spritecast/scripts/isoprop.py model  armchair.json --yes   # Tripo text-to-model (~20-40 Tripo credits, ~2 min); the spec now uses it
$PYTHON skills/spritecast/scripts/isoprop.py yaws   armchair.json         # free: the model turned four ways; set "model": {"yaw": ...} to the right one
$PYTHON skills/spritecast/scripts/isoprop.py render armchair.json         # then draw, finish as usual
```
Necesita `TRIPO_API_KEY`. Los bloques se quedan en la spec como `blocks_draft`.

## Personajes en pose (a partir de una descripción)

<details><summary>una guía de maniquí y dos personajes en cuatro orientaciones</summary>

![una guía de maniquí y dos personajes en cuatro orientaciones](docs/characters.png)

</details>

Un NPC que solo está de pie no necesita ilustración ni rig: funciona como un prop. Claude pone en pose un maniquí liso a la altura real de la persona y lo renderiza en cada orientación (4 u
8). El modelo de imagen lo viste como lo describas. La primera orientación se dibuja primero y las demás la siguen, así sigue siendo la misma persona.

```json
{ "name": "barista",
  "character": { "body": "woman", "height": 1.63, "build": "slim", "directions": ["south-east", "south-west", "north-east", "north-west"] },
  "description": "a cheerful young café barista: a short dark-brown bob, a cream cable-knit sweater under a forest-green apron, ..." }
```

`"body"` es el maniquí liso que se pone en la pose: `"man"`, `"woman"` o `"child"` - tres figuras calvas que vienen con SpriteCast. (Antes de 0.29 era una figura de bloques; los dos personajes de arriba se dibujaron sobre ella.)

El ancla está entre los pies. Unos $0.08 por la primera orientación y $0.09 por cada una de las demás.

<details>
<summary><b>Poses, tus propios ángulos, y volver a dibujar una orientación</b></summary>

**Poses.** El maniquí tiene articulaciones. `"pose"` es una de `stand` (por defecto), `wave`, `point`, `hold` (manos juntas delante: una taza,
una bandeja, un libro), `arms-crossed` o `walk` (a media zancada). Describe lo que va con ella ("waving hello", "holding a coffee cup"). O da los ángulos tú mismo, y Claude puede ajustarlos
por ti ("sube más el brazo") y comprobarlos en el render gratuito:

```json
"pose": { "base": "stand", "arm": { "left": [[150, 10], [170, 10]], "right": [[150, 10], [170, 10]] } }
```
Cada extremidad son dos partes, superior e inferior (`[out, forward]` grados cada una): girada hacia su lado y luego llevada hacia delante. `left` y
`right` son los de la propia figura.

Se puede girar una palma (`"palm": {"left": "front"}` - la mano abierta de un saludo mira al frente). Y un brazo no puede atravesar el cuerpo ni el otro brazo: una vez puesta la pose, lo que se solapa se separa a empujones, así los brazos cruzados quedan uno sobre el otro.

![seis poses en el maniquí de hombre, de mujer y de niño: de pie, saludar, señalar, sostener, brazos cruzados, andar](docs/mannequin-poses.png)

![un niño del pueblo saludando: la guía del maniquí de niño y el sprite terminado, de frente y de espaldas](docs/mannequin-figure.png)

**Imágenes sueltas.** Estas figuras en pose son una imagen por orientación; para una caminata, ver [Personajes que caminan](#personajes-que-caminan).
Revisa tú cada orientación (la comprobación del contorno no ve una cabeza girada hacia el lado equivocado); vuelve a dibujar una con
`draw <spec> --yes --again --only north-west`.

</details>

## Sombras que coinciden con el dibujo

La sombra de la guía 3D es correcta para cosas sólidas como los muebles. Pero un dibujo tiene cosas que los bloques no tienen: pelo, la capucha de un abrigo,
hojas que se salen de una maceta.

<details>
<summary><b>Cómo se calcula la sombra</b></summary>

Así que SpriteCast también renderiza un **mapa de alturas** de la guía: a qué altura del suelo está cada píxel. Un punto a h metros de altura proyecta su
sombra a un paso fijo en pantalla (h por el desplazamiento de la luz), sea cual sea su profundidad. Así, cada píxel del dibujo toma la altura de
la guía que tiene debajo, o del píxel de guía más cercano para el pelo o las hojas que sobresalen de la guía, y se desplaza ese paso.

La forma es la del dibujo. Dónde empieza es cosa del modelo 3D: cada pie empieza su propia sombra, y la sombra de una maceta empieza en su
base. Solo lo que toca el suelo tiene que ser exacto. Más arriba (del 10 % al 35 % de la altura del objeto) la altura pasa suavemente a una
altura suave leída de la pantalla, así el pelo, los sombreros y las hojas proyectan una sombra natural en lugar de los bordes duros de la guía. Donde se apoya
(la guía hasta 12 cm: zapatos, la base de una maceta) se añade la propia sombra 3D de la guía, así la sombra se une al objeto como lo haría una real:
del lado opuesto a la luz, nunca delante. Las figuras en pose y las cosas `loose` la reciben; los props sólidos mantienen la sombra
3D, y los personajes que caminan proyectan la de su propio cuerpo 3D (arriba). Elige con `"shadow": "drawn" | "guide"`.

</details>

<details><summary>sombras a partir de los bloques y a partir del dibujo</summary>

![sombras a partir de los bloques y a partir del dibujo](docs/shadows.png)

</details>

**La sombra de un personaje que camina es la luz tal como cae** (desde 0.20): el cuerpo 3D en su pose se aplasta contra el suelo en 16 direcciones del disco
del sol y 48 del cielo, y se suma lo que tapa cada una: la misma cuenta que [la sombra horneada de un objeto](#light-shadow-wind). Por eso es
profunda donde pisan los pies y bajo el cuerpo y pálida en su borde lejano, y cambia con la pose de cada fotograma. Las tiras se muestran con el
`shadow_alpha` de character.json (0,56); los sets en pixel art la reciben en cinco pasos. `"shadow": "flat"` en la spec conserva la forma dura de antes.

<details><summary>la niña del impermeable caminando, corriendo y saltando sobre su sombra</summary>

![la niña del impermeable caminando, corriendo y saltando sobre su sombra: a la izquierda, como era, una forma dura de una sola intensidad; a la derecha, como cae la luz, profunda bajo los pies y suave y pálida en el borde](docs/character-shadow.png)

</details>

## Cámaras

Isométrico 2:1 (por defecto, 30° hacia abajo), isométrico real, cenital 3/4, frontal, o `{"pitch": 40, "yaw": 30}` para tu propio ángulo - [la tabla](docs/guide/props.md#cameras) (en inglés).

## Llevarlo a tu motor

`export.py <name>/out` (gratis) escribe archivos listos para **Godot 4, Unity, Phaser 3 y Aseprite**: el cuerpo, su sombra y el efecto del golpe, reproducidos por nombre (`play("walk", "south-east")`). Los objetos se exportan a Phaser y Godot con su sombra, luz, viento y colisión. O lee tú mismo los números de `sprite.json` / `character.json`. **[docs/guide/engines.md](docs/guide/engines.md)** (en inglés) - también cómo funciona paso a paso, soluciones a errores comunes y qué se envía adónde.

## Instalación

En una terminal:
```
claude plugin marketplace add Sunghwan0112/spritecast
claude plugin install spritecast@spritecast
```
o dentro de Claude Code: `/plugin marketplace add Sunghwan0112/spritecast`, y luego `/plugin install spritecast@spritecast`.

**Además solo necesitas** Python 3.9+ y un navegador (Chrome, o Edge: todo Windows lo trae). La primera vez, Claude ejecuta la comprobación
de instalación (`doctor.py --fix`): crea su propio venv en `~/.cache/spritecast/` con los pocos paquetes necesarios (unos 10 s), no toca tu Python
y te dice para qué sirve cada cosa. No hay nada que instalar a mano.

<details>
<summary><b>Ejecutar los scripts tú mismo</b></summary>

**Ejecutar los scripts tú mismo.** Claude los ejecuta por ti. Para ejecutarlos a mano desde un clon de este repo, usa el Python que
`doctor.py` imprime en su última línea (`PYTHON=...`); después de `--fix` es `~/.cache/spritecast/venv/bin/python` (Windows:
`%USERPROFILE%\.cache\spritecast\venv\Scripts\python.exe`). Un `python` normal puede no tener los paquetes (`No module named ...`). Los comandos de abajo
lo escriben como `$PYTHON`:
```bash
python3 skills/spritecast/scripts/doctor.py --fix
PYTHON=$(python3 skills/spritecast/scripts/doctor.py | sed -n 's/^PYTHON=//p')
$PYTHON skills/spritecast/scripts/isoprop.py --help
```
En Windows, en PowerShell:
```powershell
python skills/spritecast/scripts/doctor.py --fix
$PYTHON = "$env:USERPROFILE\.cache\spritecast\venv\Scripts\python.exe"
& $PYTHON skills/spritecast/scripts/isoprop.py --help
```
Ahí, ejecuta los comandos `$PYTHON ...` de abajo como `& $PYTHON ...`.

</details>

| qué | para qué | ¿necesario? |
|---|---|---|
| Python 3.9+ | ejecuta los scripts | sí |
| numpy, pillow, scipy | recorte, ajuste, sombras | sí (se instala por ti) |
| playwright + Chrome o Edge | renderiza la guía 3D en tu ordenador (gratis) | sí (se instala por ti; se usa un navegador que ya tengas) |
| onnxruntime + un modelo de 224 MB | solo personajes: el recorte con IA que conserva zapatos blancos sobre papel blanco | personajes (se descarga una vez, solo) |
| `OPENAI_API_KEY` | dibujar | para dibujar |
| `TRIPO_API_KEY` | un modelo 3D: el de un personaje que camina (con su rig y su caminata), o el de un prop para más detalle | para personajes que caminan; no para props hechos con bloques, personajes en pose ni `creature.py` |

**Pruébalo primero, gratis, sin clave:** pídele a Claude *"prueba SpriteCast"*. Renderiza en tu ordenador la guía de uno de los ejemplos y
la termina con el dibujo que venía con el ejemplo (`isoprop.py try`), así ves todo el proceso antes de pagar nada.

<details>
<summary><b>Claves: dónde van, y la verificación de OpenAI</b></summary>

Claves: **en los ajustes del plugin.** Cuando activas SpriteCast, Claude Code te las pide (`/plugin` → SpriteCast → configure,
para cambiarlas más tarde): la clave de OpenAI, y la de Tripo si haces personajes que caminan - de la plataforma de API de Tripo, donde se compran los créditos de API
(75 por personaje, 30 por animal). Se guardan en el almacén de credenciales de tu sistema, enmascaradas, y se pasan a los scripts de SpriteCast cuando empieza una sesión. Una clave que ya esté en tu
entorno sigue funcionando cuando los ajustes no tienen ninguna:

```bash
export OPENAI_API_KEY=sk-...          # macOS / Linux (add it to ~/.zshrc or ~/.bashrc to keep it)
```
```powershell
setx OPENAI_API_KEY "sk-..."          # Windows (then open a new terminal)
```
En Windows, los ajustes solo llegan a los scripts cuando Claude Code ejecuta sus comandos en Git Bash (lo que hace por defecto si Git está instalado); en
PowerShell usa el entorno. En los dos casos, configura o cambia una clave antes de iniciar Claude Code: una configurada mientras se ejecuta solo se ve
tras reiniciar. Tu clave se queda en tu ordenador; solo se envía a OpenAI.

OpenAI puede pedirte que verifiques tu organización antes de que una clave pueda usar modelos de imagen (platform.openai.com → Settings →
Organization): hazlo una vez antes de tu primer dibujo.

</details>

Todo se ejecuta en tu ordenador salvo el dibujo (OpenAI) y los modelos 3D (Tripo, o Meshy si lo eliges). [Qué se envía adónde y qué se descarga](docs/guide/engines.md#what-it-sends-and-fetches) (en inglés).

## Hoja de ruta

Lo que está previsto a continuación, más o menos en este orden (sin fechas: cambia según los comentarios):
- **Poses ajustadas a cada asiento, y montar**: una pose por asiento, y personajes en carros y vehículos.
- **Objetos que giran**: un vehículo que gira suave en vez de saltar entre 8 orientaciones.
- **Versiones nocturnas**: una máscara de lo que da luz (ventanas, bombillas, neón).
- **Objetos atravesables, automáticos**: la pieza delantera calculada desde la guía 3D (hoy se pinta en la página de retoque).
- **Más cosas que sostener** (una espada, un bastón) y efectos sin objeto (una patada, el chapoteo de un paso).
- **Sprites pequeños**: el diseño pequeño desde el normal en un paso, y una cara a 32 px sin retoque.
- **Exportación a motores para los sets de píxeles.**

Consulta [CHANGELOG.md](CHANGELOG.md) para ver qué cambió en cada versión.

## Comentarios

Los comentarios deciden lo que viene después, y lo que cambió gracias a ellos se marca en el changelog.
- **Algo se rompió**: abre un [issue](https://github.com/Sunghwan0112/spritecast/issues/new/choose) con el formulario de bug: tu sistema operativo, la versión de Python,
  el comando y el mensaje son lo que más ayuda.
- **Una idea o una función que falta**: el formulario de funciones en [issues](https://github.com/Sunghwan0112/spritecast/issues/new/choose).
- **Enseña lo que has hecho, o pregunta cómo**: [Discussions](https://github.com/Sunghwan0112/spritecast/discussions).

## Notas
- El resultado es tuyo.
- Deja fuera de las descripciones las marcas reales, los logotipos y los personajes de juegos existentes.
- No uses la obra de un artista vivo como imagen de estilo sin su permiso.
- Una `photo` para el parecido de un personaje: solo de alguien que lo haya aceptado.
- Los props sólidos reciben la sombra 3D de sus bloques; las figuras en pose y las cosas `loose`, una sombra con la forma del propio dibujo (ver Sombras);
  los personajes que caminan, la de su cuerpo 3D.
- Ajustes: `SPRITECAST_MODEL` (el valor por defecto es `gpt-image-2.6-sunburst`; con `gpt-image-2.5-sunburst` dibuja el modelo anterior) y `SPRITECAST_QUALITY` (`low` | `medium` | `high`).

## Preguntas frecuentes
- **¿Cuánto cuesta?** Mira [lo que cuesta cada cosa](#cost), cerca del principio.
- **¿Qué claves necesito?** `OPENAI_API_KEY` para dibujar, `TRIPO_API_KEY` para personajes que caminan y animales (Meshy opcional). Dónde
  van, y la verificación de OpenAI: [Claves](#instalación).
- **¿No es esto arte con IA?** Sí: un modelo de imagen hace la pintura; el tamaño, el ángulo de cámara, la
  caminata y las sombras salen del 3D ([Por qué funciona](#por-qué-funciona)). Puedes dar tu propio arte como estilo, o poner `"draw": false` para que ningún modelo de imagen dibuje los fotogramas
  de un personaje que camina: los renders 3D son los fotogramas. El turnaround se sigue dibujando, a menos que traigas tu propio modelo con rig
  ([Sin dibujo](#sin-dibujo-los-renders-3d-como-fotogramas)).
- **¿Tengo que dibujar el pixel art fotograma a fotograma?** No. El modelo de imagen dibuja a partir de los renders 3D y la limpieza es automática; cuántos fotogramas van en una hoja también se calcula por el tamaño de los renders. Lo que queda son unos pocos píxeles por fotograma en el [editor de píxeles](#pixel-art-tamaño-arcade).
- **¿Qué no hace?** Los personajes que caminan parten de una ilustración de frente, erguidos. El pixel art funciona a 96 px, y a 64 px para un personaje
  diseñado pequeño; un juego de 32 px se genera a partir del de 64, con caras más toscas
  ([Hoja de ruta](#hoja-de-ruta)). Las imágenes sueltas en pose (saludar, señalar, sostener...) solo necesitan una descripción. Las cosas grandes y planas como las alfombras quedan mejor dibujadas en vista cenital y sesgadas sobre el suelo
  ([consejos](skills/spritecast/reference/tips.md)). Revisa tú los resultados: la comprobación del contorno no ve una cabeza girada hacia el lado equivocado.
- **¿Qué motor?** Cualquiera que acepte PNG: recibes el sprite, su sombra y el ancla en JSON. Ver
  [Llevarlo a tu motor](#llevarlo-a-tu-motor) para Phaser, Godot y Unity.

## Licencia
MIT: el código y los ejemplos (imágenes, tiras y el modelo con rig de la chica de la lluvia por igual). three.js (incluido en `skills/spritecast/scripts/vendor/three`) es MIT, © three.js authors. Los efectos de `skills/spritecast/effects/pvfx` son PVFX Foundry de Pixel VFX Studio, CC0 1.0 (su LICENSE.txt allí). Los movimientos de `skills/spritecast/motions` son CC0 1.0: la Universal Animation Library 1 y 2 (Standard) de Quaternius, y RobotExpressive de Tomás Laulhé (convertido por Don McCurdy para three.js) - su licencia y readme están allí. Las imágenes de los efectos suaves en `skills/spritecast/effects/smooth` son del Particle Pack de Kenney (kenney.nl), CC0 1.0 (License-Kenney.txt allí); las bandas de corte se hicieron aquí. La pistola en `skills/spritecast/props` se hizo con Tripo a partir de palabras y es MIT como el resto.
