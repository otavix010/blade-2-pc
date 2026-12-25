# Novidades do port

O Otavix Launcher mostra este arquivo na página "Novidades" do jogo. Cada atualização tem um título
"## <data> · <versão>" e o texto em português (### pt), inglês (### en) e espanhol (### es). As mais novas ficam em cima.

## 25/12/2026 · 0.1.20
### pt
- **Imagem:** o medidor de vida, a arma e a pontuação agora ficam sempre visíveis; antes sumiam ou piscavam.
- **Menus:** o fundo aparece e os textos dos menus, da pausa e dos diálogos não saem mais com letras trocadas ou blocos.
- **Save state:** os estados salvos nas versões anteriores não carregam nesta: crie um novo depois de atualizar. O salvamento do próprio jogo continua valendo.
### en
- **Graphics:** the health gauge, weapon and score now stay visible; they used to disappear or flicker.
- **Menus:** the background is shown, and menu, pause and dialogue text no longer has swapped letters or blocks.
- **Save states:** states saved in earlier versions do not load in this one: create a new one after updating. The game's own saves still work.
### es
- **Imagen:** el medidor de vida, el arma y la puntuación ahora se ven siempre; antes desaparecían o parpadeaban.
- **Menús:** el fondo aparece y los textos de los menús, de la pausa y de los diálogos ya no salen con letras cambiadas ni bloques.
- **Estados guardados:** los estados guardados en versiones anteriores no cargan en esta: crea uno nuevo después de actualizar. Las partidas guardadas del propio juego siguen sirviendo.

## 24/12/2026 · 0.1.19
### pt
- **Gerador:** quando falta o Visual Studio Build Tools ou o Windows SDK, a mensagem do gerador agora aparece em português, inglês e espanhol.
### en
- **Generator:** when Visual Studio Build Tools or the Windows SDK is missing, the generator message now appears in Portuguese, English and Spanish.
### es
- **Generador:** cuando falta Visual Studio Build Tools o el Windows SDK, el mensaje del generador ahora aparece en portugués, inglés y español.

## 22/12/2026 · 0.1.18
### pt
- **Gerador:** nas compilações longas, o aviso "ainda compilando" passa a mostrar o uso de processador e de memória do compilador e a memória livre do PC (no Windows).
- **Gerador:** ao escolher uma ISO que não tem o jogo, a mensagem agora explica o que houve e qual disco usar.
- **Gerador:** se o executável do jogo sumir da pasta do disco extraído, o gerador percebe e extrai o disco de novo.
- **Linux:** as ferramentas de compilação que não estiverem mais na pasta pessoal são refeitas na mesma tentativa.
### en
- **Generator:** during long compilations, the "still compiling" notice now shows the compiler's processor and memory use and the PC's free memory (on Windows).
- **Generator:** when the chosen ISO does not contain the game, the message now explains what happened and which disc to use.
- **Generator:** if the game's executable goes missing from the extracted disc folder, the generator notices and extracts the disc again.
- **Linux:** build tools no longer present in the home folder are set up again in the same attempt.
### es
- **Generador:** en las compilaciones largas, el aviso "todavía compilando" ahora muestra el uso de procesador y de memoria del compilador y la memoria libre del PC (en Windows).
- **Generador:** al elegir una ISO que no contiene el juego, el mensaje ahora explica qué pasó y qué disco usar.
- **Generador:** si el ejecutable del juego desaparece de la carpeta del disco extraído, el generador lo detecta y extrae el disco de nuevo.
- **Linux:** las herramientas de compilación que ya no estén en la carpeta personal se vuelven a preparar en el mismo intento.

## 13/12/2026 · 0.1.17
### pt
- **Motor PS2 0.1.46:** o relógio dos temporizadores do console deixa de perder tiques quando o PC compensa um atraso, e o gerador de números aleatórios do processador vetorial (VU0) passa a ser um só para o jogo todo, como no console (antes cada thread tinha o seu). Neste jogo, nos testes (Windows e Linux), salvar e carregar seguem funcionando e o jogo segue igual.
### en
- **PS2 engine 0.1.46:** the console timers no longer drop ticks when the PC catches up after a delay, and the vector unit (VU0) random number generator is now a single one for the whole game, as on the console (each thread used to have its own). In this game, in testing (Windows and Linux), saving and loading still work and the game behaves the same.
### es
- **Motor PS2 0.1.46:** los temporizadores de la consola ya no pierden tics cuando el PC recupera un retraso, y el generador de números aleatorios del procesador vectorial (VU0) pasa a ser uno solo para todo el juego, como en la consola (antes cada hilo tenía el suyo). En este juego, en las pruebas (Windows y Linux), guardar y cargar siguen funcionando y el juego sigue igual.

## 13/12/2026 · 0.1.16
### pt
- **Motor PS2 0.1.45:** o motor passa a ler o processador de geometria (VU1) também de arquivos do disco, lê imagens da parte gráfica pelo canal de vídeo sem travar e corrige a leitura de arquivos do disco. Neste jogo, nos testes (Windows e Linux), salvar e carregar seguem funcionando e o jogo segue igual.
### en
- **PS2 engine 0.1.45:** the engine can now read the geometry processor (VU1) code from the disc's files too, reads images back from the graphics chip through the video channel without stalling, and fixes reading files from the disc. In this game, in testing (Windows and Linux), saving and loading still work and the game behaves the same.
### es
- **Motor PS2 0.1.45:** el motor ahora también lee el código del procesador de geometría (VU1) de los archivos del disco, lee imágenes de la parte gráfica por el canal de vídeo sin trabarse y corrige la lectura de archivos del disco. En este juego, en las pruebas (Windows y Linux), guardar y cargar siguen funcionando y el juego sigue igual.

## 08/12/2026 · 0.1.15
### pt
- **Motor PS2 0.1.43:** o motor ganha o que o Onimusha 3 precisou para rodar: blocos de código que o jogo carrega do disco, correções no processador de entrada e saída (IOP), na comunicação com ele (SIF), nos vídeos (IPU/MPEG) e nas transferências de memória (DMA). Neste jogo, nos testes (Windows e Linux), salvar e carregar seguem funcionando e o jogo segue igual.
### en
- **PS2 engine 0.1.43:** the engine gains what Onimusha 3 needed to run: code blocks the game loads from the disc, and fixes to the input/output processor (IOP), its communication channel (SIF), video playback (IPU/MPEG) and memory transfers (DMA). In this game, in testing (Windows and Linux), saving and loading still work and the game behaves the same.
### es
- **Motor PS2 0.1.43:** el motor gana lo que Onimusha 3 necesitó para funcionar: bloques de código que el juego carga del disco, y correcciones en el procesador de entrada y salida (IOP), en su comunicación (SIF), en los videos (IPU/MPEG) y en las transferencias de memoria (DMA). En este juego, en las pruebas (Windows y Linux), guardar y cargar siguen funcionando y el juego sigue igual.

## 08/12/2026 · 0.1.14
### pt
- **Aviso corrigido:** as letras trocadas no menu de pausa e no menu de controles, e os blocos no menu de escolha da fase, acontecem também no Windows, não só no Linux; os menus continuam funcionando. Só no Linux: em parte dos testes a imagem saiu com tela preta, cores chapadas ou menus quebrados, e uma vez o jogo travou no início da fase. Ainda estamos investigando; se acontecer, feche e abra o jogo de novo.
### en
- **Notice corrected:** the scrambled letters in the pause menu and the controls menu, and the blocks in the level select menu, also happen on Windows, not only on Linux; the menus still work. Linux only: in some test runs the picture came out with a black screen, flat colors or broken menus, and once the game froze at the start of the level. We are still investigating; if it happens, close and reopen the game.
### es
- **Aviso corregido:** las letras cambiadas en el menú de pausa y en el menú de controles, y los bloques en el menú de selección de nivel, también ocurren en Windows, no solo en Linux; los menús siguen funcionando. Solo en Linux: en parte de las pruebas la imagen salió con pantalla negra, colores planos o menús rotos, y una vez el juego se congeló al inicio del nivel. Todavía lo estamos investigando; si ocurre, cierra y vuelve a abrir el juego.

## 07/12/2026 · 0.1.13
### pt
- **Motor PS2 0.1.42:** o motor ganha um ajuste do relógio que garante ao jogo uma parte mínima de cada quadro quando o PC não dá conta; ele corrigiu o Ghost Rider, que podia ficar parado na tela de carregamento. Neste jogo o ajuste fica desligado; nos testes (Windows e Linux), ele segue igual.
- **Linux:** às vezes a imagem sai com blocos ou cores erradas, ou o texto dos menus sai embaralhado, e num dos testes o jogo travou no início da fase. É intermitente, já acontecia antes desta versão e ainda estamos investigando; se acontecer, feche e abra o jogo de novo.
### en
- **PS2 engine 0.1.42:** the engine gains a clock setting that guarantees the game a minimum share of each frame when the PC cannot keep up; it fixed Ghost Rider, which could stay stuck on the loading screen. In this game the setting stays off; in testing (Windows and Linux), it behaves the same.
- **Linux:** sometimes the picture shows blocks or wrong colors, or menu text comes out scrambled, and in one test the game froze at the start of the level. It is intermittent, it already happened before this version and we are still investigating; if it happens, close and reopen the game.
### es
- **Motor PS2 0.1.42:** el motor gana un ajuste del reloj que le garantiza al juego una parte mínima de cada cuadro cuando el PC no da abasto; corrigió Ghost Rider, que podía quedarse detenido en la pantalla de carga. En este juego el ajuste queda desactivado; en las pruebas (Windows y Linux), sigue igual.
- **Linux:** a veces la imagen sale con bloques o colores erróneos, o el texto de los menús sale revuelto, y en una de las pruebas el juego se congeló al inicio del nivel. Es intermitente, ya ocurría antes de esta versión y todavía lo estamos investigando; si ocurre, cierra y vuelve a abrir el juego.

## 06/12/2026 · 0.1.12
### pt
- **Motor PS2 0.1.41:** o motor ganha funções novas usadas pelo Dirge of Cerberus (módulos carregados pelo próprio IOP, o modo MFIFO do DMA e a leitura de imagens do GS pela VIF1) e passa a gravar o registrador de erros da VIF1. Nos testes, este jogo segue igual.
- **Gerador:** com o Visual Studio em português, um código traduzido de novo podia ir para o executável com a versão antiga; agora o gerador recompila o jogo nesse caso.
### en
- **PS2 engine 0.1.41:** the engine gains new features used by Dirge of Cerberus (modules loaded by the IOP itself, the DMA MFIFO mode and reading GS images through VIF1) and now stores the VIF1 error register. In testing, this game behaves the same.
- **Generator:** with Visual Studio in Portuguese, retranslated code could end up in the executable as the old version; the generator now rebuilds the game in that case.
### es
- **Motor PS2 0.1.41:** el motor gana funciones nuevas usadas por Dirge of Cerberus (módulos cargados por el propio IOP, el modo MFIFO del DMA y la lectura de imágenes del GS por la VIF1) y ahora guarda el registro de errores de la VIF1. En las pruebas, este juego sigue igual.
- **Generador:** con Visual Studio en portugués, el código traducido de nuevo podía quedar en el ejecutable con la versión antigua; ahora el generador recompila el juego en ese caso.

## 06/12/2026 · 0.1.11
### pt
- **Motor PS2 0.1.40:** corrige duas falhas do motor achadas no Drakengard e no Drakengard 2: a cópia entre o scratchpad e a memória da VU0 não acontecia (o mundo 3D saía em triângulos lisos), e o VIF lia os dados errado quando o jogo nunca configura o ciclo de desempacotamento. Nos testes, este jogo segue igual.
- **Linux (beta):** o gerador recomenda o GE-Proton (testado: GE-Proton 11), como o README.
### en
- **PS2 engine 0.1.40:** fixes two engine bugs found in Drakengard and Drakengard 2: copies between the scratchpad and VU0 memory did not happen (the 3D world came out as flat triangles), and the VIF misread data when a game never sets the unpack cycle. In testing, this game behaves the same.
- **Linux (beta):** the generator recommends GE-Proton (tested: GE-Proton 11), like the README.
### es
- **Motor PS2 0.1.40:** corrige dos fallos del motor encontrados en Drakengard y Drakengard 2: la copia entre el scratchpad y la memoria de la VU0 no ocurría (el mundo 3D salía en triángulos lisos), y el VIF leía mal los datos cuando el juego nunca configura el ciclo de desempaquetado. En las pruebas, este juego sigue igual.
- **Linux (beta):** el generador recomienda GE-Proton (probado: GE-Proton 11), como el README.

## 06/12/2026 · 0.1.10
### pt
- **Etapa 6 (compilar) sem parecer travada:** os pedaços grandes do jogo levam de 5 a 30 minutos cada para compilar, e nesse tempo o log ficava parado na mesma linha. Agora, a cada minuto sem novidade, o gerador escreve "ainda compilando (N min; [x/y] prontos)", e é essa a linha que o launcher mostra.
- **Ícone do jogo:** a capa agora vem do servidor do launcher, a mesma imagem da página do jogo.
### en
- **Step 6 (build) no longer looks stuck:** the big parts of the game take 5 to 30 minutes each to compile, and meanwhile the log stayed on the same line. Now, every minute without news, the generator writes "ainda compilando (N min; [x/y] prontos)" ("still compiling"), and that is the line the launcher shows.
- **Game icon:** the cover now comes from the launcher server, the same image as the game page.
### es
- **Paso 6 (compilar) sin parecer colgado:** las partes grandes del juego tardan de 5 a 30 minutos cada una en compilar, y mientras tanto el log se quedaba en la misma línea. Ahora, cada minuto sin novedades, el generador escribe "ainda compilando (N min; [x/y] prontos)" ("todavía compilando"), y esa es la línea que muestra el launcher.
- **Icono del juego:** la portada ahora viene del servidor del launcher, la misma imagen de la página del juego.

## 05/12/2026 · 0.1.9
### pt
- **Motor PS2 0.1.39:** corrige um erro do motor nas contas de vetor (VU0) feitas fora da linha principal do jogo: o registrador vf0, que deve valer sempre (0, 0, 0, 1), começava zerado nelas. No Medal of Honor: European Assault isso travava o jogo; a correção vale para todos os ports.
- **Linux (beta):** o gerador do Linux aceita o executável do jogo numa subpasta do disco.
### en
- **PS2 engine 0.1.39:** fixes an engine bug in vector math (VU0) done outside the game's main thread: the vf0 register, which must always be (0, 0, 0, 1), started zeroed there. In Medal of Honor: European Assault this froze the game; the fix applies to every port.
- **Linux (beta):** the Linux generator accepts the game executable in a subfolder of the disc.
### es
- **Motor PS2 0.1.39:** corrige un error del motor en los cálculos de vectores (VU0) hechos fuera del hilo principal del juego: el registro vf0, que siempre debe valer (0, 0, 0, 1), empezaba en cero allí. En Medal of Honor: European Assault esto congelaba el juego; la corrección vale para todos los ports.
- **Linux (beta):** el generador de Linux acepta el ejecutable del juego en una subcarpeta del disco.

## 02/12/2026 · 0.1.8
### pt
- **Pasta no lugar da ISO:** se você escolher uma pasta, o gerador usa a .iso que estiver nela (até 2 níveis abaixo, como o launcher). Sem nenhuma, ele diz o que achou na pasta (ISO compactada, imagem em outro formato, arquivos extraídos do disco, imagem incompleta ou pasta vazia), em português, inglês e espanhol, em vez de um erro genérico. No Linux (`scripts/linux/gerar.sh`) vale o mesmo.
### en
- **Folder instead of the ISO:** if you choose a folder, the generator uses the .iso inside it (up to 2 levels down, like the launcher). If there is none, it says what it found in the folder (compressed ISO, image in another format, files extracted from the disc, incomplete image or empty folder), in Portuguese, English and Spanish, instead of a generic error. The same goes for Linux (`scripts/linux/gerar.sh`).
### es
- **Carpeta en lugar de la ISO:** si eliges una carpeta, el generador usa la .iso que haya en ella (hasta 2 niveles abajo, como el launcher). Si no hay ninguna, dice lo que encontró en la carpeta (ISO comprimida, imagen en otro formato, archivos extraídos del disco, imagen incompleta o carpeta vacía), en portugués, inglés y español, en lugar de un error genérico. En Linux (`scripts/linux/gerar.sh`) vale lo mismo.

## 02/12/2026 · 0.1.7
### pt
- **Linux (beta):** o `scripts/linux/gerar.sh` foi igualado ao dos outros ports (lê as listas do jogo.json do mesmo jeito que o gerar.ps1). Gere com `scripts/linux/gerar.sh --iso <a sua ISO>` e jogue pelo Proton com `jogar.sh`. No Windows nada muda.
### en
- **Linux (beta):** `scripts/linux/gerar.sh` now matches the other ports (it reads the jogo.json lists the same way as gerar.ps1). Generate with `scripts/linux/gerar.sh --iso <your ISO>` and play through Proton with `jogar.sh`. Nothing changes on Windows.
### es
- **Linux (beta):** el `scripts/linux/gerar.sh` quedó igual al de los demás ports (lee las listas del jogo.json igual que el gerar.ps1). Genera con `scripts/linux/gerar.sh --iso <tu ISO>` y juega con Proton mediante `jogar.sh`. En Windows no cambia nada.

## 28/11/2026 · 0.1.6
### pt
- **Motor PS2 0.1.38:** prepara o port para o Linux (Steam Deck e outros, pelo Proton): o save state funciona pelo Proton (lá o estado é gravado sem compressão) e um estado salvo no Windows mostra um aviso em vez de fechar o jogo. No Windows nada muda.
- **Linux (beta):** o port pode ser gerado no Linux com `scripts/linux/gerar.sh --iso <a sua ISO>` (as mesmas etapas do gerar.ps1; as ferramentas de compilação são baixadas na primeira vez) e roda pelo Proton com `jogar.sh`.
### en
- **PS2 engine 0.1.38:** gets the port ready for Linux (Steam Deck and others, through Proton): save states work through Proton (there the state is saved uncompressed) and a state saved on Windows shows a notice instead of closing the game. Nothing changes on Windows.
- **Linux (beta):** the port can be generated on Linux with `scripts/linux/gerar.sh --iso <your ISO>` (the same steps as gerar.ps1; the build tools are downloaded the first time) and runs through Proton with `jogar.sh`.
### es
- **Motor PS2 0.1.38:** prepara el port para Linux (Steam Deck y otros, con Proton): el save state funciona con Proton (allí el estado se guarda sin compresión) y un estado guardado en Windows muestra un aviso en vez de cerrar el juego. En Windows no cambia nada.
- **Linux (beta):** el port se puede generar en Linux con `scripts/linux/gerar.sh --iso <tu ISO>` (los mismos pasos que gerar.ps1; las herramientas de compilación se descargan la primera vez) y funciona con Proton mediante `jogar.sh`.

## 27/11/2026 · 0.1.5
### pt
- **Save state de volta no Blade II**, corrigido: F5 salva, F8 carrega, F6/F7 trocam o espaço (no controle, segure Select e aperte RB / LB). O defeito de imagem ao carregar (texturas com blocos e lixo colorido) foi corrigido no motor PS2 0.1.37.
- **Motor PS2 0.1.37:** o save state ficou mais confiável ao carregar um estado na mesma sessão: agora ele guarda também a textura que estava sendo enviada ao GS e a máscara de profundidade, e as texturas não ficam mais com blocos ou lixo colorido depois da carga. Estados salvos na versão anterior não carregam nesta; o aviso na tela explica.
- **Também no motor 0.1.37:** carregar um estado podia corromper a memória e fechar o jogo, e um dado lido como comando pelo VIF1 podia deixar texturas presas na fila (o salvamento era recusado e a imagem sujava). As duas coisas foram corrigidas.
### en
- **Save states are back in Blade II**, fixed: F5 saves, F8 loads, F6/F7 change the slot (on the controller, hold Select and press RB / LB). The picture defect when loading (textures with blocks and colored garbage) was fixed in PS2 engine 0.1.37.
- **PS2 engine 0.1.37:** save states are more reliable when loading a state in the same session: they now also keep the texture that was being sent to the GS and the depth mask, and textures no longer show blocks or colored garbage after loading. States saved in the previous version do not load in this one; the on-screen notice explains it.
- **Also in engine 0.1.37:** loading a state could corrupt memory and close the game, and data read as a command by the VIF1 could leave textures stuck in the queue (saving was refused and the picture got garbage). Both are fixed.
### es
- **El save state vuelve a Blade II**, corregido: F5 guarda, F8 carga, F6/F7 cambian el espacio (en el mando, mantén Select y pulsa RB / LB). El defecto de imagen al cargar (texturas con bloques y basura de colores) se corrigió en el motor PS2 0.1.37.
- **Motor PS2 0.1.37:** el save state es más fiable al cargar un estado en la misma sesión: ahora guarda también la textura que se estaba enviando al GS y la máscara de profundidad, y las texturas ya no quedan con bloques ni basura de colores después de cargar. Los estados guardados en la versión anterior no cargan en esta; el aviso en pantalla lo explica.
- **También en el motor 0.1.37:** cargar un estado podía corromper la memoria y cerrar el juego, y un dato leído como comando por el VIF1 podía dejar texturas atascadas en la cola (el guardado se rechazaba y la imagen se ensuciaba). Ambas cosas se corrigieron.

## 26/11/2026 · 0.1.4
### pt
- **Save state desligado temporariamente no Blade II** por um defeito de imagem ao carregar (texturas com blocos e lixo colorido depois de carregar um estado na mesma sessão). Volta numa próxima versão, já corrigido. O save do próprio jogo (cartão de memória) continua normal.
### en
- **Save states temporarily turned off in Blade II** because of a picture defect when loading (textures with blocks and colored garbage after loading a state in the same session). They come back in a future version, fixed. The game's own save (memory card) works as before.
### es
- **Save state desactivado temporalmente en Blade II** por un defecto de imagen al cargar (texturas con bloques y basura de colores después de cargar un estado en la misma sesión). Vuelve en una próxima versión, ya corregido. El guardado del propio juego (tarjeta de memoria) sigue igual.

## 25/11/2026 · 0.1.3
### pt
- **Motor PS2 0.1.36:** o primeiro save state da sessão ficou instantâneo (antes levava cerca de 1 s). Estados salvos na versão anterior não carregam nesta; o aviso na tela explica.
### en
- **PS2 engine 0.1.36:** the first save state of a session is now instant (it used to take about 1 s). States saved in the previous version do not load in this one; the on-screen notice explains it.
### es
- **Motor PS2 0.1.36:** el primer save state de la sesión ahora es instantáneo (antes tardaba cerca de 1 s). Los estados guardados en la versión anterior no cargan en esta; el aviso en pantalla lo explica.

## 24/11/2026 · 0.1.2
### pt
- **Salvar e carregar o estado (save state)**, como nos emuladores, em 9 espaços: F5 salva, F8 carrega, F6/F7 trocam o espaço; no controle, segure Select e aperte RB (salvar) ou LB (carregar). Um aviso na tela confirma. Os estados valem para esta versão do port; dá para desligar na página Controles do launcher.
### en
- **Save states**, like in emulators, in 9 slots: F5 saves, F8 loads, F6/F7 change the slot; on the controller, hold Select and press RB (save) or LB (load). An on-screen notice confirms it. States work for this port version; they can be turned off in the launcher's Controls page.
### es
- **Guardar y cargar el estado (save state)**, como en los emuladores, en 9 espacios: F5 guarda, F8 carga, F6/F7 cambian el espacio; en el mando, mantén Select y pulsa RB (guardar) o LB (cargar). Un aviso en pantalla lo confirma. Los estados valen para esta versión del port; se pueden desactivar en la página Controles del launcher.

## 24/11/2026 · 0.1.1
### pt
- A parte gráfica do console passou para a **placa de vídeo**: acabou a travada de cerca de 1 segundo em cenas pesadas e o processador fica mais livre. O texto dos menus continua certo.
### en
- The console's graphics now run on the **GPU**: the roughly 1-second freeze in heavy scenes is gone and the CPU has more headroom. Menu text still comes out right.
### es
- La parte gráfica de la consola pasó a la **tarjeta de video**: se acabó el congelamiento de cerca de 1 segundo en escenas pesadas y el procesador queda más libre. El texto de los menús sigue saliendo bien.

## 24/11/2026 · 0.1.0
### pt
- **Primeira versão jogável (beta).** O port gera o jogo a partir da sua ISO americana (SLUS-20360) e roda do começo: logos, menu, briefing e a primeira fase, a 30 FPS, que é o ritmo do jogo no PlayStation 2. Neste jogo a parte gráfica do console roda no processador, para o texto dos menus sair certo; por isso a resolução interna fica em 1x. Teclado e mouse junto com o controle (teclas trocadas na página Controles do launcher).
### en
- **First playable release (beta).** The port builds the game from your US ISO (SLUS-20360) and runs from the start: logos, menu, briefing and the first level, at 30 FPS, the game's own rate on the PlayStation 2. In this game the console's graphics run on the CPU so the menu text comes out right; that is why the internal resolution stays at 1x. Keyboard and mouse alongside the controller (keys changed in the launcher's Controls page).
### es
- **Primera versión jugable (beta).** El port genera el juego a partir de tu ISO estadounidense (SLUS-20360) y funciona desde el principio: logos, menú, briefing y el primer nivel, a 30 FPS, que es el ritmo del juego en PlayStation 2. En este juego la parte gráfica de la consola funciona en el procesador para que el texto de los menús salga bien; por eso la resolución interna se queda en 1x. Teclado y ratón junto con el mando (teclas cambiadas en la página Controles del launcher).

## 06/11/2026 · 0.0.2
### pt
- O port vai usar o **motor PS2 próprio** do projeto (tradutor e runtime feitos aqui), que o gerador vai baixar pronto.
### en
- The port will use the project's **own PS2 engine** (translator and runtime made here), which the generator will download prebuilt.

## 27/10/2026 · 0.0.1
### pt
- **Página criada.** O port ainda vai começar: primeiro estamos fortalecendo a base comum dos ports de PS2 com os quatro primeiros jogos. Você vai precisar da ISO da versão americana (SLUS-20360).
### en
- **Page created.** The port has not started yet: we are first strengthening the shared PS2 base with the first four games. You will need the American release ISO (SLUS-20360).
