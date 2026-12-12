---
title: Criar e subir um servidor multiplayer
description: "Passo a passo completo para baixar o mp-servidor, configurar o servidor.toml, preparar mapa e ônibus (LOD0/LOD1/LOD2), abrir portas e subir o servidor no Windows ou Linux."
sidebar:
  order: 1
---

O **Multiplayer do PBSLoader** (`PBSLoaderCommonMultiplayer`) usa arquitetura de **servidor dedicado** (`mp-servidor`): o processo do servidor não roda o Unity nem precisa de placa de vídeo — ele cuida da autenticação, do relé UDP de posições/luzes/passageiros e da entrega estática (HTTP) dos blocos do mapa e dos ônibus.

Você pode rodar o servidor no seu próprio PC (para jogar em rede local ou com amigos) ou em uma **VPS Linux ou Windows** 24/7.

---

## O que você precisa

| Item | Papel | Onde conseguir |
|---|---|---|
| **ASP.NET Core Runtime 8.0** | Runtime necessário na máquina do servidor (Windows x64, Linux x64 ou Linux ARM64) | [dotnet.microsoft.com](https://dotnet.microsoft.com/download/dotnet/8.0) |
| **Kit `mp-servidor`** | Executável do servidor, `servidor.exemplo.toml` e `LEIA-ME.md` | [`mp-servidor-0.1.0.zip` no release](https://github.com/Sebola3461/pbsu-loader/releases/tag/pbsloadercommonmultiplayer-v0.1.0) |
| **Mods originais (mapa e ônibus)** | Pasta do mapa e mods clássicos de ônibus que o servidor vai oferecer | Sua pasta de mods do jogo |
| **Proton Bus Simulator + PBSLoader** | Necessário **apenas no seu PC** para exportar os pacotes visuais dos ônibus (a VPS não precisa do jogo) | [Releases do pbsu-loader](https://github.com/Sebola3461/pbsu-loader/releases) |

:::note[Ônibus suportados na v1]
A versão `0.1.0` oferece suporte a **ônibus de mod clássico** (arquivos `.ini` na pasta `buses/`). Ônibus da Fase Extra ficam para versões futuras.
:::

---

## Passo 1 — Baixar e extrair o `mp-servidor`

1. Baixe o arquivo **`mp-servidor-0.1.0.zip`** na página do [release PBSLoaderCommonMultiplayer 0.1.0](https://github.com/Sebola3461/pbsu-loader/releases/tag/pbsloadercommonmultiplayer-v0.1.0).
2. Extraia para uma pasta dedicada (por exemplo `C:\ServidorPBSU` no Windows ou `/opt/pbsu-servidor` no Linux).
3. Copie `servidor.exemplo.toml` para **`servidor.toml`**.

---

## Passo 2 — Configurar o `servidor.toml`

Edite o `servidor.toml` com o nome do servidor, porta, mapa e a lista de ônibus permitidos:

```toml
[servidor]
nome = "Meu Servidor PBSU"
porta = 7777
max_jogadores = 32
max_por_ip = 4
# Deixe vazio para servidor aberto (sem senha).
senha = ""
# Chave privada ECDSA P-256 gerada automaticamente na primeira subida.
# Guarde backup deste arquivo; nunca o coloque dentro de conteudo.pasta_preparada.
identidade = "identidade.key"

[mapa]
# Nome exato da pasta do mapa dentro de conteudo.pasta_mapas.
nome = "GraficosLab"

[log]
# Pasta dos logs de sessão em JSONL (sessao-AAAAMMDD.jsonl).
pasta = "logs"

[conteudo]
# Pastas de onde "mp-servidor preparar" lê os mods originais (somente leitura).
pasta_onibus = "C:/ModsPBSU/buses"
pasta_mapas = "C:/ModsPBSU/maps"
# Pasta de saída com catalogo.json, manifestos/ e blocos/ (servida por HTTP).
pasta_preparada = "conteudo"
# Lista de arquivos .ini de ônibus clássicos permitidos no servidor.
onibus = [
    "MeuOnibus.ini",
]
# Opcional: URL pública (CDN / R2 / Nginx) para tirar a banda de download da VPS.
# url_base = "https://cdn.exemplo.com/pbsu/conteudo"
```

### Referência completa das chaves

| Seção / Chave | Padrão | Descrição |
|---|---|---|
| `servidor.nome` | `"Servidor PBSU"` | Nome exibido na Lista de Servidores do jogo. |
| `servidor.porta` | `7777` | Porta usada **tanto em UDP quanto em TCP** (`1024` a `65535`). |
| `servidor.max_jogadores` | `32` | Limite de jogadores simultâneos (`1` a `64`; v1 mira 32). |
| `servidor.max_por_ip` | `4` | Limite de conexões simultâneas vindas do mesmo IP (`1` a `64`). |
| `servidor.senha` | `""` | Senha opcional (até 128 caracteres). Vazio = servidor aberto. |
| `servidor.identidade` | `"identidade.key"` | Caminho da chave privada ECDSA P-256. **Nunca** coloque dentro de `pasta_preparada`. |
| `mapa.nome` | *(obrigatório)* | Nome exato da pasta do mapa dentro de `conteudo.pasta_mapas`. |
| `log.pasta` | `"logs"` | Diretório onde os logs `sessao-AAAAMMDD.jsonl` são gravados. |
| `conteudo.pasta_onibus` | `""` | Pasta de origem com os mods de ônibus (somente leitura durante `preparar`). |
| `conteudo.pasta_mapas` | `""` | Pasta de origem com os mods de mapas (somente leitura durante `preparar`). |
| `conteudo.pasta_preparada` | `"conteudo"` | Pasta de saída com `catalogo.json`, `manifestos/` e `blocos/`. |
| `conteudo.onibus` | `[]` | Lista dos arquivos `.ini` dos ônibus permitidos no servidor. |
| `conteudo.url_base` | *(vazio)* | Endereço `http://` ou `https://` de CDN/servidor estático externo (sem `?consulta` nem `#fragmento`). |

:::caution[Nunca compartilhe `servidor.toml` nem `identidade.key`]
O `servidor.toml` pode conter a senha do servidor e `identidade.key` é a chave criptográfica que prova a identidade do seu servidor para os jogadores. Guarde backup de ambos fora da máquina, mas nunca publique ou coloque dentro de `pasta_preparada`.
:::

---

## Passo 3 — Preparar conteúdo e exportar o visual dos ônibus

Os ônibus remotos que aparecem no mapa usam pacotes otimizados de visualização (**LOD2 / LOD1 / LOD0**) para manter o jogo leve mesmo com dezenas de jogadores. A preparação acontece em **3 etapas rápidas** (sempre no seu PC com o jogo instalado):

### 3.1. Primeira preparação (catálogo inicial e blocos)

Na pasta do servidor:

```powershell
.\mp-servidor.exe preparar
```

O comando lê o mapa e os ônibus listados em `servidor.toml`, compacta os arquivos em blocos Brotli endereçados por SHA-256 e grava `catalogo.json`, `manifestos/` e `blocos/` dentro de `conteudo/` (`pasta_preparada`).

### 3.2. Exportar pacotes visuais dos ônibus pelo jogo

Na pasta onde está instalado o **Proton Bus Simulator** (com o PBSLoader + `PBSLoaderCommonMultiplayer` instalados):

```powershell
& ".\Proton Bus Simulator.exe" `
  --pbsloadercommonmultiplayer-exportar="C:\ServidorPBSU\conteudo" `
  --pbsloadercommoninterface-partida `
  --pbsloadercommoninterface-mapa=GraficosLab
```

Troque `C:\ServidorPBSU\conteudo` pelo caminho completo da sua `pasta_preparada` e `GraficosLab` por um mapa leve instalado no seu jogo (ele serve apenas para carregar a cena de exportação).

O jogo vai carregar automaticamente cada ônibus da lista, extrair malhas, texturas DXT e luzes para `conteudo/visual-bruto/`, gravar o relatório em `UserData/PBSLoaderCommonMultiplayer/exportacao.txt` e **fechar sozinho** ao terminar.

### 3.3. Segunda preparação (gerar LOD0, LOD1 e LOD2)

De volta à pasta do servidor, rode `preparar` novamente:

```powershell
.\mp-servidor.exe preparar
```

Agora o servidor lê `visual-bruto/`, gera os níveis progressivos **LOD0**, **LOD1** e **LOD2** (simplificando malhas e reduzindo texturas do LOD2 para ~1,3 MB por ônibus) e inclui os pacotes visuais no `catalogo.json`.

:::tip[Quando você for subir para uma VPS Linux]
Você **não precisa** instalar o jogo nem copiar os mods originais (`pasta_onibus`/`pasta_mapas`) nem `visual-bruto/` para a VPS!

Envie para a VPS apenas:
- Os binários do `mp-servidor`
- `servidor.toml` (e `identidade.key`, se já existir)
- `conteudo/catalogo.json`, `conteudo/manifestos/` e `conteudo/blocos/` (ou suba esses três para uma CDN — veja [VPS, CDN e segurança](../02-vps-cdn-e-seguranca/))
:::

---

## Passo 4 — Subir o servidor

### No Windows

```powershell
.\mp-servidor.exe servir
```

*(Você também pode especificar outro arquivo de configuração com `--config outro.toml` tanto em `preparar` quanto em `servir`.)*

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

Na primeira subida, o console gera `identidade.key` e exibe a impressão digital curta do servidor (ex.: `Identidade: 18c4-03f3-d979-c678`).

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

## Passo 5 — Liberar portas (UDP e TCP)

O servidor usa **o mesmo número de porta** (padrão **`7777`**) nos dois protocolos:

- **UDP `7777`:** consultas da Lista de Servidores, descoberta na rede local (broadcast), handshake de entrada e relé de posições/luzes/passageiros em partida.
- **TCP `7777`:** servidor HTTP embutido (Kestrel, somente leitura) que entrega `catalogo.json`, `manifestos/` e `blocos/`.

### Exemplo no Linux (`ufw`)

```bash
sudo ufw allow 7777/udp
sudo ufw allow 7777/tcp
```

*(Se a sua VPS estiver na Oracle Cloud, AWS, Magalu Cloud ou similar, lembre-se de liberar **UDP 7777** e **TCP 7777** também nas **Regras de Entrada / Security Group** do painel do provedor!)*

### Exemplo no Windows (PowerShell como Administrador)

```powershell
New-NetFirewallRule -DisplayName "PBSU Multiplayer UDP" -Direction Inbound -Protocol UDP -LocalPort 7777 -Action Allow
New-NetFirewallRule -DisplayName "PBSU Multiplayer TCP" -Direction Inbound -Protocol TCP -LocalPort 7777 -Action Allow
```

Se você estiver hospedando de casa, configure também o **redirecionamento de portas (Port Forwarding)** no roteador apontando **UDP 7777** e **TCP 7777** para o IP local da máquina do servidor.
