# Novidades do port

O Otavix Launcher mostra este arquivo na página "Novidades" do jogo. Cada atualização tem um título
"## <data> · <versão>" e o texto em português (### pt) e inglês (### en). As mais novas ficam em cima.

## 13/12/2026 · 0.1.2
### pt
- **Motor PS2 0.1.46:** o relógio dos temporizadores do console deixa de perder tiques quando o PC compensa um atraso, e o gerador de números aleatórios do processador vetorial (VU0) passa a ser um só para o jogo todo, como no console (antes cada thread tinha o seu). Neste jogo, nos testes (Windows e Linux), salvar e carregar seguem funcionando e o jogo segue igual.
### en
- **PS2 engine 0.1.46:** the console timers no longer drop ticks when the PC catches up after a delay, and the vector unit (VU0) random number generator is now a single one for the whole game, as on the console (each thread used to have its own). In this game, in testing (Windows and Linux), saving and loading still work and the game behaves the same.
### es
- **Motor PS2 0.1.46:** los temporizadores de la consola ya no pierden tics cuando el PC recupera un retraso, y el generador de números aleatorios del procesador vectorial (VU0) pasa a ser uno solo para todo el juego, como en la consola (antes cada hilo tenía el suyo). En este juego, en las pruebas (Windows y Linux), guardar y cargar siguen funcionando y el juego sigue igual.

## 13/12/2026 · 0.1.1
### pt
- **Processador de geometria (VU1) nativo:** o gerador traduz os microprogramas do VU1 do jogo para código nativo (antes rodavam num interpretador). No PC de teste a cena de abertura em Kyoto foi de 20 para 60 fps e o jogo fica entre 57 e 60 fps.
- **Motor PS2 0.1.45:** o motor passa a ler o processador de geometria (VU1) também de arquivos do disco, lê imagens da parte gráfica pelo canal de vídeo sem travar e corrige a leitura de arquivos do disco. Neste jogo, nos testes (Windows e Linux), salvar e carregar seguem funcionando e o jogo segue igual.
### en
- **Native geometry processor (VU1):** the generator translates the game's VU1 microprograms into native code (they used to run in an interpreter). On the test PC the Kyoto intro scene went from 20 to 60 fps and gameplay stays between 57 and 60 fps.
- **PS2 engine 0.1.45:** the engine can now read the geometry processor (VU1) code from the disc's files too, reads images back from the graphics chip through the video channel without stalling, and fixes reading files from the disc. In this game, in testing (Windows and Linux), saving and loading still work and the game behaves the same.
### es
- **Procesador de geometría (VU1) nativo:** el generador traduce los microprogramas del VU1 del juego a código nativo (antes iban en un intérprete). En el PC de prueba la escena de introducción en Kioto pasó de 20 a 60 fps y el juego se mantiene entre 57 y 60 fps.
- **Motor PS2 0.1.45:** el motor ahora también lee el código del procesador de geometría (VU1) de los archivos del disco, lee imágenes de la parte gráfica por el canal de vídeo sin trabarse y corrige la lectura de archivos del disco. En este juego, en las pruebas (Windows y Linux), guardar y cargar siguen funcionando y el juego sigue igual.

## 08/12/2026 · 0.1.0
### pt
- **Jogável no Windows (em desenvolvimento):** a abertura, os filmes, a cena de Paris e o início do jogo no templo Honnoji rodam com o motor PS2 0.1.43, com imagem e som. Nos testes, salvar no espelho de save e carregar pelo menu principal funcionaram, e o save state salva e carrega. Ainda em teste: o restante do jogo.
- **Linux / SteamOS (em desenvolvimento):** pelo Proton, num portátil com Linux (Legion Go S), gera do zero, roda a abertura e a cena de Paris com som, e o save state salva e carrega. O salvamento no espelho ainda não foi testado no Linux.
- **Defeito conhecido:** depois de carregar um save pelo menu principal, o fundo da tela de salvar aparece listrado; o salvamento funciona.
- O gerador traduz também os 188 blocos de código que o jogo carrega do disco para cada área (de `IMAGE.AFS`, tirados da sua ISO), por isso a geração demora mais que nos outros ports.
### en
- **Playable on Windows (in development):** the intro, the movies, the Paris scene and the start of the game at Honnoji temple run with PS2 engine 0.1.43, with picture and sound. In testing, saving at the save mirror and loading from the main menu worked, and save states save and load. Still being tested: the rest of the game.
- **Linux / SteamOS (in development):** through Proton, on a Linux handheld (Legion Go S), it generates from scratch, runs the intro and the Paris scene with sound, and save states save and load. Saving at the mirror has not been tested on Linux yet.
- **Known issue:** after loading a save from the main menu, the save screen background looks striped; saving still works.
- The generator also translates the 188 code blocks the game loads from the disc for each area (from `IMAGE.AFS`, taken from your ISO), so generation takes longer than in the other ports.
### es
- **Jugable en Windows (en desarrollo):** la introducción, los videos, la escena de París y el comienzo del juego en el templo Honnoji funcionan con el motor PS2 0.1.43, con imagen y sonido. En las pruebas, guardar en el espejo de guardado y cargar desde el menú principal funcionaron, y el save state guarda y carga. Aún en prueba: el resto del juego.
- **Linux / SteamOS (en desarrollo):** con Proton, en una portátil con Linux (Legion Go S), se genera desde cero, funcionan la introducción y la escena de París con sonido, y el save state guarda y carga. Guardar en el espejo todavía no se probó en Linux.
- **Defecto conocido:** después de cargar una partida desde el menú principal, el fondo de la pantalla de guardar aparece con rayas; el guardado funciona.
- El generador también traduce los 188 bloques de código que el juego carga del disco para cada zona (de `IMAGE.AFS`, tomados de tu ISO), por eso la generación tarda más que en los otros ports.

## 06/11/2026 · 0.0.2
### pt
- O port vai usar o **motor PS2 próprio** do projeto (tradutor e runtime feitos aqui), que o gerador vai baixar pronto.
### en
- The port will use the project's **own PS2 engine** (translator and runtime made here), which the generator will download prebuilt.

## 26/10/2026 · 0.0.1
### pt
- **Página criada.** O port ainda vai começar: primeiro estamos fortalecendo a base comum dos ports de PS2 com os quatro primeiros jogos. Você vai precisar da ISO da versão europeia (SLES-51914).
### en
- **Page created.** The port has not started yet: we are first strengthening the shared PS2 base with the first four games. You will need the European release ISO (SLES-51914).
