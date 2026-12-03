---
title: "Tutoriais práticos: faróis, setas e botões"
description: "Passo a passo completo no Blender e no pacote.toml para fazer faróis e lanternas que brilham de verdade, setas, freio/ré, chave giratória do farol, chave de seta e comandos comuns do painel."
sidebar:
  order: 6
---

Este guia junta receitas práticas para as partes mais comuns de qualquer ônibus na Fase Extra — mostrando exatamente o que configurar no Blender (**aba Extra**) e como fica no `pacote.toml`.

---

## 1. Como fazer uma superfície brilhar ao ligar (farol, lanternas, setas, freio, ré)

:::caution[Por que a lente do farol fica escura mesmo com `Luz real`?]
A seção **Luz real (`[[luz]]`)** cria apenas a **luz da Unity** que ilumina a pista e o cone/halo volumétrico — ela **não acende o material** da malha 3D. Para a lente, lanterna ou ícone do painel **brilhar com luz própria**, você precisa combinar **material `Emissivo`** + **animação `Mostrar`**.
:::

### Passo a passo no Blender

1. **Separe a malha que vai acender**
   - Duplique a face da lente do farol (ou separe o objeto apagado do objeto aceso) e avance a cópia ~`1 mm` para fora da lente apagada para não haver *Z-fighting*.
   - Dê um nome claro, por exemplo `Farol.Baixo.Emissivo`.
2. **Aplique o shader `Emissivo` no material**
   - Com `Farol.Baixo.Emissivo` selecionado e seu material ativo, abra **Extra → Material** e clique em **Emissivo**.
   - Isso ajusta o `Principled BSDF` (`Emission Strength = 1.0`) e liga a textura/cor base na entrada `Emission Color`. Se quiser um brilho mais intenso à noite, aumente **Emission Strength** (ex.: `2.0` a `4.0`) no shader do material no Blender.
3. **Configure quando a lente aparece (`Animação → Mostrar`)**
   - Ainda com `Farol.Baixo.Emissivo` selecionado, vá em **Extra → Papel do objeto**:
     - **Papel no Extra:** `Animação` (`[[animar]]`)
     - **Tipo:** `Mostrar` (`mostrar`)
     - **Valor:** selecione ou digite a condição (ex.: `jogo.farol`)

No `pacote.toml`, fica assim:

```toml
[[animar]]
no = "Farol.Baixo.Emissivo"
tipo = "mostrar"
valor = "jogo.farol"
```

### Receita completa de farol dianteiro (lente brilhante + foco na pista)

Para um farol completo (lente acendendo no modelo **e** facho iluminando o asfalto):

1. **`Farol.Baixo.Emissivo`** (malha da lente com material **Emissivo**):
   - **Papel:** `Animação` → **Tipo:** `Mostrar` → **Valor:** `jogo.farol`
2. **`Farol.Alto.Emissivo`** (malha do refletor alto com material **Emissivo**, opcional):
   - **Papel:** `Animação` → **Tipo:** `Mostrar` → **Valor:** `jogo.farol_alto`
3. **Dois objetos `Light` do tipo `Spot` no Blender** (posicionados na frente do ônibus apontando para a pista):
   - No `Spot` do farol baixo: **Papel:** `Luz real` → **Acende quando:** `jogo.farol` → **Alcance (m):** `45` → **Atmosfera:** `1.0`
   - No `Spot` do farol alto: **Papel:** `Luz real` → **Acende quando:** `jogo.farol_alto` → **Alcance (m):** `90` → **Atmosfera:** `1.5`

```toml
[[animar]]
no = "Farol.Baixo.Emissivo"
tipo = "mostrar"
valor = "jogo.farol"

[[animar]]
no = "Farol.Alto.Emissivo"
tipo = "mostrar"
valor = "jogo.farol_alto"

[[luz]]
no = "Spot.FarolBaixo"
tipo = "spot"
quando = "jogo.farol"
intensidade = 3
alcance_m = 45
atmosfera = 1

[[luz]]
no = "Spot.FarolAlto"
tipo = "spot"
quando = "jogo.farol_alto"
intensidade = 5
alcance_m = 90
atmosfera = 1.5
```

---

## 2. Setas externas, lanternas, freio, ré e painel aceso

O mesmo esquema de **malha separada + material `Emissivo` + `Animação (Mostrar)`** resolve toda a sinalização externa e interna do ônibus:

| Parte do ônibus | Material | `Tipo` | Expressão em `Valor` (`quando`) | Resultado no jogo |
|---|---|---|---|---|
| **Seta esquerda (externa e painel)** | Emissivo | `mostrar` | `jogo.seta_esquerda e jogo.pisca_aceso` | Pisca na seta esquerda e no pisca-alerta |
| **Seta direita (externa e painel)** | Emissivo | `mostrar` | `jogo.seta_direita e jogo.pisca_aceso` | Pisca na seta direita e no pisca-alerta |
| **Lanterna / meia-luz traseira e lateral** | Emissivo | `mostrar` | `jogo.farol` | Acende junto com o farol |
| **Luz de freio / brake-light** | Emissivo | `mostrar` | `jogo.freio > 0.05` | Acende ao pisar no freio |
| **Luz de ré (lente)** | Emissivo | `mostrar` | `jogo.re` | Acende ao engatar a ré |
| **Iluminação dos mostradores e teclas** | Emissivo | `mostrar` | `jogo.eletrica e jogo.farol` | Acende os textos/ponteiros à noite |

:::tip[Luz real na ré e na porta]
Na luz de ré você também pode adicionar uma `Light` (`Spot`) apontando para trás com **Papel = `Luz real`** e **Acende quando = `jogo.re`**. Na porta de entrada, uma `Point` com **`jogo.porta_d1`** ilumina o degrau só quando a porta abre!
:::

---

## 3. Botões e chave giratória de farol

Antes de configurar qualquer botão giratório ou alavanca, **coloque a origem (`Origin`) do objeto exatamente no pivô de giro** no Blender.

### Opção A — Chave giratória de 3 estágios (`Off / Baixo / Alto`)

É a chave padrão do Proton Bus (`0 = Desligado`, `1 = Farol baixo`, `2 = Farol alto`):

- **Papel no Extra:** `Botão` (`[[botao]]`)
- **Nome na dica:** `Farol`
- **Tipo:** `Giratório (seletor segmentado)` (`giratorio`)
- **Ação do jogo:** `Seletor de farol (Off/Baixo/Alto)` (`seletor_farol`)
- **Posições:** `3`
- **Gira por posição (°):** `45` *(ou o ângulo real entre cada marcação da sua chave)*
- **Gira no eixo:** `y` *(ou `z` / `-z`, dependendo da orientação local do objeto no Blender)*
- **Afunda (mm):** `0`

```toml
[[botao]]
no = "Painel.ChaveFarol"
nome = "Farol"
tipo = "giratorio"
acao = "seletor_farol"
posicoes = 3
giro_graus = 45
giro_eixo = "y"
```

- **Clique esquerdo** avança estágio (`0 → 1 → 2 → 0`); **clique direito** (com cursor livre) volta estágio.
- Se o jogador ligar ou desligar o farol pela **UI do jogo** ou pelo **teclado**, a chave 3D gira automaticamente para acompanhar.

### Opção B — Chave giratória ou interruptor só para Farol Baixo

Se no seu ônibus a chave aciona apenas `farol_baixo` (seja um interruptor **`Alternar`**, um switch tipo *rocker* ou um giratório ligado a `farol_baixo`):

- **Papel no Extra:** `Botão`
- **Tipo:** `Alternar` (`alternar`) para tecla/gangorra, ou `Giratório` (`giratorio`) para pino rotativo
- **Ação do jogo:** `Farol baixo` (`farol_baixo`)

Também permanece sincronizado com o botão da UI e o atalho de teclado. Para um botão separado de farol alto, use `Tipo = Alternar` e `Ação do jogo = Farol alto` (`farol_alto`).

### Opção C — Chave de 3 estágios com "meia-luz / lanternas" no estágio 1

O Proton Bus controla nativamente farol baixo e farol alto (`jogo.farol` e `jogo.farol_alto`). Se você quiser que o **estágio 1** acenda apenas as **lanternas/luzes do painel** e o **estágio 2** acenda o **farol baixo**:

1. Crie um **Parâmetro** em **Estados, partes e clipes**: nome `painel.farol_estagio`, inicial `0`.
2. Na chave giratória do farol, deixe **Ação do jogo** em `Nenhuma`, preencha **Estado / Parâmetro** com `painel.farol_estagio`, **Tipo = `Giratório`**, **Posições = `3`**.
3. Nas **lanternas e iluminação do painel** (`ANIMAR → Mostrar`), use:
   - **Valor:** `painel.farol_estagio >= 1 ou jogo.farol`
4. Na **lente e na `Luz real` do farol baixo**, use:
   - **Valor / Acende quando:** `painel.farol_estagio >= 2 ou jogo.farol`

:::note
Como a opção C usa um parâmetro próprio no estágio 1, ela acende o modelo pela chave 3D (e continua respeitando `jogo.farol` caso o jogador acione pela UI/teclado), mas o estágio 1 não dispara um comando separado no jogo porque o jogo não tem estágio independente de meia-luz.
:::

---

## 4. Chave de seta na coluna de direção

Na coluna de direção, o mais comum é a **alavanca da chave de seta** acompanhar automaticamente qualquer comando (teclado, UI ou clique no 3D), sem travar caso você ligue pelo teclado:

### Alavanca animada (acompanha teclado, UI e cliques)

1. Coloque a **origem** da alavanca na junta onde ela gira na coluna de direção.
2. Configure **Papel no Extra = `Animação`**:
   - **Tipo:** `Girar`
   - **Eixo local:** o eixo de giro da haste (ex.: `z` ou `-z`)
   - **Valor (Personalizado):**
     ```text
     (jogo.seta_direita e nao jogo.seta_esquerda) - (jogo.seta_esquerda e nao jogo.seta_direita)
     ```
   - **Entrada de / até:** `-1` até `1`
   - **Saída de / até:** `-18` até `18` *(ajuste o ângulo conforme sua alavanca; inverta o sinal ou o eixo se virar para o lado contrário)*
   - **Suavizar (s):** `0.08`

> Quando a seta esquerda está ligada, a expressão vale **`-1`** (`-18°`). Na seta direita, vale **`+1`** (`+18°`). No centro **ou com o pisca-alerta ligado** (em que ambos os lados ficam ativos), vale **`0`** (`0°`).

```toml
[[animar]]
no = "Coluna.ChaveSeta"
tipo = "girar"
eixo = "z"
valor = "(jogo.seta_direita e nao jogo.seta_esquerda) - (jogo.seta_esquerda e nao jogo.seta_direita)"
de = [-1, 1]
para = [-18, 18]
suavizar_s = 0.08
```

### Botões clicáveis para setas e pisca-alerta

- **Botão dedicado de Seta Esquerda / Seta Direita:** `Papel = Botão`, `Tipo = Alternar`, `Ação = Seta esquerda` (`seta_esquerda`) ou `Seta direita` (`seta_direita`).
- **Botão de Pisca-alerta (triângulo vermelho):** `Papel = Botão`, `Tipo = Alternar`, `Ação = Pisca-alerta` (`pisca_alerta`), opcionalmente junto com uma malha emissiva interna configurada com `Animação → Mostrar` e `Valor = (jogo.seta_esquerda e jogo.seta_direita) e jogo.pisca_aceso` (ou simplesmente `jogo.pisca_aceso e jogo.seta_esquerda`).
- **Clique direto nos dois lados da haste da coluna:** se quiser clicar na haste em 3D, você pode colocar dois pequenos colisores/objetos invisíveis ou botões dedicados ao lado da alavanca (`seta_esquerda` e `seta_direita`) enquanto a haste visual gira pela `[[animar]]` acima.

---

## 5. Outros botões e comandos comuns do painel

| Componente | Configuração recomendada no painel **Extra** |
|---|---|
| **Chave de elétrica / ignição** | `Botão` → `Tipo = Alternar` (ou `Giratório` 2 pos.) → `Ação = Elétrica` (`eletrica`) |
| **Botão de partida** | `Botão` → `Tipo = Pressionar` → `Ação = Partida` (`partida`) → `Trava = jogo.eletrica e jogo.freio_de_mao e nao jogo.motor` |
| **Freio de estacionamento (maneco)** | `Botão` → `Tipo = Alternar` → `Ação = Freio de mão` (`freio_de_mao`), com **Gira / Switch (°)** se for alavanca giratória |
| **Botões de porta (`D1`, `D2`, ...)** | `Botão` → `Tipo = Alternar` → `Ação = Porta D1` (`porta_d1`), opcionalmente com `Trava = jogo.velocidade_kmh < 5` |
| **Luzes do salão (1, 2, 3)** | `Botão` → `Tipo = Alternar` → `Ação = Luz do salão 1` (`luz_interna_1`) + `Light (Point)` com `Acende quando = jogo.luz_interna_1` |
| **Limpador de para-brisa** | Chave giratória `Tipo = Giratório`, `Posições = 3`, `Ação = Seletor de limpador` (`seletor_limpador`); palhetas animadas por **Clipe** com `Toca quando = jogo.limpadores > 0` |
| **Campainha / parada solicitada** | `Botão` → `Tipo = Pulso` → `Ação = Campainha` (`parada_solicitada`) + aviso emissivo `Mostrar` com `jogo.eletrica e jogo.parada_solicitada` |
| **Buzina** | `Botão` → `Tipo = Pressionar` → `Ação = Buzina` (`buzina`) |
