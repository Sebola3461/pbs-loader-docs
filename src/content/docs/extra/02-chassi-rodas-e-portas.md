---
title: Chassi, rodas, portas, volante e bancos
description: "Configure os dados básicos do ônibus, os 7 tipos de chassi (do 4x2 ao superarticulado e biarticulado), partes articuladas, rodas, portas e câmeras."
sidebar:
  order: 2
---

Com a aba **Extra** aberta na barra lateral (**N**) do Blender, o fluxo básico consiste em preencher os dados globais em **Ônibus Extra** e depois selecionar cada peça 3D importante para definir o seu **Papel do objeto**.

![Visão geral de um ônibus articulado no Blender com a aba Ônibus Extra aberta](../../../assets/extra/01-chassi-articulado.png)

## 1. Painel "Ônibus Extra" (dados do pacote)

No topo da aba **Extra**, preencha os campos da cena:

| Campo | Descrição | Exemplo |
|---|---|---|
| **Id** | Identificador único: 3 a 64 caracteres (`a-z`, `0-9`, `-`, sem espaços) | `o500u-1726` |
| **Nome** | Nome exibido no menu de escolha do jogo (1 linha) | `Caio Millennium O-500U` |
| **Autor** | Seu nome ou equipe | `Sua Equipe` |
| **Versão** | Formato `X.Y.Z` | `1.0.0` |
| **Chassi** | Configuração de eixos e partes (veja tabela abaixo) | `Rígido (4x2)` |
| **Massa da frente (kg)** | Massa da carroceria principal (1.000 a 60.000 kg) | `11000` |
| **Raio das rodas (m)** | Raio externo do pneu em metros (0,2 a 1,5 m) | `0.52` |
| **Pasta do pacote** | Pasta destino dentro de `mods/buses/` | `C:\ProtonBus\mods\buses\meu-onibus` |
| **Pasta de skins** | Subpasta dentro do pacote com as pinturas (vazio desativa) | `skins` |
| **Sistema de som** | `Clássico` (jogo ou `sounds1.txt`) ou `FMOD` (bancos `.bank`) | `FMOD` |

## 2. Configurando os 7 tipos de chassi

O Extra suporta todos os principais chassis de ônibus urbanos e rodoviários mapeados nativamente para os templates do Proton Bus v307:

| Chassi no Blender (`tipo` no TOML) | Eixos e partes | Template no jogo | Campos extras obrigatórios |
|---|---|---|---|
| **Rígido (`rigido`)** | 4x2 (1 dianteiro + 1 traseiro) | `4x2` | 4 rodas básicas |
| **Trucado (`trucado`)** | 6x2 (1 dianteiro + 2 traseiros) | `6x2` ou `6x2_nodirectional` | + `2ª traseira esquerda/direita` e opção **Eixo traseiro direcional** |
| **Trucado frontal (`trucado_frontal`)** | 6x2 (2 dianteiros esterçantes + 1 traseiro, ex.: VW 26.280) | `6x2_nodirectional` + Ackermann duplo no VPP | + `2ª dianteira esquerda/direita` |
| **Trucado duplo (`trucado_duplo`)** | 8x2 (2 dianteiros esterçantes + 2 traseiros, ex.: DD) | `8x2` ou `8x2_nodirectional` | + `2ª dianteira *`, `2ª traseira *` e opção **Eixo traseiro direcional** |
| **Articulado (`articulado`)** | 6x2 em 2 partes (1 eixo no reboque) | `articulated_pusher` ou `articulated_puller` | Escolha **Tração** (`Empurrador` / `Puxador`) + **1 parte** |
| **Superarticulado (`superarticulado`)** | 8x2 em 2 partes (2 eixos no reboque) | `articulated_pusher_double` | **1 parte** com `roda` + `2ª roda esquerda/direita` (sempre empurrador) |
| **Biarticulado (`biarticulado`)** | 8x2 em 3 partes (1 eixo em cada reboque) | `biarticulated` | **2 partes** (sempre puxador) |

:::note[Sobre o eixo direcional no Trucado e Trucado Duplo]
Quando **Eixo traseiro direcional** está marcado (padrão), o último eixo traseiro esterça levemente nas curvas usando o template `6x2` / `8x2`. Desmarque-o se o seu ônibus tiver terceiro eixo fixo (`6x2_nodirectional` / `8x2_nodirectional`). No **Trucado frontal**, ambos os eixos dianteiros esterçam automaticamente com geometria Ackermann calculada pelo Extra em tempo real.
:::

## 3. Marcando as rodas (`RODA`)

Selecione cada objeto de roda separadamente e, em **Papel do objeto**, escolha **Roda**:

![Roda dianteira esquerda selecionada com origem no centro e Papel Roda](../../../assets/extra/02-roda-origem.png)

- Para **Rígido**: marque `Dianteira esquerda`, `Dianteira direita`, `Traseira esquerda` e `Traseira direita`.
- Para **Trucado (6x2)**: adicione `2ª traseira esquerda` e `2ª traseira direita` no último eixo.
- Para **Trucado frontal (6x2)**: adicione `2ª dianteira esquerda` e `2ª dianteira direita` no segundo eixo dianteiro.
- Para **Trucado duplo (8x2)**: marque todas as 8 rodas (`Dianteira`, `2ª dianteira`, `Traseira`, `2ª traseira`).
- Para **Articulados (`articulado`, `superarticulado`, `biarticulado`)**: as rodas dos reboques usam `Parte: esquerda` e `Parte: direita` (e no **Superarticulado**, também `Parte: 2ª esquerda` e `Parte: 2ª direita`), informando o número da **Parte** (`1` ou `2`).

:::tip[Dica: roda dupla traseira]
Se um pneu tem roda interna, aro e porcas em objetos separados, junte-os no mesmo objeto (`Ctrl+J`) ou torne as peças filhas do objeto principal da roda antes de exportar — o Extra gira a peça marcada inteira junto com seus filhos.
:::

## 4. Articulados, superarticulados e biarticulados (Partes, Junta e Sanfona)

Quando o chassi é **Articulado**, **Superarticulado** ou **Biarticulado**, uma seção **Partes do articulado (depois da frente)** aparece em **Estados, partes e clipes**:

1. **Crie uma Coleção no Blender para cada parte atrás da frente:** por exemplo `Reboque` (para a parte 1) e `Reboque2` (para a parte 2 de um biarticulado). Coloque dentro dessa coleção todas as malhas que pertencem àquela seção traseira (carroceria da parte, vidros, bancos, portas daquela parte, etc.).
2. Em **Estados, partes e clipes > Partes do articulado**, clique no **`+`** (1 parte para articulado/superarticulado, 2 partes para biarticulado), aponte a **Coleção** correspondente e defina a **Massa (kg)** daquela parte (500 a 40.000 kg).
3. **Junta (`JUNTA`):** crie um `Empty` (ou use um nó pivô) exatamente no centro onde a parte dobra em relação à parte da frente, marque **Papel = Junta** e preencha **Parte** (`1` ou `2`).
4. **Rodas da parte:** marque as rodas do reboque como `Parte: esquerda` e `Parte: direita` (e `Parte: 2ª esquerda/direita` no superarticulado) e preencha **Parte = `1`** (ou `2`).
5. **Sanfona (`SANFONA`):** selecione a malha da sanfona/fole da articulação, marque **Papel = Sanfona**, informe **Parte** (`1` ou `2`) e use **É o aro do meio?** apenas se for um aro/miolo rígido no centro do fole; deixe desmarcado para o fole deformável.

## 5. Portas de passageiros (`PORTA`)

Selecione cada folha de porta (lembrando de colocar a **origem na dobradiça** se for porta giratória) e escolha **Papel = Folha de porta**:

![Folha de porta marcada com Lado, Número, Uso e Animação](../../../assets/extra/03-porta-config.png)

| Campo | Como preencher |
|---|---|
| **Lado** | `Direito` (calçada, `-X`) ou `Esquerdo` (`+X`) |
| **Porta nº** | `1`, `2`, `3`... sem pular números no mesmo lado (máx. 6 por lado) |
| **Folha** | `1` (porta simples ou 1ª folha) ou `2` (2ª folha de porta dupla) |
| **Uso** | `Entrada`, `Saída` ou `Ambas` (deve ser igual nas duas folhas da mesma porta) |
| **Animação** | Veja os 3 tipos abaixo |

Os **3 modos de animação de porta**:
- **Girar (dobrável / pivotante):** gira em torno do eixo vertical `Z` da origem. Preencha **Ângulo (°)** (ex.: `-90` na folha 1, `90` na folha 2) e **Tempo (s)**.
- **Deslizante (corre para o lado):** desliza ao longo do eixo longitudinal da lateral. Preencha **Deslocamento (m)** (ex.: `-0.65` ou `0.65`) e **Tempo (s)**.
- **Clipe (animação do Blender):** usa uma Action animada diretamente no Blender (por exemplo, portas pantográficas complexas com vários braços).

## 6. Volante, Bancos e Câmeras / Espelhos

### Volante (`VOLANTE`)
- Selecione o aro/cubo do volante (origem centrada na coluna de direção), escolha **Papel = Volante** e ajuste **Voltas de batente a batente** (padrão `2.5` ou `3.0`).
- Para inclinar o volante corretamente na cabine, incline o próprio objeto no Blender; o jogo gira em torno do eixo local `Z`/`Y` da peça.

### Bancos de passageiros (`BANCO`)
- Selecione os objetos de assento (um objeto por passageiro sentado) e escolha **Papel = Banco**.
- A origem de cada objeto define onde os pés/quadril do passageiro encaixam (oriente o objeto olhando para frente `-Y`, ou posicione o centro do assento no local onde o passageiro senta).

### Câmeras e Espelhos (`CAMERA`)
Você pode usar objetos `Camera` do Blender (ou `Empty`) com **Papel = Câmera / Espelho**:

| Função | O que define |
|---|---|
| **Motorista (cabeça)** | Posição inicial da visão interna do motorista |
| **Passageiro (cabine)** | Câmera interna alternativa |
| **Retrovisor esquerdo / direito / interno** | Posição e ângulo dos espelhos virtuais e espelhos 3D do jogo |
| **Câmera para monitor** | Fonte de vídeo para um `Monitor ao vivo` (câmera de ré, portas, salão) |

:::tip[Dica para câmeras no Blender]
No Blender, uma `Camera` nativa aponta para o próprio `-Z` local (com `+Y` para cima). Basta posicionar e apontar a câmera na cena exatamente para onde você quer olhar — o Extra converte a matriz corretamente para a Unity.
:::
