# Maze Runner 3D — Pac-Man em primeira pessoa feito na Unity

> Um jogo 3D inspirado no Pac-Man: você anda pelo labirinto em primeira pessoa, coleta os pontos espalhados pelos corredores e foge de quatro fantasmas que patrulham o mapa. Feito na **Unity 2019.2** com scripts em **C#**.

![Labirinto visto de cima no editor da Unity](Assets/Image/labirinto.png)

---

## Sobre o projeto

O labirinto do jogo reproduz o layout clássico do Pac-Man (a referência usada está em [`Assets/Image/unity_pacman.png`](Assets/Image/unity_pacman.png)), mas em 3D e com a câmera nos olhos do jogador. No jogo, o título aparece como **PACMAN 3D**. O repositório traz o projeto Unity completo e também uma build pronta para Windows (`GAME#02.exe`).

### 🧭 Menus e fluxo de cenas
O jogo tem seis cenas, nesta ordem de build:

| Cena | O que faz |
| --- | --- |
| `Menu` | Tela inicial com **New Game**, **Options** e **Exit** |
| `Options` | Configurações de resolução, qualidade, volume e tela cheia |
| `MenuDifficulty` | Escolha da dificuldade: **Normal** ou **Difícil** |
| `isGame#1` | Fase da dificuldade Normal |
| `isGame#2` | Fase da dificuldade Difícil |
| `GameOver` | Tela de **GAME OVER** com botão para voltar ao menu |

A troca de cenas é feita pelo script `ChangeScene`, ligado aos botões da interface.

```mermaid
flowchart LR
    Menu -->|New Game| MenuDifficulty
    Menu -->|Options| Options
    Options -->|back| Menu
    MenuDifficulty -->|Normal| G1[isGame#1]
    MenuDifficulty -->|Difícil| G2[isGame#2]
    G1 -->|sem vidas| GameOver
    G2 -->|sem vidas| GameOver
    G1 -->|pausa: menu| Menu
    G2 -->|pausa: menu| Menu
    GameOver -->|back| Menu
```

### 🎮 Controles
O personagem usa um `CharacterController` com movimento e câmera suavizados (`PlayerController`).

| Ação | Comando |
| --- | --- |
| Andar | **W, A, S, D** ou setas |
| Olhar ao redor | Mouse |
| Pausar / continuar | **Esc** |

### 🟡 Pontos, vidas e game over
- Cada fase tem **328 itens coletáveis** espalhados pelo labirinto. Ao encostar em um, ele some e o contador **Pontos** no HUD aumenta (`collectItems`).
- O jogador começa com **3 vidas**, mostradas no HUD como **Vidas**. Cada toque de um fantasma tira uma vida e, quando elas acabam, o jogo vai para a cena `GameOver` (`killPlayer`).
- Na fase Difícil, o script `RespawnPlayer` manda o jogador de volta ao ponto de respawn quando um fantasma o alcança.

### 👻 Fantasmas
- Quatro fantasmas (vermelho, rosa, azul e amarelo) andam pelo labirinto com **NavMesh** da Unity.
- Cada um percorre uma rota de pontos de patrulha, em loop (`Patrol`).
- Um trigger de teleporte (`Teleforter`) leva o fantasma que entra nele para outro ponto do mapa.

### 🗺️ Minimapa e pausa
- Um minimapa no canto da tela mostra o labirinto visto de cima, usando uma câmera que renderiza numa `RenderTexture`, com uma seta marcando o jogador.
- Ao apertar **Esc**, o jogo congela (`Time.timeScale = 0`), esconde o HUD e o minimapa e mostra a tela de **PAUSE**, com opção de voltar ao menu (`PauseGame`).

### ⚙️ Opções
A cena `Options` (`SettingsMenu`) permite:
- escolher a resolução entre as que o monitor suporta;
- trocar o nível de qualidade gráfica (Low, Medium, High);
- ajustar o volume pelo `AudioMixer` (`MainMixer`);
- ligar ou desligar a tela cheia.

---

## Tecnologias utilizadas

| Categoria | Tecnologia |
| --- | --- |
| Engine | [Unity 2019.2.12f1](https://unity.com/releases/editor/archive) |
| Linguagem | [C#](https://learn.microsoft.com/dotnet/csharp/) |
| IA dos inimigos | [NavMesh / NavMeshAgent](https://docs.unity3d.com/2019.2/Documentation/Manual/Navigation.html) |
| Interface | [Unity UI (uGUI)](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/index.html) e [TextMesh Pro 2.0.1](https://docs.unity3d.com/Packages/com.unity.textmeshpro@2.0/manual/index.html) |
| Áudio | [Audio Mixer](https://docs.unity3d.com/2019.2/Documentation/Manual/AudioMixer.html) com música de menu |
| Assets de apoio | Unity Standard Assets (personagens, CrossPlatformInput, ambiente) |

---

## Estrutura

```
Assets/
├── Scenes/                 # Menu, Options, MenuDifficulty, isGame#1, isGame#2, GameOver
│   └── isGame/             # NavMesh gerado para os fantasmas
├── Scripts/                # Scripts C# do jogo
│   ├── PlayerController.cs #   Movimento em primeira pessoa e câmera
│   ├── collectItems.cs     #   Coleta de itens e pontuação
│   ├── killPlayer.cs       #   Vidas e game over
│   ├── RespawnPlayer.cs    #   Volta o jogador ao ponto de respawn
│   ├── Patrol.cs           #   Patrulha dos fantasmas via NavMesh
│   ├── Teleforter.cs       #   Teleporte dos fantasmas
│   ├── PauseGame.cs        #   Pausa com Esc
│   ├── SettingsMenu.cs     #   Resolução, qualidade, volume e tela cheia
│   └── ChangeScene.cs      #   Troca de cenas e saída do jogo
├── Itens/                  # Prefabs do jogador, fantasmas, itens coletáveis, paredes e materiais
├── MiniMapa/               # RenderTexture e sprites do minimapa
├── Image/                  # Cursor, imagens de referência e sprites do Pac-Man
├── Efeitos/                # Música do menu
├── MainMixer.mixer         # Mixer de áudio usado no controle de volume
├── Standard Assets/        # Pacote padrão da Unity
└── TextMesh Pro/           # Recursos do TextMesh Pro
Packages/manifest.json      # Pacotes da Unity usados pelo projeto
ProjectSettings/            # Configurações do projeto (versão da Unity, cenas do build)
GAME#02.exe                 # Build pronta para Windows
GAME#02_Data/               # Dados da build
```

---

## Como rodar localmente

### Jogar a build pronta (Windows)

```bash
git clone https://github.com/Guilhermee19/maze-runner-3d.git
```

Depois, abra `GAME#02.exe` na pasta do projeto. A pasta `GAME#02_Data/`, a `MonoBleedingEdge/` e o `UnityPlayer.dll` precisam ficar ao lado do executável.

### Abrir o projeto na Unity

Pré-requisitos: **[Unity Hub](https://unity.com/download)** com o editor **Unity 2019.2.12f1** instalado (disponível no [arquivo de versões da Unity](https://unity.com/releases/editor/archive)).

1. Clone o repositório:
   ```bash
   git clone https://github.com/Guilhermee19/maze-runner-3d.git
   ```
2. No Unity Hub, clique em **Add** (ou **Open**) e selecione a pasta `maze-runner-3d`.
3. Abra o projeto com a versão **2019.2.12f1**. Versões mais novas podem pedir para atualizar o projeto.
4. Abra a cena `Assets/Scenes/Menu.unity` e aperte **Play**.

Para gerar uma nova build, use **File > Build Settings**. As seis cenas já estão cadastradas na ordem certa.

---

## Autor

Desenvolvido por **[Guilherme](https://github.com/Guilhermee19)**.
