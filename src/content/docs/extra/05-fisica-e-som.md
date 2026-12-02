---
title: Física customizada e Som (FMOD & Clássico)
description: "Configure motor, curvas de torque, câmbio automático ou manual, suspensão a ar (com ajoelhamento), sistemas elétrico/térmico/combustível e som FMOD Studio (incluindo padrão SCS)."
sidebar:
  order: 5
---

## 1. Física customizada (`fisica.toml`)

Na aba **Extra**, abra o painel **Física**. Com **Gerar o fisica.toml pelo plugin** marcado, você ajusta toda a mecânica do ônibus pela própria interface do Blender (ou edita o `fisica.toml` à mão depois se desligar essa opção):

![Painel Física aberto mostrando Motor, Câmbio automático e Retarder](../../../assets/extra/09-painel-fisica.png)

### Motor e curvas de torque
- **Marcha lenta (`marcha_lenta_rpm`)** e **Corte (`corte_rpm`):** o corte precisa ficar pelo menos 200 rpm acima da lenta.
- **Inércia (`inercia_kgm2`):** controla o quão rápido o giro sobe e cai em neutro/trocas (`2.0` a `3.5` para ônibus urbanos diesel).
- **Curva de torque:** pares `rpm:N·m` separados por espaço, cobrindo da marcha lenta até depois do corte (ex.: `600:420 800:580 1200:950 1800:915 2400:740 2500:650`).

### Câmbio automático e manual
- **Relações e Ré:** da 1ª até a última marcha em ordem **decrescente** (ex.: `3.43 2.01 1.42 1.00 0.83 0.59`, `re = 4.84`).
- **Automático (`automatico`):**
  - **Sobe com pé leve (`sobe_leve_kmh`)** e **pé no fundo (`sobe_fundo_kmh`):** uma velocidade por troca (se há 6 marchas, informe 5 números).
  - **Histerese (`0.3` a `0.95`)** e **Kickdown**: evita troca indecisa em subidas e reduz marcha no pé fundo.
  - **Conversor de torque:** `multiplicacao_estol`, `rpm_estol`, `acoplamento` e `trava_desde_marcha` (marcha a partir da qual o *lock-up* trava o conversor).
- **Manual (`manual`):** substitui o conversor pela capacidade da **Embreagem (`embreagem_torque_nm`)**.

### Retarder, Diferencial e Freios
- **Retarder:** número de estágios (`1` a `8`) e torque máximo de frenagem (N·m).
- **Diferencial:** relação final do eixo motriz (ex.: `5.857`, `4.88`, `3.73`).
- **Freios (`[freios]`):** opcional; deixe `0` para usar o padrão calibrado do jogo ou informe `freio_torque_nm` e `freio_de_mao_nm`.

### Suspensão (`[suspensao]`) e Articulação (`[articulacao]`)
- **A ar (`ar`):** ajuste `frequencia_hz` (`1.0` a `1.4` Hz), `amortecimento`, `nivelamento_mm_s`, **ajoelhamento** (`ajoelhar_mm`, `ajoelhar_lado`, `ajoelhar_eixos`) e **elevação** (`elevar_mm`).
- **Mola (`mola`):** `rigidez_kn_m` e `amortecedor_kns_m`.
- **A do jogo (`jogo`):** mantém a suspensão padrão da casca.
- **Articulação (articulados / superarticulado / biarticulado):** `articulacao_amortecimento_knms_rad` e `articulacao_limite_graus` (`5°` a `55°`).

### Sistemas simulados (`[arrefecimento]`, `[eletrico]`, `[combustivel]`)
Quando ligados, esses sistemas alimentam em tempo real as variáveis `motor.*`, `eletrica.*`, `combustivel.*` e interagem com as luzes espia, telas Lua e partida:
- **Arrefecimento:** radiador (`kW/°C`), temperatura ambiente, alarme e corte térmico automáticos.
- **Elétrico:** sistema `12 V` ou `24 V`, capacidade da bateria (`Ah`) e potência do alternador (`A`).
- **Combustível:** capacidade do tanque (`L`) e consumo específico (`g/kWh`).

---

## 2. Sistema de Som

Em **Ônibus Extra > Sistema de som**, escolha entre dois modos exclusivos (não misture os dois no mesmo pacote):

### Modo Clássico
- **Vazio:** usa os sons padrão do jogo.
- **Com arquivo:** aponte um `sounds1.txt` (ou outro `.txt` de som clássico) **dentro da pasta do pacote**; o Extra preserva as referências relativas de áudio sem depender de caminhos absolutos.

### Modo FMOD (FMOD Studio 2.04)

Permite usar áudio multipista realista sem calar ou misturar com os barulhos antigos do jogo (o Extra silencia automaticamente as fontes clássicas de motor/portas/freio do ônibus quando está no modo FMOD):

1. No Blender, selecione **Sistema de som = `FMOD`** e aponte **Bancos do FMOD** para a pasta `Build/Desktop/` do seu projeto do FMOD Studio (marque **Levar os arquivos de GUIDs**).
2. Ao exportar, o plugin copia os `.bank` (e `GUIDs.txt` / `.bank.guids`) para a pasta `som/` do pacote.
3. :::caution[Regra obrigatória do Master.bank]
   Sempre inclua o **`Master.bank`** do mesmo projeto (junto com o `Master.strings.bank`, ou `GUIDs.txt` / `.bank.guids`). Sem `Master.bank`, o FMOD carrega os bancos sem dar erro, mas **nenhum evento produz som**. Para pacotes feitos no modelo da SCS, use o `Master.bank` do projeto modelo da SCS junto com o `.bank` e o `.bank.guids` do seu motor!
   :::

### Ligação automática por convenção de nomes

Se você nomear os eventos e parâmetros no FMOD Studio seguindo a convenção abaixo (em **português ou inglês**, maiúsculas ou minúsculas, com ou sem acento/espaço), **nem precisa escrever `som.toml`** — tudo liga sozinho!

#### Eventos reconhecidos automaticamente
| Papel | Nomes aceitos no fim do evento (ex.: `event:/Bus/Motor`) |
|---|---|
| **Motor (contínuo)** | `motor`, `engine`, `exhaust`, `escapamento`, `turbo` |
| **Partida (1x)** | `partida`, `start`, `starter`, `motor_partida`, `engine_start` |
| **Desligar (1x)** | `desligar`, `desligamento`, `stop`, `engine_stop`, `motor_desligar` |
| **Retarder (contínuo)** | `retarder`, `retardador` |
| **Ventoinha (contínuo)** | `ventoinha`, `ventilador`, `fan` |
| **Compressor (contínuo)** | `compressor`, `compressor_ar`, `air_compressor` |
| **Descarga de ar (1x)** | `air_cutoff`, `descarga_compressor`, `corte_compressor` |
| **Rodagem / pneus (contínuo)** | `rodagem`, `pneus`, `rolling`, `tyres`, `tires`, `road`, `aero_noise`, `vento` |
| **Portas (1x)** | `porta_abrir` / `door_open`, `porta_fechar` / `door_close` |
| **Seta (1x)** | `seta` / `pisca` / `blinker` / `indicator` (e `_off` para o estalo de volta) |
| **Buzina (contínuo)** | `buzina`, `horn`, `air_horn`, `buzina_ar` |
| **Alarme de ré (contínuo)** | `reverse`, `alarme_re`, `bip_re`, `reverse_beep` |
| **Freio de mão (1x)** | `freio_de_mao`, `handbrake`, `stick_park_brake`, `stick_park_brake_off` |
| **Troca de marcha / Alívio (1x)** | `cambio`, `troca_marcha`, `gear_shift`, `alivio_freio`, `brake_release` |

#### Parâmetros alimentados automaticamente
| Parâmetro | Nomes aceitos no FMOD Studio | Valor enviado |
|---|---|---|
| **RPM** | `rpm`, `rotacao`, `engine_rpm`, `motor_rpm` | Rotação real (rpm) |
| **Carga** | `carga`, `load`, `engine_load` | `0.0` a `1.0` (escalado para a faixa do parâmetro) |
| **Acelerador / Freio / Retarder** | `acelerador`/`throttle`, `freio`/`brake`, `retarder` | `0.0` a `1.0` |
| **Velocidade / Marcha** | `velocidade`/`speed`/`kmh`, `marcha`/`gear` | Valor real (km/h ou marcha) |
| **Turbo / Pressão do ar** | `turbo`/`boost`, `ar`/`air`/`air_pressure`/`pressao_ar` | `0.0` a `1.0` |
| **Câmera interna / externa** | `interno`/`inside`, `externo`/`outside`/`cabin_out` | `1` ou `0` |
| **Play / Transmissão** | `play`/`tocar`, `trans_rpm`/`cardan_rpm`/`transmission_rpm` | Motor ligado (`1`/`0`) e rpm da saída do câmbio |

---

## 3. Validando no terminal e publicando no catálogo

Se quiser validar ou testar pelo terminal sem abrir o Blender ou o jogo, use o `extra.exe` (incluído no kit):

```bat
extra.exe validar "C:\ProtonBus\mods\buses\meu-onibus"
```

E para publicar seu ônibus no catálogo da comunidade para que outros jogadores instalem com 1 clique pelo **`PbsuLoader.exe`**:

1. Compacte a **pasta do pacote dentro da estrutura do jogo** em um `.zip` (por exemplo `mods/buses/meu-onibus/...`) ou publique num release do GitHub/link HTTPS.
2. Envie seu mod para o [catálogo da comunidade (`pbs-loader-catalogo`)](https://github.com/Sebola3461/pbs-loader-catalogo).
