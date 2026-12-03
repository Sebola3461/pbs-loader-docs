---
title: Telas Lua, monitores ao vivo, luzes reais e materiais
description: "Crie computadores de bordo e letreiros LED em Lua, câmeras de ré em monitores ao vivo, faróis com feixe volumétrico e configure materiais (Pintura, Vidro com chuva e Emissivo) e skins."
sidebar:
  order: 4
---

Além de ponteiros mecânicos, o Extra traz telas programáveis em **Lua**, monitores de vídeo ao vivo de câmeras no ônibus, **luzes reais** (ponto e spot com feixe volumétrico) e shaders próprios para **pintura**, **vidro com chuva** e **emissivo**.

## 1. Telas desenhadas por Lua (`TELA`)

Use **Papel = Tela** para painéis multiplex, computadores de bordo, display de próxima parada no salão ou letreiro digital dinâmico:

![Objeto Tela selecionado com ferramentas Ajustar UV, Prévia da orientação e script Lua](../../../assets/extra/07-tela-lua-previa.png)

### Ajustando a UV e orientação antes de exportar

1. Crie um plano ou retângulo separado para a tela e posicione na frente do painel.
2. Em **Papel = Tela**, clique em **Ajustar UV da tela** (projeta a UV `0..1` inteira exatamente na face da malha).
3. Clique em **Prévia da orientação** para testar uma textura com uma **seta amarela apontando para CIMA**. Se a seta aparecer em pé e correta no Blender, o texto da sua tela Lua aparecerá correto no jogo. Clique novamente no botão para restaurar o material anterior.
4. Configure **Largura (px)**, **Altura (px)**, **Atualizações por segundo (Hz)** e aponte o arquivo **`.lua`** (ele é copiado automaticamente para `scripts/` na exportação).

### API disponível nos scripts Lua

Todo script roda isolado em *sandbox* (sem acesso a arquivos ou rede) e expõe as funções opcionais `desenhar()` e `ao_evento(nome)`, além de três tabelas globais:

#### Tabela `tela`
- `tela.largura`, `tela.altura` — resolução configurada em pixels
- `tela.limpar(cor)` — limpa a tela com a cor `"#RRGGBB"` ou `"#RRGGBBAA"`
- `tela.retangulo(x, y, largura, altura, cor)` — desenha um retângulo preenchido
- `tela.texto(x, y, texto, escala, cor)` — desenha texto com fonte pixelada (retorna a largura em px)
- `tela.medir(texto, escala)` — mede a largura do texto antes de desenhar (ótimo para centralizar ou alinhar à direita)
- `tela.barra(x, y, largura, altura, fracao, cor_barra, cor_fundo)` — barra de progresso (`0.0` a `1.0`)

#### Tabela `estado`
- `estado.ler(nome)` — lê qualquer valor embutido (`"jogo.rpm"`, `"ar.pressao_bar"`, `"combustivel.nivel"`) ou declarado em `[[estado]]` / `[[parametro]]`
- `estado.mudar(nome, valor)` — altera um `[[estado]]` ou `[[parametro]]` próprio do pacote

#### Tabela `linha` (letreiro e paradas)
- `linha.nome()` — nome completo da linha escolhida
- `linha.codigo()` — primeiro código numérico/alfanumérico (ex.: `"875P-10"`)
- `linha.destino()` — destino sem o código inicial
- `linha.parada_atual()` — nome do ponto onde o ônibus está parado agora (ou `""`)
- `linha.proxima_parada()` — nome do próximo ponto à frente
- `linha.distancia_proxima_m()` — distância em metros até o próximo ponto (ou `-1`)
- `linha.passageiros()` — quantidade de passageiros a bordo
- `linha.letreiro()` — índice selecionado no letreiro do jogo

### Exemplo pronto (`computador.lua`)

```lua
local FUNDO, TEXTO, DESTAQUE, APAGADO = "#05080C", "#D8F0FF", "#FFB000", "#203040"
local pagina = 1

function desenhar()
  tela.limpar(FUNDO)
  if not estado.ler("jogo.eletrica") then return end

  tela.retangulo(0, 0, tela.largura, 14, APAGADO)
  tela.texto(4, 4, pagina == 1 and "PAINEL" or "LINHA", 1, DESTAQUE)

  if pagina == 1 then
    local kmh = string.format("%.0f KM/H", estado.ler("jogo.velocidade_kmh"))
    local rpm = string.format("%.0f RPM", estado.ler("jogo.rpm"))
    local bar = string.format("AR %.1f BAR", estado.ler("ar.pressao_bar"))
    tela.texto(6, 22, kmh, 3, TEXTO)
    tela.texto(6, 52, rpm, 1, TEXTO)
    tela.texto(6, 66, bar, 1, DESTAQUE)
    tela.barra(6, 82, tela.largura - 12, 7, estado.ler("combustivel.nivel"), DESTAQUE, APAGADO)
  else
    tela.texto(6, 22, linha.codigo() .. " " .. linha.destino(), 1, TEXTO)
    tela.texto(6, 42, "PROX: " .. linha.proxima_parada(), 1, DESTAQUE)
    tela.texto(6, 64, "PAX: " .. string.format("%d", linha.passageiros()), 2, TEXTO)
  end
end

function ao_evento(nome)
  if nome == "proximo" then
    pagina = (pagina == 1) and 2 or 1
  end
end
```

## 2. Monitores ao vivo (`MONITOR`)

Quer uma tela mostrando em tempo real a **câmera de ré**, **câmera da porta traseira** ou **salão**?

1. Crie uma `Camera` (ou `Empty`) apontada para a área desejada (por exemplo, atrás do ônibus apontando para baixo/trás) e marque **Papel = `Câmera / Espelho`**, **Função = `Câmera para monitor`**.
2. Selecione o plano da tela no painel, ajuste a UV (**Ajustar UV da tela** + **Prévia da orientação**) e marque **Papel = `Monitor ao vivo`**.
3. Escolha a **Câmera** no seletor, defina a condição **Liga quando** (ex.: `jogo.re`, `jogo.portas_abertas`, `jogo.eletrica`), **Largura/Altura (px)** (`64..1024`), **FOV** (`90°`), **Quadros por segundo** (`15 Hz`) e marque **Espelhar horizontal** quando for câmera de ré!

## 3. Luzes reais e feixe volumétrico (`LUZ`)

Para iluminar de verdade a pista, o salão interno ou a cabine:

1. Adicione um objeto **Light** do Blender (`Spot` para faróis dianteiros / milha, ou `Point` para luminária interna de cabine/salão) — ou use um `Empty`/malha marcando o tipo manualmente.
2. Marque **Papel = `Luz real`**. Quando o objeto já é uma `Light` do Blender, **Tipo (`spot`/`ponto`), Cor e Abertura do cone (`angulo`)** vêm automaticamente da própria Light.
3. Configure **Acende quando** (ex.: `jogo.farol`, `jogo.farol_alto`, `jogo.luz_interna_1`, `jogo.re`), **Intensidade**, **Alcance (m)** e **Atmosfera (feixe volumétrico)** (`0` desliga o cone visível; `1.0` a `3.0` desenha o feixe volumétrico na névoa/noite).

:::note[Quer fazer a lente do farol ou a lanterna brilhar também?]
A **Luz real** ilumina o ambiente, mas não altera o material da malha. Para fazer a lente do farol, lanternas, setas ou luz de freio acenderem com brilho próprio, veja o passo a passo completo em [Tutoriais práticos: faróis, setas e botões](../06-receitas-farois-setas-e-chaves/).
:::

## 4. Materiais PBR e chuva no vidro (`Material`)

Selecione qualquer objeto que tenha um material e abra a seção **Material** na aba **Extra**:

![Painel Material mostrando Padrão, Pintura, Vidro e Emissivo](../../../assets/extra/08-material-e-fisica.png)

O Extra detecta e converte os materiais automaticamente com um clique:

| Botão | Shader aplicado no jogo | Quando usar |
|---|---|---|
| **Padrão** | Superfície PBR padrão (opaca, com rugosidade e metálico) | Chassi, borracha, painel plástico, bancos, metais, piso |
| **Pintura** | Lataria automotiva com verniz (*Clearcoat*) — **habilita skins** | Chapas externas da carroceria e portas pintadas que recebem pintura |
| **Vidro** | Vidro transparente com reflexo e **efeito de gotas de chuva** | Para-brisa, janelas laterais, farol de vidro, visores |
| **Emissivo** | Superfície que brilha no escuro usando a cor/textura base | Setas, lanternas traseiras, faróis acesos, luzes espia, letreiro |

:::tip[Dica para iluminação com skins]
Todas as malhas que usam o mesmo material **Pintura** (por exemplo `pintura.png`) trocam de textura juntas automaticamente quando o jogador escolhe outra pintura na pasta `skins/`.
:::

## 5. Pinturas / Skins (`pasta_skins`)

Para oferecer várias empresas/pinturas no seu ônibus Extra:

1. Deixe o campo **Pasta de skins** em **Ônibus Extra** como `skins` (padrão).
2. Crie a pasta `skins/` dentro da pasta do pacote (`mods/buses/meu-onibus/skins/`).
3. Coloque ali um par `.txt` + `.png` (ou `.dds`) para cada pintura, seguindo o formato padrão do Proton Bus (a primeira linha / chave aponta a imagem da skin aplicada sobre o material **Pintura**).
