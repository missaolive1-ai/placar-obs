<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="imagens/missao-live-branca.png">
    <img src="imagens/missao-live-escura.png" width="160" alt="Missão Live">
  </picture>
</p>

<h1 align="center">Placar OBS</h1>

<p align="center">
  <b>Placar e cronômetro grátis para transmissões no OBS Studio.</b><br>
  Você controla por um painel dentro do próprio OBS, ou pelo celular, e o placar aparece na live.<br>
  99 esportes e games, sem site, sem mensalidade, sem internet.
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ BAIXAR (WINDOWS E MAC)</b></a> &nbsp;·&nbsp;
  <a href="https://livepix.gg/missaolive"><b>♥ APOIAR PELO LIVEPIX</b></a>
</p>

---

![Placar OBS: placar na live e controle pelo celular](imagens/capa.png)

## O que ele faz

- **Painel dentro do OBS** — o instalador cria o painel "Placar" e configura o OBS sozinho. Um botão coloca o placar na cena.
- **Controle pelo celular** — abra o Placar Remoto no PC, leia o QR code e opere o placar de qualquer lugar da quadra (mesmo Wi-Fi; Windows).
- **Stream Deck** — cada comando tem um link para colar numa tecla: ponto, cartão, relógio, telas, desfazer e mais. Serve também para o Bitfocus Companion (Windows).
- **99 modalidades** — futebol, futsal, vôlei, basquete, handebol, tênis, beach tennis, lutas (MMA, boxe, jiu-jitsu, judô…), natação, atletismo, kart, skate, surf, ginástica, boliche, dardos, golfe, xadrez, truco e muito mais.
- **Regras de cada esporte** — tempos e períodos, acréscimos no futebol, sets automáticos com tie-break, tênis 15-30-40, rounds e punições nas lutas, posse de 24 s no basquete.
- **Gol e cartão com nome e minuto** — escolha o jogador do elenco; o minuto vem do relógio (ex.: `45+2'`). Cartões saem da tela sozinhos em 20 s.
- **Disputa de pênaltis** em bolinhas, que termina sozinha.
- **Games** — CS2, Valorant, Rainbow Six, LoL, Dota 2, Rocket League, EA FC e jogos de luta, com série MD1 a MD7 e placar de cada mapa. Free Fire, PUBG, Fortnite e Apex com abates, colocação por queda e classificação.
- **CS2 automático (beta)** — rounds, mapa, lado, C4 plantada e fim do mapa vêm direto do jogo (Windows).
- **Telas cheias** — intervalo, fim de jogo, escalações, próximo jogo e classificação do battle royale.
- **Faixa de patrocinadores** — até 10 logos girando embaixo do placar.
- **Provas e rankings** — classificação com largada, parciais e pódio (natação, atletismo, kart); notas de juízes com descarte (skate, surf, ginástica).
- **Visual ajustável** — 3 estilos, posição, tamanho, cor, nomes, siglas, cores e escudos dos times, salvos em pastas.
- **Desfazer, atalhos de teclado, mostrar/ocultar** o placar com um clique.

<p align="center">
  <img src="imagens/placar-lances.png" width="640" alt="Placar na live com autores dos gols e faixa de patrocínio">
</p>

<p align="center">
  <img src="imagens/placar-penaltis.png" width="640" alt="Disputa de pênaltis em bolinhas">
</p>

![Tela de fim de jogo](imagens/tela-fim-de-jogo.png)

![Placares de games: CS2, jogo de luta e Free Fire](imagens/games.png)

## Como instalar (Windows)

1. Vá em **[Releases](../../releases/latest)** e baixe `PlacarOBS-Setup.exe`.
2. **Feche o OBS** e execute o instalador. Não precisa ser administrador. Se aparecer **"O Windows protegeu o computador"**, clique em **Mais informações → Executar assim mesmo** (o instalador não tem assinatura digital paga).
3. Abra o OBS: o painel **Placar** já aparece. Na aba **Conexão**, clique em **Adicionar placar à cena atual**.

**Requisitos:** Windows 10 ou 11 · OBS Studio 28 ou mais novo.

**Atualizar:** feche o OBS e rode o instalador novo. Times salvos e o placar na cena continuam.

### Mac

Baixe `PlacarOBS-Mac.zip` em **[Releases](../../releases/latest)** e siga o arquivo **LEIA-ME PRIMEIRO** que vem dentro (instalação manual, sem o controle pelo celular).

## Controle pelo celular

<img align="right" src="imagens/painel-celular.png" width="220" alt="Painel do placar no celular">

1. No PC: **Menu Iniciar → Placar OBS → Placar Remoto (celular)**. Na primeira vez, permita no Firewall do Windows (redes privadas).
2. No OBS, aba **Conexão** do painel: o QR code aparece sozinho.
3. Leia o QR com a câmera do celular. O celular precisa estar no **mesmo Wi-Fi** do PC.

Tudo que você faz no celular aparece no PC, e vice-versa. Pode minimizar o Placar Remoto (ele fica no ícone perto do relógio), mas não feche durante o jogo.

<br clear="right">

## Stream Deck

1. No PC: abra o **Placar Remoto** (Menu Iniciar → Placar OBS) e deixe aberto.
2. No painel, aba **Conexão → Stream Deck → Ver comandos e links**, clique em **Copiar link**.
3. No Stream Deck, arraste a ação **Site (Website)**, cole o link e ligue a opção de segundo plano (**GET request in background**).

O link tem um código próprio: não mostre na live.

## CS2 com placar automático (beta)

1. No PC: abra o **Placar Remoto** (Menu Iniciar → Placar OBS) e deixe aberto.
2. No painel, escolha **CS2** e clique em **Configurar o CS2 deste PC**. Se o jogo estiver aberto, feche e abra de novo.
3. Entre na partida e marque quem está de CT. No intervalo a troca de lado é automática.

Usa o Game State Integration, recurso oficial do jogo que só informa o placar. Jogo em outro PC: no Placar Remoto, **CS2 → Salvar arquivo para outro PC**.

## Guia completo

O guia vem junto na instalação: **Menu Iniciar → Placar OBS → Guia do Placar OBS**, ou o botão **?** no painel.

## Apoie o projeto

O Placar OBS é **gratuito**. Se ele ajuda nas suas transmissões, apoie com qualquer valor:

### ♥ [livepix.gg/missaolive](https://livepix.gg/missaolive)

---

<sub>Placar OBS · Missão Live. Uso gratuito; veja [LICENCA.md](LICENCA.md). OBS Studio é um projeto independente; o Placar OBS não é afiliado ao OBS Project nem às empresas dos jogos citados.</sub>
