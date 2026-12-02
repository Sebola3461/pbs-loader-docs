---
title: Visão geral e instalação
description: "Comece do zero na Fase Extra: o que é, como instalar o mod e o plugin do Blender, orientação do ônibus e recarga rápida no jogo."
sidebar:
  order: 1
---

A **Fase Extra** (`PBSLoaderCommonExtra`) permite criar ônibus completos para o **Proton Bus Simulator Urbano** diretamente do Blender, sem precisar montar arquivos `.bus` legados, converter `.3ds`/`.c1` na mão ou escrever C# para animações e botões comuns.

Você modela e marca os objetos no Blender com o plugin oficial **Extra: ônibus** e exporta uma pasta de pacote pronta com `modelo.glb`, `pacote.toml`, `fisica.toml`, scripts Lua (`.lua`) e bancos de som (`.bank`). O mod `PBSLoaderCommonExtra` gera automaticamente a casca e cuida de física, painel, telas, luzes, skins, portas, espelhos e áudio dentro do jogo.

## Estrutura de um pacote Extra

Quando você exporta pelo Blender, a pasta dentro de `mods/buses/<seu-onibus>/` fica organizada assim:

```text
<pasta de mods do jogo>/
  buses/
    meu-onibus/
      pacote.toml           Configuração do ônibus (gerada pelo plugin)
      modelo.glb            Modelo 3D exportado do Blender
      fisica.toml           Física opcional (motor, câmbio, suspensão, sistemas)
      scripts/              Scripts .lua das telas do painel (se houver)
        computador.lua
      skins/                Pinturas (.txt + .png / .dds)
      som/                  Bancos do FMOD Studio (.bank + GUIDs.txt) e som.toml opcional
```

:::tip[Dica: pasta `_gerado/`]
Ao entrar no jogo, o Extra cria `meu-onibus.extra.ini` e a subpasta `_gerado/` automaticamente. Nunca edite `_gerado/` manualmente — ela é reconstruída sempre que o pacote muda.
:::

## O que você precisa

| Item | Versão / Papel | Onde baixar |
|---|---|---|
| **Proton Bus Simulator** | Versão **307** (Windows) | Jogo base |
| **PBSLoader (`PbsuLoader.exe`)** | `0.3.0` ou superior — instala MelonLoader `0.7.3`, `Utils`, `Interface` e `Extra` | [Releases do pbsu-loader](https://github.com/Sebola3461/pbsu-loader/releases) |
| **Blender** | **4.2 LTS** ou mais novo (recomendado; há versão legada para **4.1**) | [blender.org](https://www.blender.org/) |
| **Kit de teste / Plugin `extra_onibus`** | Extensão do Blender + validador `extra.exe` + `referencia.blend` | [Release Extra 0.1.0](https://github.com/Sebola3461/pbsu-loader/releases/tag/pbsloadercommonextra-v0.1.0) |

## Passo 1 — Instalar os mods no jogo

1. Baixe e abra o **`PbsuLoader.exe`**.
2. Aponte a pasta do jogo (onde fica o `Proton Bus Simulator.exe`) caso ela não apareça sozinha.
3. Confira se **PBSLoaderCommonUtils**, **PBSLoaderCommonInterface** e **PBSLoaderCommonExtra** estão marcados (todos vêm marcados como obrigatórios) e clique em **Aplicar**.
4. Clique em **▶ Jogar**. Na primeira execução, o MelonLoader demora alguns minutos preparando as bibliotecas.

![Tela principal do PBSLoader com os mods obrigatórios marcados](../../../assets/extra/00-pbsuloader-launcher.png)

## Passo 2 — Instalar o plugin no Blender

1. Baixe `extra_onibus-0.1.0.zip` (ou o `kit-teste-extra-*.zip`, que já traz o plugin dentro da pasta `blender/`).
2. No **Blender 4.2 ou mais novo**:
   - Vá em **Editar > Preferências > Extensões**.
   - Clique na seta no canto superior direito (`▾`) e escolha **Instalar do disco...**.
   - Selecione o arquivo `extra_onibus-0.1.0.zip`.
   *(No Blender 4.1, use **Editar > Preferências > Add-ons > Instalar**, aponte `extra_onibus-0.1.0-blender41.zip` e ative **Extra: ônibus**.)*
3. Ainda nas preferências da extensão **Extra: ônibus**, se você baixou o kit completo, aponte o campo **ExtraTool** para o `ferramenta/extra.exe`.
   - Com o `extra.exe` apontado, sempre que você clicar em **Exportar pacote**, o plugin valida o ônibus inteiro usando exatamente o mesmo leitor do jogo. Sem ele, o plugin exporta normalmente e faz as conferências básicas em Python.
4. Na vista 3D do Blender, aperte **N** para abrir a barra lateral direita e clique na aba **Extra**.

## Regra de ouro: orientação e origens no Blender

Antes de marcar qualquer objeto na cena, garanta duas regras de modelagem 3D que evitam 90% dos problemas no jogo:

### 1. Orientação padrão do Blender (`-Y` é a frente)

O plugin exporta o glTF usando o eixo padrão do Blender:

| Direção no mundo | Eixo no Blender | Onde fica no ônibus |
|---|---|---|
| **Frente** | **`-Y`** | Para-brisa e faróis dianteiros apontam para `-Y` |
| **Traseira** | **`+Y`** | Motor traseiro / fim da carroceria |
| **Cima** | **`+Z`** | Teto |
| **Esquerda** (motorista) | **`+X`** | Lado do posto do motorista |
| **Direita** (portas) | **`-X`** | Lado das portas de embarque |

:::caution[Atenção à escala e rotação aplicadas]
Se o ônibus inteiro estiver virado para outro lado, gire em Modo Objeto até a frente apontar para **`-Y`** e pressione **Ctrl+A > Todas as transformações** (ou ao menos **Rotação e Escala**). Escala negativa (`-1`) em objetos espelhados costuma inverter normais no jogo; sempre aplique escala e confira **Face Orientation** antes de exportar.
:::

### 2. Origem (pivô) nas peças que giram

O jogo gira **rodas**, **volante**, **folhas de porta**, **ponteiros** e **switches** em torno do **ponto laranja de origem** de cada objeto:

- **Rodas e volante:** selecione a peça e use **Objeto > Definir origem > Origem para geometria** (ou posicione o Cursor 3D no centro exato do eixo e use **Origem para Cursor 3D**). O botão **Verificar** do plugin avisa automaticamente se a origem de uma roda ou volante estiver longe da malha.
- **Folhas de porta giratórias:** coloque a origem no eixo da **dobradiça** (vertical em `Z`), senão a porta gira fora do batente.
- **Ponteiros do painel:** coloque a origem no centro do **pino do ponteiro**, não na ponta da agulha.

## Hot-reload rápido dentro do jogo (`Ctrl+Alt+R`)

Você não precisa fechar e abrir o Proton Bus a cada ajuste no Blender:

1. Com o jogo aberto e o ônibus Extra carregado, faça alterações no `.blend` e clique em **Exportar pacote** (ou edite `pacote.toml`, `fisica.toml`, `som.toml`, `.lua` ou skins).
2. Volte para o jogo e aperte **`Ctrl + Alt + R`**.
3. O Extra recarrega na hora o modelo (se `modelo.glb` mudou), manifestos, materiais, botões, ponteiros, telas Lua, física e som.

:::note[Exceções que exigem reescolher o ônibus]
Mudanças estruturais da casca (adicionar/remover eixos de chassi ou mudar a quantidade de portas/bancos no `.ini`) precisam recarregar o veículo no menu do jogo. Mudanças de painel, ponteiros, expressões, telas Lua, física e materiais funcionam instantaneamente no `Ctrl+Alt+R`.
:::
