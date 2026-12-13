---
title: Sala Privada P2P (jogar com amigos)
description: "Crie uma sessão privada diretamente dentro do jogo para jogar com amigos via Radmin VPN, Hamachi ou rede local — sem mp-servidor e sem lista estática de mods."
sidebar:
  order: 4
---

A partir do **`PBSLoaderCommonMultiplayer 0.6.0`**, você pode criar uma **Sala Privada P2P** diretamente dentro do jogo para dar um rolê com amigos — **sem baixar nem configurar `mp-servidor`**, sem `servidor.toml` e **sem lista estática de mods**.

---

## Como funciona

- **Mapa:** o host e os amigos precisam ter o **mesmo mapa mod instalado** na pasta de mapas do jogo (o jogo verifica automaticamente antes de entrar).
- **Ônibus e pinturas livres:** cada jogador escolhe **qualquer ônibus e pintura** da sua própria pasta de mods — inclusive ônibus que o amigo não tenha instalados.
- **Compartilhamento visual automático (sem LOD):** logo após entrar na pista, o jogo captura o visual real do seu ônibus (já com a pintura escolhida), salva em cache local (`UserData/PBSLoaderCommonMultiplayer/p2p_visuais/`) e envia direto aos amigos pela sessão. Da próxima vez que você dirigir aquele mesmo ônibus e pintura, o envio é instantâneo pelo cache.
- **Rede (Radmin VPN / Hamachi / LAN):** o host abre a sala na porta UDP escolhida (padrão `7777`). Amigos na mesma rede Radmin VPN, Hamachi ou Wi-Fi/LAN veem a sala aparecer automaticamente na aba **LAN**, ou podem adicionar o IP do host manualmente.

---

## Como criar uma sala privada (Host)

1. No menu principal do jogo, clique em **Multiplayer**.
2. Na barra da lista de servidores, clique em **Criar sala**.
3. Escolha o **mapa** na lista à esquerda.
4. No painel à direita, ajuste:
   - **Nome da sala** e **Senha** (opcional; vazio = sala aberta).
   - **Máximo de jogadores** (`4`, `8`, `12` ou `16`).
   - **Porta UDP** (padrão `7777`).
5. Clique em **Copiar endereço** (o mod detecta automaticamente seu IP do Radmin VPN, Hamachi ou rede local) e envie para seus amigos no Discord/WhatsApp.
6. Avance para escolher **qualquer ônibus** e **pintura** do seu jogo, selecione a linha e clique em **Criar sala e entrar**.

:::tip[Controles durante a partida]
Aperte **`Ctrl+Alt+J`** (ou clique no ícone de globo na borda esquerda da tela) para:
- Copiar o endereço da sua sala novamente.
- Trocar de ônibus ou pintura sem fechar a sala.
- Expulsar algum jogador clicando no nome dele na lista.
:::

---

## Como entrar na sala de um amigo

1. Certifique-se de estar na mesma rede **Radmin VPN**, **Hamachi** ou **rede local** do host e de ter o mesmo **mapa** instalado.
2. Abra **Multiplayer** no menu principal:
   - Se a sala já aparecer na aba **LAN / Todos** com o selo **Sala privada (P2P)**, basta clicar nela.
   - Se não aparecer automaticamente, clique em **Adicionar** e cole o endereço que o host enviou (ex.: `26.123.45.67` ou `26.123.45.67:7777`).
3. Se a sala tiver senha, digite-a no campo **Senha** à direita.
4. Clique em **Escolher ônibus**, escolha **qualquer ônibus e pintura** da sua pasta de mods, selecione a linha e clique em **Entrar na sala**.
