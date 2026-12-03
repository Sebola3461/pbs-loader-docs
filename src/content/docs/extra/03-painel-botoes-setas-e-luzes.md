---
title: Painel, botões, ponteiros, setas e luzes espia
description: "Monte um painel completo e interativo: botões clicáveis, chaves giratórias, ponteiros (velocímetro, RPM, ar), setas piscando, luzes espia e clipes do Blender."
sidebar:
  order: 3
---

Todo o sistema de painel do Extra funciona com três blocos que conversam entre si:

1. **Estados e parâmetros** (valores guardados pelo ônibus e variáveis já fornecidas pelo jogo).
2. **Botões (`BOTAO`)** que o jogador clica com o mouse para ligar estados, disparar ações do jogo ou enviar eventos para telas Lua.
3. **Animações (`ANIMAR`) e Clipes (`[[clipe]]`)** que lêem expressões a cada quadro para mover ponteiros, acender setas/luzes espia e tocar animações do Blender.

## 1. Estados e parâmetros customizados

Antes de criar botões customizados (como chave geral, luz de leitura, seletor personalizado ou parcial do computador de bordo), abra o painel **Estados, partes e clipes** no Blender:

![Painel Estados, partes e clipes mostrando estados salvos e clipes do Blender](../../../assets/extra/06-estados-e-clipes.png)

- **Estado (sim/não):** verdadeiro ou falso (ex.: `painel.chave_geral`, `painel.iluminacao`).
- **Parâmetro (número):** valor numérico contínuo ou inteiro (ex.: `computador.km_inicio`, `painel.seletor_modo`).
- **Salvar entre sessões:** quando marcado, o Extra grava automaticamente o valor em disco ao sair da partida e restaura quando o jogador carregar aquele ônibus novamente.
- **Nome:** use sempre letras minúsculas separadas por ponto (ex.: `painel.chave_geral`). Nunca repita os nomes embutidos do Extra (`jogo.*`, `ar.*`, `motor.*`, etc.).

## 2. Botões clicáveis no painel (`BOTAO`)

O jogador pode clicar em qualquer botão com o **botão esquerdo** do mouse em qualquer câmera (no cursor livre ou pela mira central quando a câmera está presa). Parar o mouse em cima mostra o **Nome** do botão e, se estiver travado, o motivo do bloqueio.

Selecione a peça 3D do botão (seja uma tecla, pino ou chave giratória) e marque **Papel = Botão**:

![Botão Partida selecionado com regra de trava e curso de aperto](../../../assets/extra/04-painel-botao.png)

### Tipos de botão

| Tipo | Como se comporta | Quando usar |
|---|---|---|
| **Alternar (`alternar`)** | Liga ao clicar, desliga ao clicar de novo (inclusive switch tipo *rocker*) | Chave geral, ignição (`eletrica`), farol, portas, luzes internas |
| **Pressionar (`pressionar`)** | Fica ligado/acionado apenas enquanto segura o mouse | **Obrigatório** para `partida` e `buzina` |
| **Pulso (`pulso`)** | Dispara um toque rápido e afunda momentaneamente (`0,15 s`) | Campainha, botão Menu/OK do computador, zerar parcial |
| **Giratório (`giratorio`)** | Chave rotativa de `2` a `12` posições (esquerdo avança, direito volta) | `seletor_farol`, `seletor_limpador`, `seletor_marcha` ou parâmetro próprio |

### Campos do botão

- **Nome no jogo:** texto exibido na dica ao passar o mouse (ex.: `Partida`, `Porta 1`, `Chave geral`).
- **Estado / parâmetro:** opcional; nome de um estado/parâmetro seu que este botão altera ao clicar.
- **Ação do jogo:** opcional; comando direto para a carroceria do Proton Bus (veja tabela abaixo). Você pode preencher só `Estado`, só `Ação`, só `Evento`, ou combinar `Estado` + `Ação` + `Evento`!
- **Trava (`requer`) + Texto se travado:** expressão que precisa ser verdadeira para o clique funcionar. Por exemplo, no botão de **Partida**:
  - **Requer:** `jogo.eletrica e jogo.freio_de_mao e nao jogo.motor`
  - **Texto se travado:** `Ligue a ignição, puxe o freio de mão e deixe o motor parado`
- **Evento:** nome de evento enviado para a função `ao_evento(nome)` das telas Lua (ex.: `"proximo"`, `"ok"`).
- **Animação da própria tecla:**
  - Botões de apertar: **Afunda (mm)** (`3.0` a `8.0`) + **Afunda no eixo** (`-y` é para dentro do painel padrão).
  - Switches tipo *gangorra* (*rocker*): deixe `Afunda (mm) = 0` e preencha **Gira / Switch (°)** (ex.: `18`) + **Gira no eixo** (`x`).
  - Botões giratórios: escolha **Posições** (ex.: `3`), **Gira por posição (°)** (ex.: `45`) e **Gira no eixo** (`y`).

### Ações do jogo disponíveis para botões

| Categoria | Valores aceitos em `acao` |
|---|---|
| **Motor / Elétrica / Freio** | `eletrica`, `partida`, `freio_de_mao`, `buzina` |
| **Portas** | `porta_d1` .. `porta_d6`, `porta_e1` .. `porta_e6`, `todas_as_portas` |
| **Luzes externas e internas** | `farol_baixo`, `farol_alto`, `seta_esquerda`, `seta_direita`, `pisca_alerta`, `luz_interna_1`, `luz_interna_2`, `luz_interna_3` |
| **Limpadores e Ar** | `limpadores`, `limpadores_rapidos`, `ar_condicionado`, `ar_ventilador` |
| **Câmbio automático / Retarder / Controle** | `marcha_r`, `marcha_n`, `marcha_d`, `retarder_mais`, `retarder_menos`, `retarder_auto`, `piloto_automatico`, `limitador`, `parada_solicitada` |
| **Seletores giratórios (`tipo = "giratorio"`)** | `seletor_farol` (3 pos: Off/Baixo/Alto), `seletor_limpador` (3 pos: Off/Normal/Rápido), `seletor_marcha` (3 pos: R/N/D) |

## 3. Como configurar setas e luzes espia do painel

Qualquer ícone do painel (seta esquerda/direita, farol alto, bateria, freio de mão, portas abertas, baixa pressão de ar, reserva de combustível, etc.) usa **dois passos**:

1. **No painel Material:** selecione o objeto do ícone e clique em **Emissivo** para ele acender com brilho próprio mesmo no escuro.
2. **Em Papel do objeto:** escolha **Animação (`ANIMAR`)** -> **Tipo = `Mostrar (acende quando verdadeiro)`**.

### Receitas prontas para luzes do painel

| Luz espia | Expressão em `Valor` (`quando`) | Observação |
|---|---|---|
| **Seta esquerda (piscando)** | `jogo.seta_esquerda e jogo.pisca_aceso` | O `jogo.pisca_aceso` alterna no mesmo ritmo do jogo |
| **Seta direita (piscando)** | `jogo.seta_direita e jogo.pisca_aceso` | Também cobre o pisca-alerta automático do jogo |
| **Farol baixo** | `jogo.farol` | |
| **Farol alto** | `jogo.farol_alto` | |
| **Freio de mão puxado** | `jogo.freio_de_mao` | |
| **Porta(s) aberta(s)** | `jogo.portas_abertas` | Ou específica: `jogo.porta_d1` |
| **Bateria / Não carregando** | `jogo.eletrica e nao eletrica.carregando` | Apaga assim que o motor liga e o alternador carrega |
| **Alarme de ar baixo** | `jogo.eletrica e ar.alarme` | Acende abaixo de ~4 bar |
| **Parada solicitada** | `jogo.eletrica e jogo.parada_solicitada` | |
| **Reserva de combustível** | `jogo.eletrica e combustivel.reserva` | |
| **Superaquecimento** | `jogo.eletrica e motor.superaquecido` | |
| **Luz de freio (lanterna traseira)** | `jogo.freio > 0.05` | Serve também em malhas emissivas externas |
| **Luz de ré (lanterna traseira)** | `jogo.re` | |

:::tip[Iluminação geral do painel de instrumentos]
Para os mostradores e teclas iluminarem à noite ou ao ligar a meia-luz/farol, use um objeto com material **Emissivo** (ou overlay com texto translúcido) configurado com `Tipo = Mostrar` e `Valor = jogo.eletrica e jogo.farol`!

Veja exemplos passo a passo no Blender e em `pacote.toml` em [Tutoriais práticos: faróis, setas e botões](../06-receitas-farois-setas-e-chaves/).
:::

## 4. Como configurar ponteiros (velocímetro, RPM, pressão do ar, temperatura)

Para qualquer ponteiro ou alavanca contínua, selecione o ponteiro (com a **origem exatamente no pivô de giro**), marque **Papel = Animação** e **Tipo = `Girar`** (ou **`Mover`** para barras deslizantes):

![Ponteiro de RPM selecionado com mapeamento de entrada e saída em graus](../../../assets/extra/05-painel-ponteiro.png)

### Como funciona o cálculo de entrada e saída

O Extra faz uma regra de três linear entre **Entrada de / até** e **Saída de / até**:

- **Entrada de / até:** faixa real do valor lido (por exemplo, `0` até `3000` RPM).
- **Saída de / até:** ângulo em graus que o ponteiro deve assumir no início e no fim dessa faixa (por exemplo, `-120` até `+120` graus — uma abertura total de `240°` centrada no zero).
- **Como saber se aumenta ou diminui o grau?**
  - Se você aumentar a amplitude de `Saída` (ex.: mudar de `0..180` para `0..220`), o ponteiro **gira mais** para o mesmo valor de entrada — portanto, se a marcação do seu relógio tem escala até `220°`, usar `180°` faz o ponteiro marcar **para menos** (atrás do número real) e usar `260°` faz marcar **para mais**.
  - Se o ponteiro girar ao **contrário** (sentido anti-horário quando deveria ser horário), basta escolher o eixo oposto (ex.: trocar `y` por `-y`) ou inverter os sinais da saída (`120` até `-120`).
- **Suavizar (s):** amortecimento suave (`0.08` a `0.20` s deixa ponteiros analógicos muito realistas sem trepidação).

### Presets prontos de ponteiros

| Ponteiro | Expressão (`Valor`) | Entrada (`de .. até`) | Exemplo de Saída (`graus`) |
|---|---|---|---|
| **Velocímetro** | `jogo.velocidade_kmh` | `0` a `120` (ou `140`) | `-120` a `120` |
| **Conta-giros (RPM)** | `jogo.rpm` | `0` a `3000` | `-120` a `120` |
| **Pressão do ar (bar)** | `ar.pressao_bar` | `0` a `12` (ou `0` a `10`) | `-90` a `90` |
| **Temperatura do motor** | `motor.temperatura_c` | `40` a `120` | `-60` a `60` |
| **Nível de combustível** | `combustivel.nivel` | `0` a `1` | `-45` a `45` |
| **Tensão da bateria** | `eletrica.tensao_v` | `16` a `32` (sistema 24 V) | `-45` a `45` |

## 5. Clipes de animação do Blender (`[[clipe]]`)

Qualquer `Action` animada por keyframes no Blender (tampas, limpadores de para-brisa articulados, pedais, janelas, bancos pneumáticos) pode tocar automaticamente com uma expressão:

1. Anime o objeto por keyframes no Blender (por exemplo, quadro `1` fechado até quadro `25` aberto) e dê um nome claro para a Action no *Action Editor* (ex.: `AbrirTampa`).
2. Com o objeto selecionado na cena, vá em **Estados, partes e clipes > Clipes do Blender** e clique em **Clipes dos objetos selecionados** (ou `+` para adicionar).
3. Escolha a expressão em **Toca quando** (ex.: `painel.chave_geral`, `jogo.portas_abertas`, `jogo.limpadores > 0`) e a **Velocidade** (`1.0`).
4. Quando a expressão fica verdadeira, o clipe toca para a frente; quando fica falsa, volta ao contrário suavemente.

## 6. Referência de expressões e variáveis embutidas

Todas as expressões aceitam operadores lógicos em português ou símbolo:

- **Lógicos:** `e` (ou `&&`), `ou` (ou `||`), `nao` (ou `!`), `verdadeiro`, `falso`
- **Comparação:** `==`, `!=`, `<`, `<=`, `>`, `>=`
- **Aritmética e agrupamento:** `+`, `-`, `*`, `/`, `( ... )`

### Valores disponíveis em todo ônibus Extra

| Grupo | Nomes disponíveis |
|---|---|
| **Condução (`jogo.*`)** | `jogo.velocidade_kmh`, `jogo.rpm`, `jogo.marcha`, `jogo.re`, `jogo.acelerador` (0..1), `jogo.freio` (0..1), `jogo.eletrica`, `jogo.motor`, `jogo.freio_de_mao`, `jogo.portas_abertas` |
| **Luzes e comandos (`jogo.*`)** | `jogo.farol`, `jogo.farol_alto`, `jogo.seta_esquerda`, `jogo.seta_direita`, `jogo.pisca_aceso`, `jogo.parada_solicitada`, `jogo.luz_interna_1`, `jogo.luz_interna_2`, `jogo.luz_interna_3`, `jogo.limpadores` (0..2) |
| **Portas individuais (`jogo.*`)** | `jogo.porta_d1` .. `jogo.porta_d6`, `jogo.porta_e1` .. `jogo.porta_e6` |
| **Ar comprimido (`ar.*`)** | `ar.pressao_bar` (bar), `ar.alarme` (sim/não) |
| **Motor (`motor.*`)** | `motor.temperatura_c` (°C), `motor.ventoinha`, `motor.superaquecido` |
| **Elétrica (`eletrica.*`)** | `eletrica.tensao_v` (V), `eletrica.carga` (0..1), `eletrica.carregando` |
| **Combustível (`combustivel.*`)** | `combustivel.nivel` (0..1), `combustivel.litros` (L), `combustivel.consumo_l_h` (L/h), `combustivel.reserva` |
| **Clima e Odômetro** | `clima.chuva` (0..1), `clima.molhado` (0..1), `onibus.odometro_km` (km) |
