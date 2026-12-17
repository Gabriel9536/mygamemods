# Catálogo de mods do Mundora

Este repositório é o **catálogo online** que aparece no jogo em **Mods → Catálogo**.
O jogo lê o [`index.json`](index.json) e baixa só o mod que o jogador escolher (nunca todos).
O índice é **assinado** (Ed25519, `index.json.sig`): o jogo só mostra o catálogo se a assinatura conferir. Antes de instalar, o jogo confere o **sha256** e o tamanho de cada arquivo: se não baterem, o mod é recusado.

## Mods disponíveis

| Mod | Versão | O que faz |
|---|---|---|
| Blocos de Cores | 1.0.0 | Azulejos esmaltados em 8 cores, com lajes e escadas |
| Calibre | 1.1.0 | Armas de fogo (pistola, revólver, submetralhadora, carabina, escopeta de bomba e fuzil de caça) com recarga, mira, recuo, estojos e sons de gravações reais (CC0 / CC BY, créditos dentro do mod). Não aparece para contas de criança. 1.1.0: acabamentos (skins) das armas, kits de pintura, estilhaço do vidro no quadro do tiro e legendas próprias |
| Engenho | 1.2.0 | Máquinas movidas a rotação no estilo Create: eixos, engrenagens, motores, processamento (mó, trituradores, prensa, batedeira, ventoinha), logística (funis, esteiras, braço robótico, filtros), fluidos, engenhocas móveis (pistões, rolamentos, elevadores), trens e trilhos, ferramentas e armaduras; com guia ilustrado no jogo. 1.1.0: sons de gravações reais (CC0 / CC BY, créditos dentro do mod) e legendas. 1.2.0: cliques de ajuste com som próprio, buzina do trem e laços de som revistos |
| Lanternas | 1.1.0 | Lanterna de papel e luminária de vidro fosco (luz 15) |
| Minigames | 0.1.0 | Servidor de minijogos num mundo vazio: lobby, Sky Wars (2 a 8 jogadores) e Build Battle (2 a 12), com moedas, estatísticas e ranking |
| RankUP | 0.1.0 | Servidor de RankUP: minas que se resetam, venda, dinheiro, 15 ranks, placar e tags num mundo vazio |

## Como publicar um mod novo ou uma versão nova

No repositório do jogo, com a pasta do mod pronta (`mod.json`, `data/`, `assets/`):

```
python tools\modkit\bmmodkit.py validate <pasta-do-mod>
python tools\modkit\bmmodkit.py pack <pasta-do-mod> -o "<este repositório>\mods"
cd "<este repositório>"
python "<repo do jogo>\tools\modkit\bmmodkit.py" index mods\*.bmmod --base-url "https://raw.githubusercontent.com/Gabriel9536/mygamemods/main/mods" -o index.json
git add . && git commit -m "mod: <nome> <versão>" && git push
```

Regras:
- Um arquivo `.bmmod` publicado **nunca é alterado**: uma versão nova gera um arquivo novo (`<id>-<versão>.bmmod`).
- O `index.json` é sempre gerado pelo `bmmodkit.py` (ele calcula o sha256 e o tamanho).
- Mods só de dados e arte (sem programas `.dll`/`.exe`; o jogo recusa).
