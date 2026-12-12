---
title: VPS, CDN (url_base) e segurança
description: "Recursos recomendados de VPS, como tirar o peso dos downloads com Cloudflare R2 (url_base), funcionamento da identidade criptográfica TOFU, logs e licenças dos mods."
sidebar:
  order: 2
---

Depois de testar o servidor localmente, esta página reúne o que você precisa saber para colocá-lo em produção de forma barata, estável e segura.

---

## Recursos recomendados de VPS

O `mp-servidor` é leve porque não roda o Unity nem física — **não precisa de GPU** e consome cerca de 50–150 MB de RAM no processo.

| Porte do servidor | CPU | RAM | Disco (SSD) | Rede / Link |
|---|---|---|---|---|
| **Amigos / até 16 jogadores** | 1 vCPU | 512 MB – 1 GB | 20 GB | 50–100 Mbps |
| **Meta v1 (até 32 jogadores)** | 1–2 vCPU | 1 – 2 GB | 20–40 GB | 100+ Mbps |
| **Cheio (até 64 jogadores)** | 2 vCPU | 2 GB | 40–60 GB | 250 Mbps – 1 Gbps |

### O que considerar ao escolher o provedor

- **Latência (região):** para jogadores no Brasil, dê preferência a datacenters em **São Paulo** (~15–40 ms). VPS nos EUA ou Europa elevam o ping para 130–190 ms.
- **Suporte livre a UDP:** evite plataformas focadas apenas em HTTP/web (como Vercel, Render ou Railway). Qualquer VPS Linux padrão (Oracle Cloud, Magalu Cloud, Vultr, Hostinger, Linode, AWS Lightsail) libera UDP e TCP sem restrições.
- **Banda de partida (UDP):** no pior caso medido com **32 jogadores todos juntos no mesmo terminal** (dentro de 200 m entre si), o servidor reduz automaticamente a taxa próxima de 20 Hz para 10 Hz e consome cerca de **542 KB/s (~4,3 Mbps)** de upload. Com os ônibus espalhados pelo mapa, o consumo fica bem abaixo disso (~1–2 Mbps).
- **Banda de downloads (TCP HTTP):** o maior consumo de tráfego acontece quando vários jogadores novos baixam o mapa e os ônibus ao mesmo tempo. Usar uma CDN externa (abaixo) resolve isso completamente.

---

## Tirando o peso dos downloads com CDN (`url_base`)

Todos os blocos e manifestos gerados pelo `mp-servidor preparar` são endereçados pelo próprio **SHA-256** (arquivos imutáveis). Por isso você pode hospedar o conteúdo estático fora da VPS — por exemplo no **Cloudflare R2** (que oferece 10 GB gratuitos e **tráfego de saída gratuito**), Amazon S3, Nginx ou Caddy.

### Como configurar

1. Suba o conteúdo da sua `pasta_preparada` para o bucket ou servidor estático mantendo a estrutura:
   ```text
   <raiz-publica>/
     catalogo.json
     manifestos/
       ...
     blocos/
       ...
   ```
   **Não envie** `visual-bruto/`, `visual/`, `servidor.toml` nem `identidade.key`.
2. Adicione `url_base` na seção `[conteudo]` do `servidor.toml`:
   ```toml
   [conteudo]
   url_base = "https://cdn.exemplo.com/meu-servidor"
   ```
3. Rode `mp-servidor preparar` novamente (para gravar a URL no catálogo) e reinicie o servidor.

:::tip[Por que a CDN não precisa de confiança extra]
O cliente continua conferindo o **SHA-256 do catálogo** pela assinatura criptográfica enviada pelo servidor UDP, e valida o SHA-256 de cada manifesto e bloco baixado. Mesmo que a hospedagem de arquivos seja de terceiros, ninguém consegue adulterar um mapa ou ônibus sem que o jogo recuse o arquivo na hora.
:::

Com o `url_base` ativo, a sua VPS cuida apenas do UDP leve da partida — até uma VPS de entrada com **1–2 vCPU, 1 GB RAM e 20 GB SSD** aguenta 32 jogadores com folga.

---

## Identidade criptográfica (`identidade.key`) e TOFU

Sem precisar de domínio nem certificado TLS, o multiplayer protege os jogadores contra servidores falsos ou adulteração de catálogo na rede (como Wi-Fi pública):

1. Na primeira execução, o servidor gera um par de chaves **ECDSA NIST P-256** no arquivo `identidade.key` e imprime a impressão digital curta no console (`Identidade: xxxx-xxxx-xxxx-xxxx`).
2. Toda consulta da lista de servidores (`InfoResponse`) e toda entrada (`Challenge`) são assinadas com essa chave privada, cobrindo também o hash do catálogo (`CatalogSha256`).
3. No jogo, o cliente aplica **TOFU** (*Trust On First Use* — confiança no primeiro uso) e salva a impressão digital de cada `host:porta` em `UserData/PBSLoaderCommonMultiplayer/identidades.json`.

### Boas práticas obrigatórias

- **Faça backup de `identidade.key`** fora da VPS assim que subir o servidor pela primeira vez.
- **Nunca compartilhe `identidade.key`** nem a coloque dentro de `conteudo.pasta_preparada` (o servidor recusa iniciar nessa configuração).
- **Se `identidade.key` for apagada ou trocada**, todos os jogadores que já entraram no servidor verão um aviso vermelho de **"A chave do servidor mudou"** e precisarão confirmar manualmente a nova impressão digital (informe a nova impressão digital nos seus canais oficiais se uma troca planejada for necessária).
- Se o arquivo `identidade.key` estiver corrompido, o servidor recusa iniciar propositalmente em vez de gerar outra chave por cima silenciosamente.

---

## Logs, monitoramento e encerramento limpo

- **Logs de sessão:** gravados em `logs/sessao-AAAAMMDD.jsonl` (formato JSON Lines, apenas acréscimo, com endereços IP mascarados).
- **Resumo no console:** a cada minuto, o servidor imprime jogadores conectados, banda UDP de entrada/saída e estatísticas do servidor HTTP.
- **Proteção contra multidão:** quando há mais de **12 jogadores** dentro de um raio de 200 m entre si (por exemplo, num terminal lotado), o servidor reduz automaticamente o repasse próximo de 20 Hz para 10 Hz para conter picos de upload; o cliente interpola suavemente sem trancos.
- **Desligamento limpo:** pressione `Ctrl+C` (ou envie `SIGINT`/`SIGTERM` pelo `systemd`). O servidor avisa os jogadores conectados que está desligando e encerra o processo de forma ordenada.

---

## Licenças e responsabilidade pelos mods

O `mp-servidor` apenas empacota e entrega os mods de mapas e ônibus que **quem administra o servidor** escolheu configurar no `servidor.toml`. Os créditos e links informados nos mods aparecem ao jogador na tela de Conteúdo do Servidor, mas **a responsabilidade por respeitar as licenças e autorizações dos criadores ao redistribuir mods é inteiramente de quem monta e opera o servidor**.
