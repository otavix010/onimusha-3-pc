<h1 align="center">Onimusha 3: Demon Siege — port nativo para PC</h1>

<p align="center"><i>Onimusha 3: Demon Siege (PS2, NTSC-U SLUS-20694): port nativo para PC por recompilação estática (PS2Recomp). Em desenvolvimento.</i></p>

<p align="center">
  <a href="https://github.com/otavix010/onimusha-3-pc/commits/main"><img alt="Última atualização" src="https://img.shields.io/github/last-commit/otavix010/onimusha-3-pc?label=%C3%BAltima%20atualiza%C3%A7%C3%A3o"></a>
  <a href="https://github.com/otavix010/otavix-launcher/releases/latest"><img alt="Baixar o Otavix Launcher" src="https://img.shields.io/badge/Otavix%20Launcher-baixar-b00020"></a>
  <img alt="Windows 10/11" src="https://img.shields.io/badge/Windows-10%2F11-0078d4">
  <img alt="Linux / SteamOS: em desenvolvimento" src="https://img.shields.io/badge/Linux%20%2F%20SteamOS-em%20desenvolvimento-e0a000">
  <img alt="Em desenvolvimento" src="https://img.shields.io/badge/situa%C3%A7%C3%A3o-em%20desenvolvimento-f5a623">
</p>

<p align="center">
  <a href="#estado-atual-em-desenvolvimento">Estado atual: em desenvolvimento</a> ·
  <a href="#plataformas">Plataformas</a> ·
  <a href="#desempenho-medido">Desempenho</a> ·
  <a href="#como-gerar">Como gerar</a> ·
  <a href="#perguntas-frequentes">Perguntas frequentes</a> ·
  <a href="#licença-e-créditos">Licença e créditos</a> ·
  <a href="#english-summary">English</a>
</p>

> **Projeto de fãs, sem fins lucrativos.** *Onimusha* é marca registrada da Capcom; este projeto não tem relação com a Capcom. Este repositório **não contém o jogo**: você vai precisar da **sua própria cópia** do DVD (a versão americana, **SLUS-20694**).

Port nativo para PC por **recompilação estática** com o motor PS2 próprio do projeto, no mesmo esquema dos outros ports de PlayStation 2 do Otavix: o seu PC gera e compila o jogo a partir da sua ISO.

## Estado atual: em desenvolvimento

Jogável nos nossos testes com o motor 0.1.43: a abertura, os filmes, a cena de Paris e o início do jogo no templo Honnoji rodam com imagem e som. Nos testes, salvar no espelho de save e carregar pelo menu principal funcionaram, e o save state salva e carrega. Defeito conhecido: depois de carregar um save pelo menu principal, o fundo da tela de salvar aparece listrado (o salvamento funciona). As novidades ficam em `NOVIDADES.md`.

## Plataformas

| | **Windows** | **Linux / SteamOS** |
|---|---|---|
| Situação | **em desenvolvimento** (este port) | **em desenvolvimento** (pelo Proton) |
| Como jogar | `gerar.cmd` e `jogar.cmd` | `scripts/linux/gerar.sh --iso <sua ISO>` e `jogar.sh` |

## Desempenho medido

FPS no motor publicado, sem a resolução interna (1x). **Só colocamos o que foi medido**; as demais máquinas ainda não foram testadas com este jogo.

| Máquina | CPU | GPU | FPS |
|---|---|---|---|
| **PC 1** | Ryzen 7 9800X3D | RTX 5080 | 60 no pátio do Honnoji; 30 em frente ao salão principal; 20 na cena de Paris da abertura |
| **PC 2** | Core i5-11400F | RX 9060 XT | não medido |
| **Notebook** | Core i5-10300H (4/8) | GTX 1650 | não medido |
| **Portátil** | Legion Go S (Linux) | Radeon 780M | roda pelo Proton: ~15 na cena de Paris da abertura (motor 0.1.43) |

## Como gerar

**1. O que você precisa ter:** a sua cópia do *Onimusha 3* **americano** (SLUS-20694, Redump **"Onimusha 3 - Demon Siege (USA)"**) como imagem **.iso** do DVD. O gerador confere o executável do jogo pelo hash: outras versões não servem.

**2. No Windows**, instale as ferramentas (uma vez só), num terminal:
```
winget install Microsoft.VisualStudio.2022.BuildTools --override "--quiet --wait --add Microsoft.VisualStudio.Workload.VCTools --add Microsoft.VisualStudio.Component.VC.CMake.Project --includeRecommended"
```
Baixe este repositório (botão *Code > Download ZIP*, ou `git clone`) numa pasta **sem espaços no caminho**, deixe uns 8 GB livres, clique duas vezes em **`gerar.cmd`**, escolha a ISO e jogue com **`jogar.cmd`**. O gerador baixa sozinho o motor do port (pacote pronto, conferido pelo SHA-256) e o FFmpeg (LGPL).

**3. No Linux / SteamOS**, instale o GE-Proton na Steam (testado: GE-Proton 11; outros Proton podem funcionar, mas não foram testados) e abra a Steam uma vez; depois gere com `scripts/linux/gerar.sh --iso <sua ISO>` e jogue com `jogar.sh`. Na primeira vez o gerador baixa as ferramentas de compilação (o LLVM e o SDK do Windows); quem já gerou outro port não baixa de novo.

## Perguntas frequentes

**Este repositório tem o jogo?** Não. Você precisa da sua própria cópia do DVD; o gerador monta o port no seu PC a partir da sua ISO.

**Por que a geração demora mais que nos outros ports?** Boa parte do código do Onimusha 3 não está no executável: o jogo carrega do disco blocos de código para cada área. O gerador traduz também esses blocos (são 188, tirados da sua ISO).

**Roda no Linux ou no SteamOS?** Sim, pelo Proton, no mesmo estágio do Windows (em desenvolvimento). Testamos num portátil com Linux (Legion Go S): gera do zero, roda a abertura e a cena de Paris com som, e o save state salva e carrega; o salvamento no espelho ainda não foi testado no Linux. Na cena de Paris o portátil fica em ~15 quadros por segundo.

## Licença e créditos

- **O nosso código**: [MIT](LICENSE); os avisos do motor e de marcas estão em [AVISOS.md](AVISOS.md).
- **O motor do port** (o motor PS2 próprio do projeto, que o gerador baixa pronto) não é coberto pela licença MIT; os avisos de terceiros dele ficam no `TERCEIROS.txt` do pacote.
- *Onimusha* é marca registrada da Capcom. Este é um projeto de fãs, sem fins lucrativos, sem relação com a Capcom nem endossado por ela.

**Como é feito:** o Otavix é um projeto de fãs, sem fins lucrativos, desenvolvido com a ajuda de assistentes de IA (Claude, da Anthropic), que escrevem e testam boa parte do código sob a direção do autor. Cada versão passa por testes antes de ser publicada, e os reports dos jogadores entram no mesmo ciclo.

## English summary

A **native PC port** of *Onimusha 3: Demon Siege* (PlayStation 2, 2004) by **static recompilation** with the project's own PS2 engine. **Work in progress**, playable in our tests with engine 0.1.43 (intro, movies, the Paris scene and the start of the game at Honnoji temple, with sound; saving at the save mirror and loading from the main menu work, and save states work). Known issue: after loading a save from the main menu, the save screen background looks striped (saving still works). You will need your own copy of the **American** release (SLUS-20694, Redump "Onimusha 3 - Demon Siege (USA)") as an .iso. *Onimusha* is a trademark of Capcom; this is a non-commercial fan project, not affiliated with or endorsed by Capcom.

**Platforms:** Windows 10/11 (install Visual Studio 2022 Build Tools with C++ and CMake, then run `gerar.cmd` and play with `jogar.cmd`). Linux / SteamOS through Proton at the same stage (in development; tested with GE-Proton 11 on a Legion Go S: generates from scratch, runs the intro and the Paris scene with sound, save states save and load; saving at the mirror not tested on Linux yet; ~15 fps in the Paris scene). Measured on PC 1 (Ryzen 7 9800X3D, RTX 5080): 60 fps in the Honnoji courtyard, 30 in front of the main hall, 20 in the Paris scene of the intro. Machines not listed are not measured yet.

**How it is made:** Otavix is a non-profit fan project developed with the help of AI assistants (Anthropic's Claude), which write and test much of the code under the author's direction. Every release is tested before it is published, and player reports feed the same loop.
