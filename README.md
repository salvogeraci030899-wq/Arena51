# Arena 51

FPS arena per iPhone (anche con controller e occhiali RayNeo GT Max) con il ciclo di combattimento dei Doom recenti, gli alieni e gli effetti del rave di [A51](https://github.com/salvogeraci030899-wq/area51).

Tutto in un solo file: `index.html` (three.js r160 da CDN). I modelli sono in `assets/`.

## Come si gioca

- **Motosega → munizioni**: fa a pezzi un alieno e fa cadere munizioni. Il carburante si ricarica fino a una tacca.
- **Fiamma → armatura**: brucia gli alieni; ogni colpo su un alieno in fiamme fa cadere armatura.
- **Esecuzione → salute**: quando un alieno lampeggia, il pugno diventa "ESEGUI".
- Armi: fucile, doppietta, plasma, razzi (rocket jump possibile).
- Movimento: corsa, doppio salto, scatto (2 cariche), pedane di lancio, scale.

| | Touch | Controller | Tastiera |
|---|---|---|---|
| Muovi / guarda | sinistra / destra (anche trascinando da SPARA) | stick | WASD + mouse |
| Spara | SPARA | RT | clic |
| Salta / scatto | SALTA / SCATTO | A / B | Spazio / Shift |
| Pugno / esecuzione | PUGNO | LT o R3 | F |
| Motosega / fiamma | SEGA / FIAMMA | X / LB | E / Q |
| Arma | ARMA o 1-4 | Y, RB, croce | 1-4, rotella |

## Dentro A51-MP

In [A51 - Music Player](https://github.com/salvogeraci030899-wq/area51), nella location **Base 51**, avvicinati alla pedana del DJ e tocca **Gioca ad Arena 51**: il gioco si apre a tutto schermo (`?embed=1`), la musica del rave si mette in pausa e **Torna al rave** (schermata iniziale, pausa o fine partita) ti riporta in pista.

## Arena

Tre piani: piano terra (piattaforme, pilastri), balconata a 5 m con due ponti, torri d'angolo a 9,5 m. Scale ai lati, pedane verdi per salire.

## Nemici

- **Grigio**: spara energia dagli occhi.
- **Colosso**: carica corpo a corpo.
- **Psionico**: fluttua e spara raffiche ad arco.
- **Disco**: piccolo UFO volante.

## Grafica ed effetti

Luce principale dal raggio della nave madre e occhio di bue con ombre, pavimento bagnato con riflessi, ombre di contatto, contorno luminoso sugli alieni, laser, coni di luce nel fumo, nebbia bassa, polvere, riflessi sulla lente, scie sulle luci, drop psichedelici, effetto ubriaco, colori che cambiano ogni 16 battute. Techno a 128 BPM generata dal gioco.

Nella schermata iniziale: **Musica**, **Grafica alta ed effetti** (riflessi, scie, seconda ombra), **Effetto ubriaco**.

## Pubblicare con GitHub Pages

Settings → Pages → Source: *Deploy from a branch* → `main` / root. Il gioco sarà su `https://salvogeraci030899-wq.github.io/Arena51/`.

## Modelli

Armi: *Ultimate Gun Pack* di Quaternius (CC0), versioni .glb dal repository [series-ai/jam-ready-assets](https://github.com/series-ai/jam-ready-assets): `Shotgun_ShortStock` (fucile), `Shotgun_SawedOff` (doppietta), `Bullpup_2` (plasma), `Bullpup_3` (razzi), in `assets/weapons/`. Le parti luminose sono aggiunte dal gioco.


Da A51, tutti da Sketchfab con licenza [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (texture ridotte):

| Modello | Autore | File |
|---|---|---|
| [Alien Walk](https://sketchfab.com/3d-models/alien-walk-f339a62af93d406caa64aad1c7851838) | ShaxerTakkuY | `assets/alien.glb` |
| [UFO](https://sketchfab.com/3d-models/ufo-75655f43c4fc4c56ab60746caf7119fe) | sebslom | `assets/ufo.glb` |
| [Line Array](https://sketchfab.com/3d-models/line-array-cc558455c6d141ccb69c23222af46c8a) | Wilmer Jose Saumeth Suarez | `assets/linearray.glb` |
| [Moving Head Beam (low Poly)](https://sketchfab.com/3d-models/moving-head-beam-low-poly-51c5372660b44a508cb8a273203da0d9) | Lord Henry | `assets/beam.glb` |
| Billions stars Skybox HDRI panorama | Aliaksandr.melas | `assets/sky.jpg` |
