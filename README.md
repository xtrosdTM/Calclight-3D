==============================================================================
 CALCLIGHT3D  -  GUIA COMPLETO                                  (c) VouxFy
==============================================================================

 Indice
  1. O que e a Calclight3D
  2. Instalar, compilar e abrir
  3. Como a engine funciona por dentro (arquitetura)
  4. Projetos, pastas e cenas
  5. O editor (paineis, atalhos, Play)
  6. Componentes (fisica, veiculos, agua, fumaca, terreno, audio, UI...)
  7. Graficos e desempenho
  8. SCRIPTS C#  (o jeito Unity)  <<< leia esta parte com calma
  9. Referencia da API de scripts (Engine.*)
 10. Exemplos de scripts prontos
 11. Online / multiplayer (Net, Chat)
 12. Blueprints (scripts visuais)
 13. Exportar o jogo (Build Game / Player)
 14. Problemas comuns e como resolver
 15. Limites conhecidos e o que vem depois
 16. Historico detalhado das funcoes (por versao de cena)


==============================================================================
 1. O QUE E A CALCLIGHT3D
==============================================================================
Engine 3D para Windows escrita em C++17, feita pra rodar bem ate em PC fraco
(GPU integrada), com:
  - Editor completo (Hierarquia, Inspetor, Assets, Console, abas Scene/Game/
    Script/Audio/Blueprint) desenhado em Win32/GDI.
  - Renderizador Direct3D 11 (sombras, AO, GI em tela, reflexos em tela,
    bloom, FXAA, agua, fumaca, terreno deformavel, LOD, oclusao, instancing).
  - Fisica propria (colisores, corpos rigidos, softbody, corda, tecido, ragdoll,
    veiculos com suspensao, flutuacao).
  - Audio 3D proprio (mixer por software, oclusao, reverb por ambiente).
  - Scripts em C# no estilo Unity (arquivo .cs na pasta Assets, compila sozinho).
  - Blueprints (scripts visuais) e UI 2D.
  - Rede online para scripts (host + clientes, chat).
  - Player separado: o jogo exportado roda sem o editor.


==============================================================================
 2. INSTALAR, COMPILAR E ABRIR
==============================================================================
REQUISITOS
  - Windows 10/11 com GPU compativel com Direct3D 11.
  - g++ (MinGW-w64, por ex. de winlibs.com) para compilar a engine.
  - .NET SDK 8 ou mais novo (o SDK, nao so o Runtime) para os scripts C#.
    https://dotnet.microsoft.com/download

COMPILAR E ABRIR
  1. De dois cliques no  run.bat . Ele:
       - gera o include\EngineCsEmbedded.h (Engine.cs dentro do exe),
       - compila os recursos e o Calclight3D.exe (e o Player),
       - abre o editor (Hub de projetos).
  2. Se der erro de compilacao, o run.bat mostra o erro e espera uma tecla.

ESTRUTURA DA PASTA DA ENGINE
  run.bat                      compila e abre
  gerar_engine_embutido.ps1    usado pelo run.bat (embute o Engine.cs no exe)
  Engine.cs                    ponte C# <-> engine (API dos scripts)
  ExemploScript.cs             exemplo Unity-style
  ExemploRede.cs               exemplo de rede
  ControleJogador.cs           WASD + Shift devagar + Ctrl agacha + Espaco pula
  README.txt / ATUALIZACOES.txt
  src\main.cpp                 o editor
  src\main_parts\*.inc          partes do editor (inspector, terreno, gizmos, script, render...),
                               incluidas por main.cpp (mesma compilacao; nao compilar sozinhas)
  src\PlayerMain.cpp           o jogo exportado (Player)
  include\*.h                  a engine (um .h por sistema):
      D3D11Renderer.h  renderizador        RenderCfg.h   configuracoes de render
      scene.h          formato da cena     Model.h       modelos
      Physics.h / PhysScene.h / RigidSim.h / SoftBody.h / Ragdoll.h   fisica
      Water.h / WaterShader.h / Smoke.h / ParticleSystem.h             efeitos
      Smoke.h  = fumaca, esfera CS2, nuvens e clima (3 modos)
      Fluid.h  = sangue / faisca / impacto / chuva (componente Fluid) + manchas no chao
      NavMesh.h = navegacao: bake da malha, A*, agentes, obstaculos, modificadores, links (menu Navigation)
      ModelImport.h    importa .obj / .glb / .gltf / .fbx (6.x-7.x) / .stl / .ply / .dae (usado por Model.h)
      Animation.h / Skin.h / Hierarchy.h   animacao (camada nao-destrutiva), rig, hierarquia
      MapBuilder.h / MapBuilderEditor.h    mapas pequenos editaveis
      Wind.h / Rope.h                      vento, cordas
      Terrain.h        terreno             Light.h       luzes
      AudioEngine.h / AudioMixer.h / AudioWorld.h / AudioFx.h / AudioFile.h
      ScriptEngine.h   carrega a DLL C#    ScriptAPI.h   funcoes exportadas p/ C#
      Net.h            rede                Blueprint.h / BlueprintEditor.h
      EditorGui.h / CodeEditor.h / launcher.h / splash.h   interface
      math.h / undo.h / geometry.h / texture.h / project.h  base


==============================================================================
 3. COMO A ENGINE FUNCIONA POR DENTRO
==============================================================================
EDITOR E JOGO COMPARTILHAM O MESMO CODIGO
  O editor (main.cpp) e o Player (PlayerMain.cpp) usam o mesmo renderizador,
  a mesma fisica, o mesmo ScriptAPI e o mesmo formato de cena. Por isso um
  script funciona igual no Play do editor e no jogo exportado.

LOOP DE UM FRAME (resumo)
  1. Entrada (teclado/mouse) -> ScriptAPI::beginFrame (rede, UI 2D, teclas)
  2. Scripts: eventos de rede, depois Update de cada objeto com script
  3. Fisica (passo fixo) -> contatos (OnCollision / OnTrigger...)
  4. Animacao, agua, fumaca, tecido, ragdoll, veiculos
  5. Hierarquia: recalcula as matrizes dos objetos que mudaram
  6. Render D3D11: sombras -> cena -> pos-processo (AO, GI, reflexos, bloom,
     FXAA) -> apresenta.  O editor desenha a interface por cima (GDI).

OBJETOS E COMPONENTES
  Tudo na cena e um objeto (Obj) com Transform e componentes opcionais:
  malha, material, colisor, corpo rigido, softbody, corda, tecido, ragdoll,
  veiculo, agua, fumaca, emissor de particulas, luz, camera, fonte de audio,
  UI 2D, Blueprint e Script. Cada objeto tem um ID numerico; os scripts
  usam esse ID (self).

SCRIPTS C# (visao geral tecnica)
  - A engine carrega o runtime .NET (hostfxr) dentro do proprio processo.
  - Seu .cs herda de CLScript. A engine gera um pequeno arquivo "shim" que liga
    a sua classe aos eventos (Start, Update, OnCollision, OnNet...).
  - Compilacao: a engine chama o compilador Roslyn (csc.dll do .NET SDK)
    direto, como a Unity faz. Se nao achar, cai no "dotnet build".
  - Os arquivos de build ficam FORA do projeto, em
      %LOCALAPPDATA%\Calclight3D\ScriptCache\<projeto>\
    (a pasta do seu projeto fica limpa: so os seus .cs em Assets).
  - O script chama a engine por funcoes exportadas do proprio .exe
    (Engine_SetPosition, Engine_Raycast... ) -> classe C# Engine.

REDE
  Net.h: sockets TCP, sem threads, processados 1x por frame. Topologia em
  estrela: o host (id 1) recebe tudo e repassa.

CENA
  Salva em .cls (formato versionado; cenas antigas continuam abrindo).
  Guarda objetos, componentes, campos dos scripts, terreno, tags/layers,
  configuracoes de render, clipe de camera e Blueprints.


==============================================================================
 4. PROJETOS, PASTAS E CENAS
==============================================================================
HUB DE PROJETOS
  Ao abrir a engine aparece o Hub: abrir, adicionar ou criar projeto novo.
  (Correcao recente: clicar num projeto da lista agora abre o projeto certo.)

PASTAS DE UM PROJETO
  <Projeto>\Assets\Models      modelos .clg
  <Projeto>\Assets\Materials
  <Projeto>\Assets\Textures    png / jpg
  <Projeto>\Assets\Sounds      wav / mp3 / ogg
  <Projeto>\Assets\Prefabs
  <Projeto>\Assets\Scenes      cenas .cls
  <Projeto>\Assets\Scripts     seus scripts .cs (pode ter subpastas)
  Os arquivos de compilacao NAO ficam aqui (veja secao 3).

CENAS
  File > Save Scene (Ctrl+S): se a cena ainda nao tem arquivo, abre a janela
  "Salvar cena" (pasta e nome; padrao Assets\Scenes). File > Save Scene As...
  sempre abre a janela. Autosave a cada 3 min (File > Autosave), restaura se
  a engine fechar de repente.
  Obs.: ao abrir um projeto o editor cria o caminho da cena mas NAO carrega
  uma cena sozinho; use File > Load Scene.


==============================================================================
 5. O EDITOR
==============================================================================
PAINEIS
  Hierarquia (esquerda): arvore de objetos; busca por nome; duplo clique renomeia;
    Shift+clique = varios; Ctrl+clique = vira filho; botao direito = menu.
  Inspetor (direita): nome, Transform (arraste X/Y/Z ou clique pra digitar) e
    componentes recolhiveis. "Adicionar Componente" tem busca.
    Nada selecionado = configuracoes da cena (ambiente, render, audio...).
  Painel de baixo: aba Projeto (Assets) e aba Console (filtros).
  Centro: abas Scene, Game, Script, Audio, Blueprint.
  Bordas dos paineis arrastaveis; layout salvo em editor_layout.ini.

CAMERA DO EDITOR (aba Scene)
  Segure o BOTAO DIREITO do mouse e use WASD para voar; Shift acelera.
  F = enquadrar o objeto selecionado.

FERRAMENTAS (barra do topo)
  Select(1)  Move(2)  Scale(3)  Rotate(4)   [teclas 1 a 4]

PLAY MODE (F5 ou botao Play)
  - Roda fisica, scripts, Blueprints, audio e animacoes. Ao parar, a cena volta
    exatamente como estava.
  - Ao dar Play abre a aba Game. NA ABA GAME, CLIQUE NA JANELA PARA "PRENDER" O
    MOUSE (o cursor some, como na Unity). ESC solta o mouse. Parar o Play tambem
    solta. Durante o Play o ESC nao fecha mais a engine.
  - Sem objeto Camera na cena, a visao do jogo e a camera livre/jogador.
  - Se um script ligar o modo jogador (Engine.PlayerEnable), a visao passa a ser
    de primeira pessoa (a camera do jogador tem prioridade sobre um objeto
    Camera da cena durante o Play).

CAMERA (componente)
  GameObject > Camera cria uma camera. Ela olha pro -Z do objeto e, se for filha
  de outro objeto, acompanha. API: Engine.CameraSetActive/SetFov/GetFov/Enable.

ATALHOS (EDITOR)
  F5 Play   F3 LOD (desl./normal/agressivo)   F8 relatorio de desempenho (GPU
  por etapa)   F9 limite de FPS   F10 culling por chunk   F11 VSync
  F12 culling por oclusao   Ctrl+S salvar   Ctrl+Z / Ctrl+Y desfazer / refazer
ATALHOS (PLAYER)
  F3 LOD  F4 AO  F6 sombras  F7 antialiasing  F1 FPS/debug no titulo  F9 FPS
  F10 chunks  F11 tela cheia (Alt+Enter)  F2 VSync  F12 oclusao
  O jogo abre em tela cheia sem borda (use -windowed pra abrir em janela). A camera do jogo
  so responde a scripts (sem camera livre/jogador embutido, como Unity/Unreal/Godot).

ABA SCRIPT (editor de C# dentro da engine)
  - Lista os scripts do projeto, editor com cores de sintaxe, Tab, Ctrl+Z/Y,
    Ctrl+C/V/X/A, Ctrl+/ comenta, auto-indentacao.
  - "+ Novo": digite o nome e clique. Cria Assets\Scripts\Nome.cs com um modelo.
  - Salvar (Ctrl+S) salva e compila sozinho ("Compilar ao salvar").
  - "Compilar", "Anexar ao selecionado", e o botao "Copiar log" (copia o log de
    build inteiro pra voce colar num chat/bloco de notas).
  - Erros: aparecem na saida e no Console; clique na linha pra pular pro erro.
  - Botao "IA" (opcional, precisa de internet e sua chave de API).

PAINEL ASSETS
  Arraste arquivos do Explorer pra janela (vao pra Assets). Arraste do painel pro
  viewport: modelo vira objeto; script/textura/som vao no objeto sob o mouse.
  Pastas e arquivos: botao direito > Renomear / Excluir / Mover; arraste um item
  pra outra pasta pra mover. Gizmos de colisor ficam por baixo da interface.
  Cada .cs mostra um selo de estado da compilacao (um ponto vermelho = erro; veja o
  console de build da aba Script para o detalhe).


==============================================================================
 6. COMPONENTES
==============================================================================
FISICA (aba "Fisica" no Inspetor; so roda no Play)
  Colisores: Caixa, Esfera, Capsula, Humano (12 hitboxes estilo CS), Malha
    (Mesh Collider, estatico). "Trigger" = atravessavel, so dispara eventos.
  Corpo rigido: gira, tomba, rola, empilha, dorme. Modos: Gravidade, Balao,
    Bola, Softbody (gelatina/bola de ar: rigidez, amortecimento, pressao).
    "Boia" faz o objeto flutuar sobre Water.
  Corda (Rope), Tecido (Cloth, com pincel de pintura de pontos fixos), Vento
    (Wind, afeta Cloth e Rope), Ragdoll (personagem cai; "Gerar hitboxes do
    modelo 3D" ajusta o Human Collider ao corpo).
  Veiculo (Vehicle): chassi + 4 rodas com suspensao, tracao, freio, drift;
    superficies (asfalto, drift, neve, lama). Por script: SetVehicleInput.

AGUA (GameObject > Water)
  Liquidos: agua, lava, oleo, lama, custom. Ondas, espuma, reflexo planar,
  profundidade. Niveis: Simples, Interacao (objetos geram ondas), Semi-real
  (respingos), Ultra.

FUMACA (aba Efeitos do objeto > "Tipo")  - 3 modos:
  1) FUMACA (puffs): presets (leve, media, densa, pesada), densidade, volume,
     peso (sobe/rasteja), turbulencia, cor. Colide com chao e paredes, sente o
     Vento (Wind). Otimizada: nao simula a mais de 220 m, descarta o que esta
     atras da camera e limita o total de quads por frame (os mais proximos ficam).
  2) ESFERA (estilo CS2): esfera volumetrica opaca (ray-march no shader). Raio,
     tempo pra encher, duracao, tempo de dissipar, densidade, maciez da borda.
     Nao atravessa chao, paredes nem terreno (enche so o espaco livre) e se
     dissipa no fim. Tiros/explosoes "furam" a esfera e ela se enche de novo
     (script: SmokePunch). "Repetir sozinha" serve de preview no editor; desligue
     pra disparar por script.
  3) NUVENS (opcional): camada volumetrica com cobertura, altura da base,
     espessura, tamanho, vento, area e escurecer. CLIMA: Nenhum, Nublado, Chuva,
     Tempestade. O clima escurece ceu/nevoa/luz ambiente, faz chover em volta da
     camera e (na tempestade) da relampagos. So vale perto da area da nuvem.
  A esfera tem Irregularidade (contorno de couve-flor) e Achatamento (monte largo). As nuvens
  tem 3 tipos (Cumulus, Estrato, Cirros), brilho do sol nas bordas, por do sol alaranjado e
  Nevoa/bruma baixa com altura propria.
  QUALIDADE (global, no Inspetor): Baixa/Media renderizam esfera/nuvens/nevoa em MEIA
  resolucao (compostos com upsample por profundidade); Alta = resolucao cheia. Tambem muda os
  passos do ray-march, limite
  de puffs e quantidade de gotas. Se o shader volumetrico falhar ao compilar,
  esfera e nuvem nao aparecem mas a fumaca normal continua funcionando.
  Script: SmokeEnable/Set/Color/Burst, SmokeSetMode, SmokeSphere, SmokeRestart,
  SmokePunch, CloudSet, GetWeather.

PARTICULAS
  Emissor com taxa, cores, rajada (EmitBurst).

TERRENO (GameObject > Terrain)
  Pincel (subir/descer/suavizar/achatar/furar/tampar), expandir, apagar, moldar
  sob ruas e casas, pintura de textura (ate 4 camadas), deformacao dinamica no
  Play (crateras; Engine.TerrainDeform).

AUDIO
  Fonte de audio 3D (queda, Doppler, oclusao, reverb por ambiente), 5
  barramentos (Efeitos, Musica, Voz, Ambiente, Interface), aba Audio com editor
  de onda, efeitos, sintetizador de sons, gravacao de microfone.

LUZES
  Direcional (sol), pontuais (ate 16 por frame; sombra opcional por cubemap).

MATERIAIS
  Cor, textura, normal map, rugosidade, metalico, especular, mapas de
  rugosidade/metalico, AO e emissao, emissao de cor (luz que quica), reflexo.

ANIMACAO
  Clips .cla e esqueletos importados (skinning por CPU, 4 ossos por vertice).
  Script: AnimPlay/Pause/Stop/SetTime/SetSpeed/SetLoop.
  NAO-DESTRUTIVA (como Unity/Unreal): o clipe nao escreve na pose do objeto, e sim
  numa camada por cima. A pose base (a que voce ajustou e a que vai pra cena
  salva) nunca e alterada pela animacao.
   - Linha do tempo: arrastar/tocar so mostra a pose. Fechar a timeline, entrar
     no Play ou parar a animacao (Engine.AnimStop) devolve tudo a pose base.
   - Mexeu num objeto animado? A edicao aparece na hora e so vira dado ao
     "Adicionar chave"; se mover a timeline sem chave, a edicao e descartada.
   - Fim de clipe sem loop segura a ultima pose ate parar.
   - Durante a animacao, quem manda nos objetos animados e o animador (script e
     fisica nao brigam com ele). O Inspetor mostra a pose base.

IMPORTAR MODELOS (.obj, .glb, .gltf, .fbx antigo e novo, .stl, .ply, .dae, alem do .clg)
  Arraste o arquivo pra janela ou pro painel Assets. A engine copia junto o que
  o modelo precisa (.mtl, .bin, texturas). Importa hierarquia de objetos,
  materiais/texturas e rigs (ossos + pesos) de glTF/GLB e FBX (binario e ASCII).
  Se algo do arquivo nao for suportado, a engine avisa no Console.

RAGDOLL
  Ragdoll por ossos (Verlet/PBD): membros com limite de dobra e de esticar,
  colisao com chao, paredes e terreno (com varredura anti-atravessar), massas
  por osso, dorme quando para. Funciona com rigs importados.
  MeshFit: o raio de cada junta e ajustado a malha da pele (percentil dos vertices
  pesados no osso), entao o colisor acompanha o corpo real. "Nao ajustar" desliga.
  Boneco de teste (Inspector > Ragdoll): fica em pe com musculos, reage a empurroes com
  as animacoes de reacao (sem passinhos), tenta se segurar com as maos, tem vida (maxima editavel), perde vida com
  pancadas/quedas/objetos, morre, e levanta depois (tempo editavel). Chao/objetos
  movidos por voce o empurram normalmente.
  Juntas (v47): cada osso tem limite de cone (cartilagem = batente duro) e ligamentos (mola da
  carne antes do batente); o joelho e dobradica (nao hiperestende, nao sai do plano); amortecimento
  interno nas juntas. Ajustes em Inspector > Ragdoll > "Juntas, ligamentos e cartilagem".
  Animacoes de reacao (v47): no componente escolha um .cla para cada situacao - empurrado de frente,
  de costas, atingido por cima, nas pernas, pelo lado esquerdo/direito, membro removido e ficar no chao.
  A pose do clipe guia os musculos (ragdoll ativo): a fisica reage por cima da animacao. Sem clipe no
  slot, o personagem so balanca e cai se perder o equilibrio. Pancada acima de "Pancada que derruba"
  derruba em vez de reagir. Script: Engine.RagdollReact(id, ix,iy,iz) / RagdollReactAt(...): personagem
  com animacao normal vira ragdoll ativo, reage e volta sozinho pra animacao. Exemplo: ExemplosJogador\ReacaoRagdoll.cs.
  Gore (Gore.h): 1 = sangue (jorra nos golpes, pulsa nas feridas, mancha o chao) e ossos
  quebrados (dobram livres); 2 = tambem DESMEMBRA: a malha da pele e cortada, o membro
  vira objeto separado com fisica, toco e membro ganham tampa vermelha e jorram sangue.
  Ao levantar/parar o corpo volta inteiro. O osso do membro arrancado sai da simulacao.

REFLEXO
  O reflexo (qualidade 3..5) e gerado uma vez ao ativar (todas as faces) e so atualiza quando algo perto se move, o sol/ceu muda ou a camera se afasta 15 m. Nao pisca.

CLOTH - CAIXA LIMITE
  Cloth > "Caixa limite": tecido solto no objeto todo, preso numa caixa em volta do modelo
  (folga e forca de retorno editaveis). Tem fisica mas nao sai do lugar.

MAP BUILDER (resumo; detalhes no fim deste arquivo)
  Colisao em malha, iluminacao correta, abre com as faces certas; deformacao por
  script. Mapas pequenos; o Terrain continua sendo pra areas grandes.

UI 2D
  Canvas com resolucao de referencia; botoes e textos controlaveis por script
  (UIFind, UIClicked, UISetText...).

CINEMA
  Menu Video > Painel Cinema: chaves de camera com spline, exportacao de video
  MP4 (H.264) ou PNGs, frame a frame com tempo fixo (nunca trava).

IMPORTANTE (blender)
  Addon claddon.py / clgaddon.py exporta modelos .clg com normais suaves,
  UV e esqueleto.


==============================================================================
 7. GRAFICOS E DESEMPENHO
==============================================================================
MENU RENDER / INSPETOR (nada selecionado)
  Sombras: Desligada, Baixa, Media, Alta, Ultra, Realista.
  Anti-aliasing: Auto, Desligado, FXAA.
  AO (oclusao ambiente): Desligado, Baixo, Medio, Alto.
  GI em tela (SSGI): luz que quica, meia resolucao com filtro. (gi, giInt, giRadius)
  Reflexos em tela (SSR): reflexos dirigidos pelo MATERIAL (campo Reflexo do
    objeto decide o que reflete), com ceu e Fresnel, borrados pela rugosidade.
    Qualidade (Baixa/Media/Alta) = passos do raio. (ssr, ssrInt, ssrRange, ssrQ)
    Funciona em AMD/Intel/NVIDIA (sem raytracing de hardware).
  Bloom, adaptacao da vista (exposicao automatica), nevoa, reflexo do ambiente.
  Tudo salvo na cena e vale no jogo exportado. Opcoes graficas tambem em
  graphics.ini. GPU fraca: a engine desliga/simplifica sozinha o que nao suporta.

O QUE JA OTIMIZA SOZINHO
  Frustum culling, oclusao por query, LOD, instancing, cache de sombras (so
  redesenha se algo mudou), grade espacial so com objetos estaticos, textura
  comprimida (BC1/BC3), UI do editor so repinta quando precisa, fisica com
  broadphase e sleeping, cache de bounds (hash O(1), recalcula se a malha mudar),
  fumaca com cache de colisao e culling por distancia/camera.

DIAGNOSTICO
  F8 escreve no Console um relatorio: FPS, tempos, draw calls, objetos e o
  tempo de GPU POR ETAPA (Sombras, Cena, AO, GI, SSR, Bloom...). A barra de
  status mostra tempos L/D/R/P/W/GPU.

COMO MEDIR UM GARGALO
  1. Aperte F8 no editor parado e depois no Play. 2. Veja qual etapa da GPU
  e maior. 3. Desligue/abaixe so aquela (ex.: AO, SSGI, sombras Ultra).


==============================================================================
 8. SCRIPTS C#  (O JEITO UNITY)
==============================================================================
8.1  O FLUXO (3 passos)
  1) Crie o script: aba Script > "+ Novo" (ou salve um .cs em
     Assets\Scripts\). Um arquivo, uma classe.
  2) A engine compila SOZINHA (o selo de estado no painel Assets muda quando termina). Os
     arquivos de build ficam fora do seu projeto.
  3) Arraste o .cs do painel Assets para o objeto na cena (ou Adicionar
     Componente > Script). Os campos publicos aparecem no Inspetor.
  Aperte Play. Erros e os seus Log("...") aparecem no Console.

8.2  ESTRUTURA DE UM SCRIPT
  public class Girar : CLScript          // (ou : MonoBehaviour, e o mesmo)
  {
      public float velocidade = 90;      // aparece no Inspetor
      public override void Start() { }   // 1x ao dar Play
      public override void Update(float dt)
      {
          Rotation = Rotation + new V3(0, velocidade * dt, 0);
      }
  }
  - Nome da classe = nome do arquivo (recomendado).
  - Use "using System;" se precisar de Math, Random, etc.
  - Um objeto pode ter VARIOS scripts (Adicionar Componente > Script quantas vezes
    quiser); cada um tem seus proprios campos no Inspetor e todos recebem os eventos.
  - Varios scripts no mesmo projeto se enxergam (todos os .cs do projeto
    compilam juntos): um script pode usar classes de outro.
  - Dois scripts NAO podem ter classes com o mesmo nome.

8.3  EVENTOS (sobrescreva so os que usar)
  Awake()                       ao criar a instancia (antes de Start)
  Start()                       comeco do Play
  Update(float dt)              todo frame (dt em segundos)
  OnCollision(int outro)        encostou num colisor solido
  OnTriggerEnter(int outro)     entrou numa area Trigger
  OnTriggerExit(int outro)      saiu da area Trigger
  "outro" = id do outro objeto, ou Engine.PlayerId (-2) se foi o jogador.
  Eventos de rede (secao 11):
  OnNetConnected(int meuId)  OnNetDisconnected()  OnPlayerJoined(int id)
  OnPlayerLeft(int id)  OnNetMessage(int de, int tipo, byte[] dados)
  OnChatMessage(int de, string texto)  OnNetError(string erro)

8.4  MEMBROS PRONTOS DENTRO DO SCRIPT
  self            id do objeto deste script
  name            nome do objeto
  Position / Rotation (graus) / Scale     leitura e escrita
  Log("..") / LogWarning / LogError       escreve no Console
  Destroy()   SetActive(bool)
  Tudo mais esta em Engine.* (secao 9).

8.5  CAMPOS NO INSPETOR
  Tipos aceitos: float, int, bool, string, V3 (x,y,z) e referencias a objetos:
    ObjRef (qualquer), CameraRef, CarRef, LightRef, ModelRef, PlayerRef.
  Referencia: o Inspetor mostra o nome do objeto e botoes  <  >  (percorre os
  objetos do tipo certo),  Selecionado (pega o objeto escolhido na cena) e
  Limpar. Uso no codigo: if (alvo.IsValid) Engine.SetPosition(alvo, ...);
  (ObjRef converte sozinho para int, o id do objeto.)
  Atributos:
    [Range(0, 10)]            slider
    [Header("Titulo")]        titulo acima do campo
    [HideInInspector]         esconde um campo publico
    [SerializeField]          mostra um campo privado
  Os valores sao salvos na cena (por objeto): dois objetos com o mesmo script
  podem ter valores diferentes.
  Para usar "um prefab": deixe um objeto desativado na cena como modelo, ponha
  num campo ObjRef e use Engine.Instantiate(modelo, posicao).

8.6  COMPILACAO
  - Automatica: ao salvar, ao soltar o .cs em Assets, ao dar Play (recompila
    so o que mudou). Um selo no painel Assets mostra o estado (vermelho = erro).
  - Compila usando o Roslyn do .NET SDK (rapido). Precisa do SDK instalado.
  - Mudou o Engine.cs/engine? Os scripts recompilam sozinhos quando o
    Calclight3D.exe e mais novo que a DLL do script.
  - Botao "Copiar log" na aba Script copia todo o log de build.

8.7  ESCREVER SCRIPTS "ANTIGOS" (compatibilidade)
  Um .cs com "public static class ScriptEntry" e metodos
  [UnmanagedCallersOnly] OnStart(int self) / OnUpdate(int self, float dt) /...
  ainda funciona (compila sozinho). Prefira o jeito CLScript.

8.8  DICAS
  - Nao faca trabalho pesado em Update (ache objetos no Start e guarde o id).
  - Engine.Find("Nome") busca por nome (-1 se nao existir).
  - Erros dentro do seu script nao travam a engine: aparecem uma vez no Console.
  - Durante o Play, mexer no Inspetor so vale pro objeto vivo; ao parar, volta.


==============================================================================
 9. REFERENCIA DA API  (classe estatica Engine, e o tipo V3)
==============================================================================
V3  (x, y, z)  : new V3(1,2,3), + - * float, .Length. Campos X, Y, Z.

OBJETOS
  int Find(string nome)                 -1 se nao achar
  string GetName(int id)   bool Exists(int id)
  int ObjectCount, int ObjectIdAt(i)    percorrer todos os objetos
  int FindChild(int paiId, string nome) procura filho (ex.: osso)
  void SetActive(int id, bool)   bool IsActive(int id)
  void SetColor(int id, r, g, b)
  int Instantiate(int idModelo, V3 pos)       clona (collider, fisica, script...)
  int CreatePrimitive("cube"|"sphere"|"cylinder"|"cone"|"plane", V3 pos)
  void Destroy(int id)                        no fim do frame; filhos vao junto

TRANSFORM
  GetPosition/SetPosition(id, V3)    GetWorldPosition(id)     (local / mundo)
  SetWorldPosition(id, V3)           posicao no MUNDO (considera o pai)
  GetRotation/SetRotation(id, V3)    graus
  GetScale/SetScale(id, V3)
  Forward(id) / Right(id) / Up(id)   eixos do objeto no mundo (frente = +Z)
  LookAt(id, V3 alvo)                vira o objeto pra olhar um ponto
  SetParent(id, paiId, keepWorld)    troca o pai (-1 solta); recusa ciclos
  GetParent(id)  GetLayer/SetLayer(id)  SetName(id, nome)
  SetMaterial(id, reflect, emit, rough, metal, opacity)   -1 = nao mexe

BUSCA E TELA
  OverlapSphere(centro, raio, layerMask) -> lista de ids
  FindWithTag / FindAllWithTag(tag)
  WorldToScreen(V3, out sx, out sy)  -> bool   (HUD, nome sobre a cabeca)
  ScreenToRay(px, py) -> V3 direcao   (use com Raycast pra clicar em objetos)

FISICA
  SetCollider(id, tipo, trigger)  tipo: 0 remove, 1 caixa, 2 esfera, 3 capsula, 4 humano
  SetRigidbody(id, ligado, massa, gravidade)
  SetPhysicsKind(id, 0 gravidade|1 balao|2 bola|3 softbody)
  GetVelocity/SetVelocity   AddImpulse(id, V3)   AddForce(id, V3, dt)
  AddTorque   GetAngularVelocity/SetAngularVelocity
  SetGravity(float g)            padrao -9.81
  Raycast(origem, dir, dist, out id, out distHit, ignoreId)
  RaycastNormal(... out V3 normal)      RaycastPart(... out parte) (hitbox)
  Ricochet(origem, dir, alcance, maxQuiques, out ultimoId, ...)  -> lista de pontos
  Ragdoll(id, ix,iy,iz, atraso)  RagdollHit(...)  RagdollStop(id)  RagdollState(id)
  RagdollDamage(id, dano)  RagdollPush(id, ix,iy,iz)  RagdollPushAt(...)  RagdollHealth(id)  RagdollStanding(id)
  Dismember(idRagdoll, idDoOsso)  Blood(x,y,z, dx,dy,dz, forca, qtd)  BloodAmount(0..2)
  SetVehicleInput(id, acelerador, volante, freio, freioDeMao)   VehicleSpeed(id)

JOGADOR E CAMERA
  PlayerEnable(bool)             liga o jogador 1a pessoa (WASD/Espaco/mouse)
  PlayerBind(id, camId, olhos)   o OBJETO id vira o jogador (nasce onde esta, anda/gira junto; camId = objeto Camera que segue os olhos). Veja ControleJogadorFPS.cs
  PlayerUnbind()                 desfaz o vinculo
  PlayerPosition (get/set)       posicao dos pes   PlayerOnGround
  PlayerSetMoveScale(0..4)       multiplicador de velocidade (1 normal)
  PlayerSetCrouch(bool)          agacha/levanta
  CameraPosition (get/set)  CameraForward
  CameraEnable/SetActive/SetFov/GetFov(id ...)   (objeto Camera)

ENTRADA
  GetKey(vk)  GetKeyDown(vk)  GetKeyUp(vk)   vk: 'A'..'Z', '0'..'9', Engine.KeySpace,
     KeyShift, KeyCtrl, KeyEnter, KeyEsc, KeyTab, KeyLeft/Up/Right/Down
  GetMouse(b) GetMouseDown(b) GetMouseUp(b)  b: 0 esquerdo, 1 direito, 2 meio
  MouseDelta (dx, dy)            so com o mouse preso (clique na aba Game)

TEMPO
  Time (s desde o Play)   DeltaTime   Quit()  (para o Play / fecha o jogo)
  LoadScene("Nome" | indice)  SceneCount  CurrentScene   (troca de cena: so no jogo buildado, veja File > Build)
  TimeScale (get/set)  0 = pausa, 0.3 = camera lenta, 2 = acelera; escala fisica,
     animacao e scripts.   FPS  (suavizado)
  SetCursorLocked(bool)  trava/esconde o cursor (so no jogo exportado; no Play do
     editor o mouse continua preso pelo clique na aba Game)

AUDIO
  PlaySound(id, loop)  StopSound  SetSoundVolume(id, 0..1)  IsSoundPlaying
  SetSoundPitch  SetSoundRange(id, min, max)  SetSoundBus(id, bus)  SetSoundPan
  GetSoundTime / SeekSound   SetMasterVolume / SetBusVolume(bus, v)
  PlaySoundFile(caminho, pos, volume, 3D)  PlaySoundFileEx(...)  (som solto)
  Barramentos: BusSfx 0, BusMusic 1, BusVoice 2, BusAmbient 3, BusUI 4

EFEITOS
  SmokeEnable(id, bool)  SmokeSet(id, densidade, peso, volume, turbulencia, taxa)
  SmokeColor(id, r,g,b)  SmokeBurst(id, quantidade)
  SmokeSetMode(id, 0 puffs|1 esfera|2 nuvens)
  SmokeSphere(id, raio, duracao, tempoPraEncher, loop)   esfera estilo CS2
  SmokeRestart(id)   SmokePunch(V3 pos, raio)  -> quantas esferas furou
  Fluido (Add Component > Efeitos > Fluid): tipos 0 sangue | 1 faisca | 2 impacto | 3 chuva ; modos 0 continuo | 1 pulso | 2 so script
  FluidEnable(id, bool)   FluidSet(id, tipo, modo, taxa, velocidade, tamanhoGota)   FluidColor(id, r,g,b)
  FluidDry(id, segundosPraSecar, tamanhoMancha, ficaEmCopo)   FluidBurst(id, qtd)   FluidBurstAt(tipo, V3 pos, V3 dir, qtd)
  BloodHit(V3 pos, V3 dirDoTiro, qtd)   FluidWorldSet(tipo, r,g,b, tamanho, vel, secar)   FluidClearStains()   FluidStainCount()
  Cameras: CameraPosition / CameraForward / GameCameraPosition (camera do JOGO: objeto Camera ou 1a pessoa; set move o objeto Camera)
           SceneCameraPosition / SceneCameraForward / SceneCameraSetAngles(yaw,pitch) / HasSceneCamera (camera livre da aba Scene; so no editor)
  NavMesh (Add Component > Navegacao; menu Navigation > Bake NavMesh):
  NavAddAgent(id, vel, raio, altura)   NavMoveTo(id, x,y,z)   NavStop(id)   NavResume(id)   NavStatus(id) 0 parado|1 andando|2 chegou|3 sem caminho|4 parcial
  NavArrived(id)   NavRemaining(id)   NavVelocity(id, out x,y,z)   NavSetSpeed(id, vel, acel, giro, parada)   NavSetAreaMask(id, mascara)   NavSetAreaCost(area, custo)
  NavWarp(id, x,y,z)   NavSample(x,y,z, dist, out ox,oy,oz)   NavRandomPoint(cx,cy,cz, raio, out ox,oy,oz)   NavRaycast(A, B, out hit)   NavPathLength(A, B)   NavIsReady()   NavBake()
  CloudSet(id, cobertura, altura, espessura, vento, clima 0-3, chuva)
  GetWeather(out nublado, out chuva, out tempestade)
  EmitterEnable / EmitterRate / EmitterColors / EmitBurst(id, quantidade)
  TerrainDeform(x, z, raio, profundidade)  (>0 cava, <0 levanta)  TerrainHeight(x, z)
     TerrainSetDeform(bool)

ANIMACAO
  AnimPlay/AnimPause/AnimStop(id)  AnimIsPlaying  AnimTime  AnimDuration
  AnimSetTime  AnimSetSpeed  AnimSetLoop
  (AnimStop devolve os objetos animados a pose base)

UI 2D
  UIFind(nome) -> id     UIClicked/UIHovered/UIDown(id)
  UISetText  UISetVisible  UIIsVisible  UISetColor  UISetTextColor
  UISetAlpha  UISetPosition  UISetSize

LOG
  Engine.Log / LogWarning / LogError   (ou Log(...) dentro do CLScript)


RECURSOS EXTRAS DE SCRIPT (novos)
  V3: Dot, Cross, Normalized, Length, Distance, Lerp, MoveTowards, Reflect, ClampLength, Flat,
      V3.Zero / One / Up / Down / Forward / Back / Right / Left, operadores + - * / e unario.
  Mathf: Clamp, Clamp01, Lerp, InverseLerp, MoveTowards, SmoothStep, Repeat, PingPong, DeltaAngle,
      LerpAngle, Abs, Min, Max, Sign, Sqrt, Pow, Sin, Cos, Atan2, Floor/Ceil/Round, PI, Deg2Rad, Rad2Deg.
  Rand: Range(min,max) (int e float), Value, Chance(p), InUnitSphere, OnUnitSphere, InCircleXZ, Seed(n).
  PlayerPrefs: SetInt/GetInt, SetFloat/GetFloat, SetString/GetString, HasKey, DeleteKey, DeleteAll, Save.
      (grava em %LOCALAPPDATA%\Calclight3D\PlayerPrefs.ini; use prefixo "meujogo." nas chaves)
  Coroutines (dentro de CLScript):
      IEnumerator Rotina() { yield return new WaitForSeconds(2f); ...; yield return null; /* proximo frame */
                             yield return new WaitUntil(() => condicao); }
      StartCoroutine(Rotina());  StopCoroutine(h);  StopAllCoroutines();
  Invoke("Metodo", 2f);  InvokeRepeating("Metodo", 1f, 0.5f);  CancelInvoke("Metodo");  IsInvoking("Metodo")
  Tags:  Engine.SetTag(id, "Inimigo"); Engine.GetTag(id); Engine.CompareTag(id, "Player");
         Engine.FindWithTag("Player"); Engine.FindAllWithTag("Inimigo")
  Hierarquia: Engine.GetParent(id); Engine.GetChildren(id); Engine.Distance(idA, idB)
  Luz:   Engine.LightSet(id, intensidade, alcance, r,g,b); Engine.LightIntensity(id, x); Engine.LightColor(id, r,g,b)
  Tela e camera: Engine.ScreenSize; Engine.ScreenPointToRay(x, y, out origem, out dir);
         Engine.WorldToScreen(posicao, out x, out y); Engine.CameraRight; Engine.CameraUp
  Falar com outro script (SendMessage, como a Unity):
         Engine.SendMessage(idDoOutro, "LevarDano", "25");     // no outro script:  void LevarDano(float dano) { ... }
         Engine.BroadcastMessage("Reiniciar");                  // todos os scripts que tiverem o metodo
      O metodo pode ser publico ou privado, com 0 ou 1 parametro (string, int, float ou bool).
  Exemplo completo: ExemploRecursos.cs

==============================================================================
 10. EXEMPLOS DE SCRIPTS
==============================================================================
10.1  Girar um objeto
  public class Girar : CLScript
  {
      public float velocidade = 90;
      public override void Update(float dt)
      { Rotation = Rotation + new V3(0, velocidade * dt, 0); }
  }

10.2  Porta que abre quando o jogador entra no trigger
  public class Porta : CLScript
  {
      public float altura = 3;
      V3 _inicio; bool _aberta;
      public override void Start() { _inicio = Position; }
      public override void OnTriggerEnter(int outro)
      { if (outro == Engine.PlayerId) _aberta = true; }
      public override void OnTriggerExit(int outro)
      { if (outro == Engine.PlayerId) _aberta = false; }
      public override void Update(float dt)
      {
          V3 alvo = _aberta ? _inicio + new V3(0, altura, 0) : _inicio;
          Position = Position + (alvo - Position) * System.Math.Min(1f, 5f * dt);
      }
  }

10.3  Atirar com o mouse (raycast e rajada de fumaca)
  public class Arma : CLScript
  {
      public float alcance = 100;
      public override void Update(float dt)
      {
          if (!Engine.GetMouseDown(0)) return;
          if (Engine.Raycast(Engine.CameraPosition, Engine.CameraForward, alcance,
                             out int alvo, out float dist))
          {
              Log("acertou " + Engine.GetName(alvo) + " a " + dist + " m");
              Engine.AddImpulse(alvo, Engine.CameraForward * 5f);
          }
      }
  }

10.4  Spawn de um "prefab" com campo de objeto
  public class Spawner : CLScript
  {
      public ObjRef modelo;            // objeto desativado na cena
      public float intervalo = 2;
      float _t;
      public override void Update(float dt)
      {
          _t += dt;
          if (_t >= intervalo && modelo.IsValid)
          { _t = 0; Engine.Instantiate(modelo, Position); }
      }
  }

10.5  Jogador 1a pessoa (ControleJogador.cs, ja incluso)
  WASD anda, SHIFT anda DEVAGAR (nao corre), CTRL agacha, ESPACO pula, mouse
  olha (clique na aba Game para prender o mouse; ESC solta). O jogador nasce
  na posicao do objeto onde o script esta e o objeto acompanha o jogador.
  Campos: velocidadeDevagar (0.4) e velocidadeAgachado (0.5).

10.6  UI: botao que muda um texto
  public class Menu : CLScript
  {
      int _btn, _txt; int _cliques;
      public override void Start() { _btn = Engine.UIFind("BotaoJogar"); _txt = Engine.UIFind("Texto"); }
      public override void Update(float dt)
      { if (Engine.UIClicked(_btn)) { _cliques++; Engine.UISetText(_txt, "Cliques: " + _cliques); } }
  }


==============================================================================
 11. ONLINE / MULTIPLAYER  (Net, Chat)
==============================================================================
MODELO
  Um jogador e o HOST (id 1): abre a sala neste PC e tambem joga. Os outros
  entram por IP. Todas as mensagens passam pelo host, que repassa.
  Transporte TCP (confiavel, em ordem). Serve para chat, salas, eventos, tiros
  e posicao em jogo de ritmo moderado. (Fase futura: UDP para posicao de FPS
  em alta taxa e servidor dedicado sem janela.)

USAR
  Net.Host(7777);                 // abre a sala (retorna false se a porta falhou)
  Net.Connect("192.168.0.10", 7777);  // entra numa sala (resultado em OnNetConnected)
  Net.Disconnect();   Net.Kick(id) (so o host)
  Net.IsHost  Net.IsConnected  Net.MyId  Net.Players (ids dos outros)

  Enviar:
    Net.ToAll(tipo, bytes);  Net.ToHost(tipo, bytes);  Net.To(id, tipo, bytes);
    "tipo" e um numero SEU (>= 0) para saber que mensagem e.
  Montar/ler bytes:
    new NetWriter().Int(5).Float(1.5f).V3(pos).Text("oi").ToBytes()
    var r = new NetReader(dados); int a = r.Int(); float f = r.Float(); V3 p = r.V3();
  Chat:  Chat.Send("texto")  (chega em OnChatMessage nos outros; nao volta pra voce)

  Eventos (em qualquer CLScript): OnNetConnected, OnNetDisconnected,
  OnPlayerJoined, OnPlayerLeft, OnNetMessage, OnChatMessage, OnNetError.

EXEMPLO
  ExemploRede.cs: H = host, J = entrar (campo ip), T = chat. Cada um envia a
  propria posicao 20x por segundo e o outro ve o objeto "avatarRemoto" mexer.
  Teste local: abra a engine 2 vezes, uma com H e outra com J (ip 127.0.0.1).

REDE ENTRE PCs
  - Mesma rede (LAN): use o IP local do host (ipconfig).
  - Internet: abra a porta (ex.: 7777 TCP) no roteador e no firewall do Windows
    do host, ou use uma VPN (Radmin, Tailscale, ZeroTier).
  - Mensagens de ate 8 MB. A rede para ao parar o Play.

AINDA NAO EXISTE (planejado)
  Servidor dedicado sem janela, lista de salas, UDP para posicao, chat de voz,
  sincronizacao automatica de campos, servidor autoritativo com predicao.


==============================================================================
 12. BLUEPRINTS (SCRIPTS VISUAIS)
==============================================================================
  Adicionar Componente > Blueprint, ou aba Blueprint > Criar Blueprint.
  Clique direito no fundo = lista de nos; arraste de pino a pino = ligar;
  fio BRANCO = ordem de execucao, fio LARANJA = dados. Delete apaga o no.
  Nos: Eventos (Ao Iniciar, A Cada Frame, Ao Apertar Tecla, Ao Colidir, Trigger,
  Ao Clicar na UI), Fluxo (Se, Sequencia, Esperar, Repetir), Variaveis, Matematica,
  Logica, Entrada, Objeto (posicao, rotacao, criar, destruir, achar), Som, UI,
  Tags, Funcoes (definir/chamar/retornar). Variaveis exportadas aparecem no
  Inspetor. Ctrl+Z/Y funcionam na aba. Roda no Play e no jogo exportado.


==============================================================================
 13. EXPORTAR O JOGO
==============================================================================
  File > Build Game gera o jogo (Player) sem o editor: copia a cena, os assets,
  as DLLs dos scripts e o necessario. O Player e rodado em outra pasta e carrega
  os scripts pelo caminho copiado.
  O PC do jogador precisa de Windows com Direct3D 11 e do .NET Runtime 8+
  (para jogos com scripts C#).
  Sem scripts C#, o jogo nao precisa de .NET.
  Instalador: Calclight3D_Setup.iss / build_instalador.bat (Inno Setup).

  BUILD SETTINGS (abre ao clicar em File > Build Game):
  - Lista as cenas (.cls) do projeto. Marque as que entram no jogo; a PRIMEIRA marcada e a cena inicial.
    Use Move up / Move down para a ordem. A escolha fica salva em <projeto>\Editor\build_settings.txt.
  - Dependencias: se um script chama Engine.LoadScene("Menu"), a cena "Menu" aparece como "needed by a script"
    e ja vem marcada. Se voce desmarcar, a engine pergunta se quer adicionar antes de buildar. Se nao existir
    nenhuma cena com esse nome, a janela mostra um aviso.
  - "Convert every 3D model to .clg": todo .obj/.glb/.gltf/.fbx usado vira .clg no build (carrega mais rapido,
    sem parser, e o jogo nao leva o arquivo original). Esqueleto/pesos (rig) vao junto. Se uma conversao falhar,
    o original e copiado e o console avisa.
  - O build grava game.cls (inicial), Scenes\*.cls (as outras) e game.scenes (lista). Sua cena aberta nao e perdida
    (as edicoes nao salvas continuam no editor depois do build).
  - Nos scripts: Engine.LoadScene("Nome") ou Engine.LoadScene(indice); Engine.SceneCount; Engine.CurrentScene.
    A troca acontece no fim do frame. No editor (Play) so avisa no console; funciona no jogo buildado.


==============================================================================
 14. PROBLEMAS COMUNS
==============================================================================
SCRIPT NAO COMPILA
  1. Abra a aba Script e clique "Copiar log"; cole num bloco de notas.
  2. "O tipo IObjRef/CameraRef/... nao foi encontrado": o Engine.cs que a
     engine usou e velho. Troque o Engine.cs da raiz pelo novo e rode o run.bat
     de novo (o Engine.cs fica dentro do exe).
  3. "MSB3021 nao e possivel copiar o arquivo": pasta travada (OneDrive/antivirus).
     A engine guarda o build fora do projeto (%LOCALAPPDATA%); se ainda ocorrer,
     feche o Explorer/antivirus daquela pasta.
  4. "csc.dll nao encontrado" / dotnet nao encontrado: instale o .NET SDK 8 ou
     mais novo (SDK, nao Runtime). Confira com  dotnet --list-sdks
  5. Erro de seu codigo (CS....): corrija e salve; clique na linha pra pular.
  6. "Classe duplicada": dois scripts com o mesmo nome de classe.

PLAY NAO FAZ NADA / SCRIPT NAO RODA
  - O script precisa estar anexado a um objeto da cena (arrastar do Assets).
  - O selo do script no painel Assets nao pode estar vermelho (erro de compilacao).
  - Veja o Console: o script deve escrever o que fizer com Log(...).
  - Colisao/trigger exigem Collider no objeto (e um dos lados com Rigidbody ou
    Trigger).

MOUSE NAO MOVE A CAMERA NO PLAY
  Clique na aba Game para prender o mouse; ESC solta. Se tiver um objeto Camera
  na cena e nenhum script de jogador, quem gira a camera e o seu script.

CENA NAO SALVA / NAO SEI ONDE
  Use File > Save Scene As... (abre a janela de pasta e nome). O log escreve
  "Cena salva: <caminho>".

PROJETO ERRADO AO ABRIR (Hub)
  Corrigido no launcher.h (referencia pendurada na lista de projetos).

FPS BAIXO
  Aperte F8 e veja qual etapa da GPU pesa; abaixe sombras/AO/GI/SSR; use F3
  (LOD) e F9 (limite de FPS); aumente o corte de objetos pequenos.


==============================================================================
 15. LIMITES CONHECIDOS E O QUE VEM DEPOIS
==============================================================================
  - Campos de script: nao ha campo "arquivo de prefab/modelo" ainda (so objetos
    da cena); nao ha List/arrays no Inspetor.
  - Sem edicao de campos do Inspetor com efeito persistente durante o Play.
  - Rede: TCP, sem servidor dedicado, sem voz ainda (ver secao 11).
  - Sem raytracing de hardware (decisao de projeto): os reflexos sao em tela (SSR)
    por material + ambiente; nuvens e esfera de fumaca sao ray-march no shader.
  - Esfera de fumaca: o limite com paredes e por eixo (6 direcoes), nao um
    preenchimento voxel real; chuva nao some sob telhado (so some atras de geometria).
  - Nuvens/clima: ate 2 camadas por cena e 10 volumes de fumaca por frame.
  - Importadores: sem animacoes embutidas de glTF/FBX (use clipes .cla), sem
    blend shapes.
  - Sem imposters/billboards, sem streaming de textura, sem render multithread.
  - O modo jogador (Engine.PlayerEnable) e uma capsula simples; o agachar nao
    checa teto ao levantar.
  Proximas ideias: servidor dedicado + salas, UDP, voz, sincronizacao de campos,
  tonemapping/vignette/HDR bloom, jogo de exemplo estilo CS.


==============================================================================
 16. HISTORICO DETALHADO (formatos de cena e recursos)
==============================================================================
(Resumo; detalhes completos de cada recurso estao no ATUALIZACOES.txt)
  v23 otimizacao na cena   v24 iluminacao/reflexo   v25 audio novo
  v26 agua   v27 cinema   v28 Blueprint   v29 normal map/PBR   v30 luzes pontuais
  e mapas   v31 mapa de AO/emissao   v32 bloom   v33 mesh collider, corda, boia
  v34 veiculos   v35 tecido e vento   v36 ragdoll e hitboxes do modelo
  v37 campos de scripts (Inspetor)   v38 Map Builder   v39/v40 melhorias de cena
  v41 fumaca em 3 modos (esfera CS2, nuvens/clima)   v42 tipos de nuvem, nevoa, esfera irregular   alem de: SSGI, SSR, profiler de GPU por
  etapa, scripts Unity-style com compilacao direta, rede Net/Chat.
  Cenas antigas continuam abrindo.

==============================================================================
 MAP BUILDER (montar mapas pequenos, estilo CS)
==============================================================================
Menu GameObject > Map Builder > Box / Plane / Cylinder / Ramp / Stairs / Room. Cria um objeto com malha editavel.
Selecione e aperte Tab (ou "Modelar" no Inspetor) pra editar. O Terrain continua sendo pra areas grandes; o Map Builder e pra mapas pequenos.

Modelar:  1/2/3 vertice, aresta, face | clique, Shift soma, arraste = caixa | A, Alt+A, Ctrl+I, L
          G mover, R girar, S escalar (X/Y/Z, Shift+eixo, numero, Ctrl snap; clique confirma, Esc/botao direito cancela)
          E extrude, I inset, Ctrl+R loop cut, X apaga, M junta, F cria face, N inverte normais, Shift+D duplica, Ctrl+X dissolve, Ctrl+T triangula
Textura:  clique uma face; no Inspetor escolha o material (textura, normal map, cor...) e ajuste tamanho/deslocamento/rotacao DAQUELA face.
Pintar:   arraste no viewport; troca material ou cor das faces sob o pincel (Shift apaga).
Deformacao (scripts): marque "Deformavel". Engine.MapDeform / MapCarve / MapReset / MapPaintSphere / MapFaceCount / MapSetDeformable.
  Exemplo completo: ExemploMapa.cs.  Ao parar o Play, o mapa volta ao estado original.
Limites atuais: pintura troca material/cor por FACE (sem mistura suave entre texturas); sem bevel; origem do objeto nao recentraliza.


=====================================================================
 COMPANY MODE (projeto em equipe)  -  novo
=====================================================================
Varias pessoas trabalham no MESMO projeto, em PCs diferentes, quase em tempo real (sincronizacao por arquivo da pasta Assets).
Precisa de VPN para ficarem na mesma rede (Radmin VPN, Hamachi, ZeroTier...). Nao usa internet publica, nao tem criptografia propria (a VPN ja criptografa).

LIDER (quem cria):
  - Ao criar o projeto: ligue "Company Mode" e digite seu e-mail. OU no editor: menu Team > Company Mode... > Enable Company Mode.
  - Team > Company Mode... : digite os e-mails (separados por virgula) e clique "Send invite". Seu programa de e-mail abre com a mensagem pronta
    (o codigo CL3D1-... vai dentro dela; tambem e copiado e salvo em <projeto>\Editor\Invites).
  - Enquanto o projeto do lider estiver ABERTO, o editor dele e o servidor (porta 47800). Fechou o projeto = servidor desliga.
  - Lista de pessoas (online/offline, qual cena cada um edita), "Kick" (expulsa e revoga o acesso) e "Remove from list".
  - Endereco para conectar: mostrado no painel (o da VPN vem primeiro). Se usar outra rede, preencha "Address override".

CONVIDADO:
  - Conecte na mesma VPN. Abra a Calclight3D > "Join team project" (aba Projects).
  - Digite o e-mail que recebeu o convite + cole o codigo + escolha a pasta. A tela "Joining team project" baixa o projeto e abre o editor.
  - Das proximas vezes: abra o projeto normalmente na lista (selo TEAM MEMBER); ele conecta sozinho ("Connecting to team server...").
  - Se o servidor do lider estiver fora do ar, aparece "Work offline": voce edita local e sincroniza quando ele voltar (o arquivo mais novo vence).

Como sincroniza: Assets/** (e ProjectSettings/**). Quem salva um arquivo, os outros recebem em ~2-3 s. Cena aberta alterada por outra pessoa:
  recarrega sozinha se voce nao tem alteracoes nao salvas; se tiver, avisa (Team > Reload Current Scene pega a versao deles).
  DICA: duas pessoas na MESMA cena = a ultima a salvar vence. Dividam por cenas/prefabs (o painel mostra quem esta em qual cena).
Arquivos de configuracao do modo (nao sincronizam): Editor\collab_server.cfg (lider) e Editor\collab_client.cfg (convidado) - nao compartilhe, tem tokens.

HIERARQUIA: arraste um objeto sobre outro para virar filho; solte no espaco vazio para tirar do pai; Alt+clique na setinha recolhe/expande tudo dentro.
IMPORTAR MODELO: arquivos com varios objetos soltos entram dentro de um objeto-raiz com o nome do modelo (como na Unity).

==============================================================================
 UI 2D (Canvas) — paineis, texto com fontes, imagens, videos e widgets
==============================================================================
  Menu UI > Add ...  (ou clique no Canvas da Hierarquia). Os elementos aparecem na Hierarquia, na secao "Canvas (UI)":
    - olho = ativar/desativar (desligar um painel esconde tambem os filhos; o olho do "Canvas" liga/desliga toda a UI)
    - arraste um elemento em cima de outro = vira filho (soltar em "Canvas" = sem pai); duplo clique = renomear; Delete = apagar
    - novo elemento entra automaticamente dentro do Painel/Scroll selecionado
  TIPOS: Painel, Texto, Botao, Imagem, Slider, Toggle (caixa ou interruptor, com grupo radio), Dropdown, Input (texto/numero/senha),
         Barra de progresso, Video (.mp4/.wmv/.avi/.mov, sem som), Stepper (< opcao >), Anel/Cooldown, Barra de vida (com rastro de
         dano e segmentos), Keybind (jogador remapeia tecla), Scroll View (roda do mouse, corta filhos).
  FONTES: Inspetor do texto > "Arquivo .ttf/.otf..." (baixe em fonts.google.com, dafont.com etc.). A engine copia o arquivo pra
         Assets\Fonts e o Build leva junto. Tambem da pra digitar o nome de uma fonte instalada (ex.: Impact). Estilos: negrito,
         italico, sublinhado, MAIUSCULAS, quebrar linha, ajustar ao quadro, sombra, contorno, espaco entre letras, maquina de escrever.
  FORMA: cantos arredondados, borda, gradiente (vertical/horizontal/diagonal), sombra projetada, opacidade de grupo (como CanvasGroup),
         imagem como fundo (esticar/caber/preencher/9-slice) e botao com sprites de hover/apertado/desativado.
  INTERACAO: Interagivel on/off, cor de hover/apertado, zoom no hover, animacao ao aparecer (fade, desliza, zoom), dica (tooltip).
  SCRIPTS (C#): Engine.UIFind("Nome") e depois UIGetValue/UISetValue/UISetRange, UIGetChecked/UISetChecked, UIGetSelected/UISetSelected/
         UISetOptions, UIGetText, UIChanged(id) / UISubmitted(id) / UIClicked(id), UISetInteractable, UISetOpacity, UISetFont, UISetImage,
         UISetVideo/UIVideoPlay/UIVideoRestart, UISetScroll, UIPlayIn, UISetTooltip, UISetCanvasVisible, UIWantsKeyboard (true = campo de
         texto ativo: ignore WASD).

--- Scripts: ciclo de vida e ferramentas ---
Awake/OnEnable/Start, Update, FixedUpdate, LateUpdate, OnDisable, OnDestroy.
GetComponent<T>(), GetScript("Classe"), Debug.DrawLine/DrawRay.
Atributos do Inspector: [Tooltip] [Space] [Header] [Min] [ColorField] [ReadOnly] [RequireComponent] e enums como dropdown.

--- Scripts: Input, Physics, Pool, Data, Profiler ---
Input.GetAxis("Horizontal"/"Vertical"), Input.GetButtonDown("Jump"), gamepad XInput (Input.Rumble, LeftStick...).
Physics.Raycast/SphereCast com LayerMask.Of(...). new Pool(prefab).Get(pos)/Release(id). Data.Save/Load (JSON).
Profiler.Begin/End + F8 mostram o custo dos scripts. Debug.Break() pausa (F6 continua), Debug.Watch mostra valores.
Veja ExemploInputFisica.cs.

--- Ragdoll por tipo de osso ---
Adicionar Componente > Ragdoll detecta os rigs sozinho. No Inspector, abra "Rigs / ossos encontrados" e ajuste o tipo de cada osso no dropdown (Cabeca, Mao, Dedo, Canela, Pe...). Auto = pelo nome.

--- Verificar compilacao ---
Rode verificar.bat: checa editor, Player e scripts C# sem abrir a engine. Se falhar, mande verificar_log.txt.

DOCKING DE PAINEIS (v47)
  Hierarquia, Inspetor, Projeto e Console sao ABAS que moram em 3 zonas: esquerda, direita e embaixo.
  Arraste uma aba (clique e puxe) para outra zona: a zona de destino acende; solte e ela vira aba la
  (solte na barra de abas pra escolher a posicao). Zona recolhida mostra uma faixa na borda da janela
  enquanto voce arrasta: solte nela pra reabrir. Zona sem abas recolhe sozinha.
  As divisorias arrastam de novo (o ID mudava a cada quadro e soltava). Duplo clique recolhe/restaura.
  Menu Layout > "Trocar lados (Hierarquia <-> Inspetor)" e "Resetar layout" (volta o docking padrao).
  O arranjo das abas fica salvo em editor_layout.ini ([Dock]).

Ragdoll por script: eventos OnRagdollHit/Death/BoneBroken/Dismember/Revive/Start + Engine.RagdollSetParam/GetParam/SetLimp/BoneCount/Bone (ver ExemplosJogador\RagdollScript.cs).
Look/CS2 + resolucao dinamica: Inspector (nada selecionado) > Renderizacao e Otimizacao.
Cabelo/Pelo: Add Component > Efeitos > Cabelo / Pelo (Hair). Modo cabelo no Inspector: escolher faces, pentear, cor e quantidade.
