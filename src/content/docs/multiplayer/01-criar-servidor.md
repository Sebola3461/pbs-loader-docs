---
title: Criar e subir um servidor multiplayer
description: "Passo a passo completo para baixar o mp-servidor, soltar os mods em .zip nas pastas de mapa e ônibus, subir o servidor automático no Windows ou Linux e abrir portas."
sidebar:
  order: 1
---

O **Multiplayer do PBSLoader** (`PBSLoaderCommonMultiplayer`) usa arquitetura de **servidor dedicado** (`mp-servidor`): o processo do servidor não roda o Unity nem precisa de placa de vídeo — ele extrai os mods em `.zip`, gera automaticamente os pacotes visuais (**LOD0 / LOD1 / LOD2**) direto dos `.3ds`, cuida da autenticação, do relé UDP de posições/luzes/portas/passageiros e entrega os blocos por HTTP.

Você pode rodar o servidor no seu próprio PC (para jogar em rede local ou com amigos) ou em uma **VPS Linux ou Windows** 24/7.

---

## O que você precisa

| Item                               | Papel                                                                                                  | Onde conseguir                                                                                                  |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| **ASP.NET Core Runtime 8.0**       | Runtime necessário na máquina do servidor (Windows x64, Linux x64 ou Linux ARM64)                      | [dotnet.microsoft.com](https://dotnet.microsoft.com/download/dotnet/8.0)                                        |
| **Kit `mp-servidor`**              | Executável do servidor, `servidor.exemplo.toml` e `LEIA-ME.md`                                         | [`mp-servidor-0.6.2.zip` no release](https://github.com/Sebola3461/pbsu-loader/releases/tag/mp-servidor-v0.6.2) |
| **Kit `mp-servidor`**              | Executável do servidor, `servidor.exemplo.toml` e `LEIA-ME.md`                                         | [`mp-servidor-0.6.4.zip` no release](https://github.com/Sebola3461/pbsu-loader/releases/tag/mp-servidor-v0.6.4) |
| **Mods em `.zip` (mapa e ônibus)** | Arquivos `.zip` do mapa e dos ônibus clássicos (não precisa descompactar manualmente nem abrir o jogo) | Sua coleção de mods                                                                                             |

:::note[Ônibus suportados]
O servidor suporta **ônibus de mod clássico** (arquivos `.ini` com modelos `.3ds`). Ônibus com modelos criptografados (`.3ds.protonbus.c1`) não podem ser convertidos sem o jogo — para esses casos opcionais, veja a seção de exportação pelo jogo mais abaixo.
:::

---

## Passo 1 — Baixar e extrair o `mp-servidor`

1. Baixe o arquivo **`mp-servidor-0.6.2.zip`** na página do [release mp-servidor 0.6.2](https://github.com/Sebola3461/pbsu-loader/releases/tag/mp-servidor-v0.6.2).
1. Baixe o arquivo **`mp-servidor-0.6.4.zip`** na página do [release mp-servidor 0.6.4](https://github.com/Sebola3461/pbsu-loader/releases/tag/mp-servidor-v0.6.4).
1. Extraia para uma pasta dedicada (por exemplo `C:\ServidorPBSU` no Windows ou `/opt/pbsu-servidor` no Linux).
1. Copie `servidor.exemplo.toml` para **`servidor.toml`** e altere o nome do servidor (e a senha, se quiser) em `[servidor]`.

---

## Passo 2 — Soltar os mods em `.zip` nas pastas

Crie as pastas `mods/mapas` e `mods/onibus` dentro da pasta do servidor (ou rode o servidor uma vez para criá-las) e coloque os arquivos `.zip`:

- **`mods/mapas/`** — solte o `.zip` do **mapa** (funciona tanto se o `.map.txt` estiver na raiz do zip quanto dentro de uma pasta embrulho).
- **`mods/onibus/`** — solte quantos `.zip` de **ônibus clássicos** quiser.

Você **não precisa** preencher o nome do mapa nem listar cada `.ini` no `servidor.toml`! Com a configuração padrão (`auto_preparar = true`, `nome = ""`, `onibus = []`), o servidor descobre tudo sozinho.

```toml
[servidor]
nome = "Meu Servidor PBSU"
porta = 7777
max_jogadores = 32
max_por_ip = 4
# Deixe vazio para servidor aberto (sem senha).
senha = ""
identidade = "identidade.key"

[mapa]
# Vazio = detecta automaticamente o .map.txt encontrado em pasta_mapas (inclusive vindo de .zip).
nome = ""

[log]
pasta = "logs"

[conteudo]
# Basta soltar os mods em .zip (ou já extraídos) dentro destas pastas:
pasta_onibus = "mods/onibus"
pasta_mapas = "mods/mapas"
pasta_preparada = "conteudo"
# Vazio [] ou ["*"] = inclui automaticamente todos os ônibus válidos encontrados em pasta_onibus.
onibus = []
# true = extrai novos .zip, gera pacotes visuais (.3ds -> DXT/LOD) sem precisar do jogo e atualiza o catálogo sozinho.
auto_preparar = true
# Opcional: URL pública (CDN / R2 / Nginx) para tirar a banda de download da VPS.
# url_base = "https://cdn.exemplo.com/pbsu/conteudo"

[diretorio]
# true = aparece automaticamente na Lista Pública de Servidores dentro do jogo.
publico = false
# Opcional: domínio próprio (ex.: "jogar.meuservidor.com"). Vazio = usa o IP público detectado automaticamente.
endereco_publico = ""
url = "https://diretorio.pbs-loader.tech"
```

### Referência completa das chaves

| Seção / Chave                | Padrão                                | Descrição                                                                                                       |
| ---------------------------- | ------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `servidor.nome`              | `"Servidor PBSU"`                     | Nome exibido na Lista de Servidores do jogo.                                                                    |
| `servidor.porta`             | `7777`                                | Porta usada **tanto em UDP quanto em TCP** (`1024` a `65535`).                                                  |
| `servidor.max_jogadores`     | `32`                                  | Limite de jogadores simultâneos (`1` a `64`; v1 mira 32).                                                       |
| `servidor.max_por_ip`        | `4`                                   | Limite de conexões simultâneas vindas do mesmo IP (`1` a `64`).                                                 |
| `servidor.senha`             | `""`                                  | Senha opcional (até 128 caracteres). Vazio = servidor aberto.                                                   |
| `servidor.identidade`        | `"identidade.key"`                    | Caminho da chave privada ECDSA P-256. **Nunca** coloque dentro de `pasta_preparada`.                            |
| `mapa.nome`                  | `""`                                  | Nome do mapa (sem `.map.txt`). Pode ficar vazio quando `auto_preparar = true` e houver 1 mapa em `pasta_mapas`. |
| `log.pasta`                  | `"logs"`                              | Diretório onde os logs `sessao-AAAAMMDD.jsonl` são gravados.                                                    |
| `conteudo.pasta_onibus`      | `""`                                  | Pasta onde ficam os `.zip` (ou pastas extraídas) dos mods de ônibus.                                            |
| `conteudo.pasta_mapas`       | `""`                                  | Pasta onde fica o `.zip` (ou pasta extraída) do mod de mapa.                                                    |
| `conteudo.pasta_preparada`   | `"conteudo"`                          | Pasta de saída com `catalogo.json`, `manifestos/` e `blocos/`.                                                  |
| `conteudo.onibus`            | `[]`                                  | Lista dos `.ini` permitidos, ou `[]` / `["*"]` para detectar todos automaticamente.                             |
| `conteudo.auto_preparar`     | `false` _(no exemplo: `true`)_        | Quando `true`, extrai `.zip`, gera pacotes visuais sem o jogo na subida e monitora novos `.zip` a cada 10 s.    |
| `conteudo.url_base`          | _(vazio)_                             | Endereço `http://` ou `https://` de CDN/servidor estático externo (sem `?consulta` nem `#fragmento`).           |
| `trafego.habilitado`         | `true`                                | Ativa o tráfego AI leve simulado pelo servidor nos trilhos do mapa (4 Hz por raio).                             |
| `trafego.max_veiculos`       | `40`                                  | Limite global de veículos AI ativos simultaneamente (`0` a `120`).                                              |
| `trafego.raio_metros`        | `220`                                 | Raio de spawn e visibilidade do tráfego AI ao redor dos jogadores (`80` a `400` m).                             |
| `trafego.max_por_jogador`    | `24`                                  | Máximo de veículos AI enviados por jogador por atualização (`1` a `48`).                                        |
| `diretorio.publico`          | `false`                               | Quando `true`, anuncia o servidor na **Lista Pública** dentro do jogo (heartbeat assinado a cada 45 s).         |
| `diretorio.endereco_publico` | `""`                                  | Domínio ou IP público opcional a anunciar (sem porta). Vazio = usa o IP público detectado pelo diretório.       |
| `diretorio.url`              | `"https://diretorio.pbs-loader.tech"` | Endereço HTTP/HTTPS do serviço de diretório público.                                                            |

:::caution[Nunca compartilhe `servidor.toml` nem `identidade.key`]
O `servidor.toml` pode conter a senha do servidor e `identidade.key` é a chave criptográfica que prova a identidade do seu servidor para os jogadores. Guarde backup de ambos fora da máquina, mas nunca publique ou coloque dentro de `pasta_preparada`.
:::

---

## Passo 3 — Subir o servidor

### No Windows

```powershell
.\mp-servidor.exe servir
```

### No Linux (VPS)

1. Instale o **ASP.NET Core Runtime 8.0** (exemplo no Ubuntu 22.04/24.04):
   ```bash
   sudo apt update
   sudo apt install -y aspnetcore-runtime-8.0
   ```
2. Na pasta do servidor, execute com `dotnet` (o `mp-servidor.dll` é multiplataforma e funciona tanto em `linux-x64` quanto em `linux-arm64`):
   ```bash
   dotnet mp-servidor.dll servir
   ```

O que acontece automaticamente na subida:

1. Os `.zip` novos em `mods/mapas` e `mods/onibus` são extraídos (zips já importados são pulados via `.zips-importados.json`).
2. Cada ônibus clássico `.3ds` tem suas malhas, texturas DXT1/DXT5 e luzes convertidas **sem precisar do jogo** e compactadas nos três níveis **LOD0, LOD1 e LOD2**.
3. O catálogo (`conteudo/catalogo.json`), os manifestos e os blocos Brotli são gravados e servidos por HTTP.
4. Na primeira subida, o console gera `identidade.key` e exibe a impressão digital curta do servidor (ex.: `Identidade: 18c4-03f3-d979-c678`).

:::tip[Adicionar novos ônibus sem derrubar o servidor]
Com `auto_preparar = true`, basta jogar um novo `.zip` de ônibus dentro de `mods/onibus/` com o servidor rodando: em até **10 segundos** ele extrai, gera os LODs e atualiza o catálogo em tempo real!
:::

### Rodar 24/7 no Linux com `systemd`

Para que o servidor inicie automaticamente com a VPS e reinicie sozinho em caso de queda, crie `/etc/systemd/system/pbsu-mp.service`:

```ini
[Unit]
Description=Servidor Multiplayer PBSLoader
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=pbsu
WorkingDirectory=/opt/pbsu-servidor
ExecStart=/usr/bin/dotnet /opt/pbsu-servidor/mp-servidor.dll servir
Restart=on-failure
RestartSec=5
KillSignal=SIGINT
TimeoutStopSec=15

[Install]
WantedBy=multi-user.target
```

Ative e inicie o serviço:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now pbsu-mp
sudo journalctl -u pbsu-mp -f
```

---

## Modo avançado: preparar manualmente e ônibus protegidos (`.c1`)

- Se preferir preparar o conteúdo antes de subir (ou montar os blocos para subir para uma CDN), rode:
  ```powershell
  .\mp-servidor.exe preparar
  ```
- Se algum mod de ônibus usar modelo criptografado (`.3ds.protonbus.c1`), o console avisará que ele não pôde ser convertido automaticamente. Para incluir o visual desse mod específico, você ainda pode exportá-lo no seu PC com o jogo instalado:
  ```powershell
  & ".\Proton Bus Simulator.exe" `
    --pbsloadercommonmultiplayer-exportar="C:\ServidorPBSU\conteudo" `
    --pbsloadercommoninterface-partida `
    --pbsloadercommoninterface-mapa=GraficosLab
  ```
  Depois rode `.\mp-servidor.exe preparar` novamente para gerar os LODs dele.

---

## Passo 4 — Liberar portas (UDP e TCP)

O servidor usa **o mesmo número de porta** (padrão **`7777`**) nos dois protocolos:

- **UDP `7777`:** consultas da Lista de Servidores, descoberta na rede local (broadcast), handshake de entrada e relé de posições/luzes/passageiros em partida.
- **TCP `7777`:** servidor HTTP embutido (Kestrel, somente leitura) que entrega `catalogo.json`, `manifestos/` e `blocos/`.

### Exemplo no Linux (`ufw`)

```bash
sudo ufw allow 7777/udp
sudo ufw allow 7777/tcp
```

_(Se a sua VPS estiver na Oracle Cloud, AWS, Magalu Cloud ou similar, lembre-se de liberar **UDP 7777** e **TCP 7777** também nas **Regras de Entrada / Security Group** do painel do provedor!)_

### Exemplo no Windows (PowerShell como Administrador)

```powershell
New-NetFirewallRule -DisplayName "PBSU Multiplayer UDP" -Direction Inbound -Protocol UDP -LocalPort 7777 -Action Allow
New-NetFirewallRule -DisplayName "PBSU Multiplayer TCP" -Direction Inbound -Protocol TCP -LocalPort 7777 -Action Allow
```

Se você estiver hospedando de casa, configure também o **redirecionamento de portas (Port Forwarding)** no roteador apontando **UDP 7777** e **TCP 7777** para o IP local da máquina do servidor.
