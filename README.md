<p align="center">
  <img src="https://skillicons.dev/icons?i=cs,dotnet,visualstudio,git,github" />
</p>

<h1 align="center">💣 MineSweeper</h1>
<p align="center"><i>Campo Minado clássico, construído do zero em C# sobre uma engine própria.</i></p>

<p align="center">
  <img src="https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white" />
  <img src="https://img.shields.io/badge/MonoGame-e73c3e?style=for-the-badge&logo=monogame&logoColor=white" />
  <img src="https://img.shields.io/badge/status-em%20desenvolvimento-yellow?style=for-the-badge" />
</p>

<p align="center">

![Gameplay do Campo Minado](/MineSweeper/Assets/gif/minesweeper_vid.gif)

</p>

---

## 📖 Sobre o projeto

Uma implementação do Campo Minado feita inteiramente do zero, sem frameworks prontos de jogo — só **C#**, **MonoGame** e muita tentativa e erro. O jogo roda sobre a [**SandboxEngine**](https://github.com/Asutsuo/MonoGame-Sandbox), uma engine própria desenvolvida em paralelo para dar suporte a sprites, animações e o loop de jogo.

A ideia por trás do projeto não foi só "recriar o Campo Minado", mas usá-lo como playground para resolver, na prática, problemas clássicos de programação de jogos: manipulação de spritesheets não uniformes, matrizes, recursão/propagação em grade (flood fill), detecção de vizinhança e input de mouse.

## ✨ Funcionalidades

- ✅ **Tabuleiro dinâmico** — gerado a partir de uma matriz de células (`Cell[,]`), cada uma responsável por seu próprio desenho e estado
- ✅ **Flood fill** — abertura em cascata de células vazias, replicando o comportamento do jogo original
- ✅ **Contagem de vizinhos (vizinhança de Moore)** — cada célula sabe quantas minas existem ao seu redor e exibe o número correspondente
- ✅ **Sistema de bandeiras** — marcação/desmarcação de células com o botão direito do mouse
- ✅ **Chording** — clique simultâneo nos vizinhos de uma célula numerada quando todas as bandeiras ao redor já foram posicionadas corretamente
- ✅ **Detecção de clique por célula** — cada célula reconhece cliques dentro de sua própria área (`Rectangle.Contains`)
- ✅ **Overlay de debug** — exibição da posição do mouse em tempo real durante o desenvolvimento
- ✅ **Reinício de partida** — botão de reset (emoji central do tabuleiro)
- ✅ **Cronômetro e contador de minas**

## 🏗️ Arquitetura

O projeto segue uma filosofia parecida com a de engines orientadas a objetos (como GameMaker): em vez de desenhar tudo manualmente dentro do loop principal, cada elemento do jogo sabe desenhar e atualizar a si mesmo.

```
Game1.cs        → orquestra o loop principal, cria o tabuleiro (Cell[,]) e distribui o input do mouse
Cell.cs         → representa uma célula: estado (fechada, aberta, marcada, mina),
                  posição, contagem de vizinhos, expansão (flood fill) e desenho
```

Cada `Cell` conhece sua própria área na tela, seu estado atual e o trecho da spritesheet correspondente — o `Game1` apenas percorre a matriz e manda cada célula atualizar e desenhar a si mesma.

## 🎨 Spritesheet

A spritesheet do jogo não segue uma grade perfeitamente uniforme, então os retângulos de cada sprite (células, bandeiras, números de vizinhança, emoji de reset) são mapeados manualmente em vez de calculados por uma fórmula genérica — uma decisão de arquitetura que também guiou o desenvolvimento da SandboxEngine em paralelo.

## 🚀 Como rodar

Baixe a versão mais recente na aba [**Releases**](https://github.com/Asutsuo/Minesweeper-MonoGame/releases) do repositório, extraia o arquivo e execute o executável do jogo.

Ou abra a solução (`.sln`) diretamente no Visual Studio e rode com `F5`.

## 🧭 Jornada de desenvolvimento

Esse projeto foi construído em etapas, aprendendo na prática:

- Definição do sistema de spritesheet e animação da engine base
- Primeiros testes de desenho em grade usando matrizes
- Migração de "desenhar sprites soltos" para "objetos que se desenham" (`Cell` desenhando a si mesma)
- Implementação do reconhecimento de clique por célula
- Implementação do **flood fill** para abertura em cascata
- Correção de um bug no **chording**, que inicialmente ignorava bombas não marcadas com bandeira
- Ajustes de `.gitignore` para versionar o projeto corretamente (removendo `.vs/`, `bin/`, `obj/` do controle de versão)

## 🛠️ Tecnologias

<p align="center">
  <img src="https://skillicons.dev/icons?i=cs,dotnet,visualstudio,git" />
</p>

## 👤 Autor

**Daniel Gomes**

<p align="left">
  <a href="https://github.com/Asutsuo">
    <img src="https://img.shields.io/badge/GitHub-black?style=for-the-badge&logo=github" />
  </a>
</p>

---

<p align="center"><i>Não coleciono tecnologias. Coleciono projetos que me obrigam a entender como elas funcionam.</i></p>
