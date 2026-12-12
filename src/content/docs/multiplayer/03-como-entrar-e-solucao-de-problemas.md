---
title: Como entrar e solução de problemas
description: "Fluxo completo do jogador nas telas do multiplayer (adicionar servidor, baixar conteúdo isolado, escolher ônibus e painel de jogadores) e solução dos erros mais comuns."
sidebar:
  order: 3
---

Esta página mostra como os jogadores se conectam ao seu servidor pelo jogo e como resolver rapidamente os problemas mais comuns de rede, conteúdo e identidade.

---

## Fluxo do jogador no Proton Bus

### 1. Instalar pelo `PbsuLoader.exe`

O **`PBSLoaderCommonMultiplayer`** já vem marcado como **obrigatório** no catálogo oficial do PBSLoader (junto com `PBSLoaderCommonUtils` e `PBSLoaderCommonInterface`). Basta abrir o `PbsuLoader.exe`, clicar em **Aplicar** e iniciar o jogo.

### 2. Abrir o menu Multiplayer e adicionar o servidor

No menu principal do jogo, clique em **Multiplayer**:

- Servidores abertos na mesma rede local aparecem automaticamente na lista.
- Para servidores na internet (VPS ou casa de um amigo), clique em **Adicionar** no rodapé da lista e digite `ip:porta` ou `dominio:porta` (se não informar porta, usa `7777`).

![Tela de servidores do multiplayer com o cartão de resumo e identidade](../../../assets/multiplayer/01-servidores.png)

![Modal para adicionar servidor por endereço com validação ao digitar](../../../assets/multiplayer/02-modal-adicionar.png)

- Informe **Seu nome** na coluna direita (até 24 caracteres).
- Se o servidor tiver senha, o campo **Senha** aparece automaticamente (a senha fica só na memória e nunca é salva em disco).
- Se o servidor veio da rede local, você pode salvá-lo com **Salvar favorito**.

### 3. Baixar conteúdo do servidor e escolher o ônibus

Ao avançar para **Ver conteúdo**, o jogo lê o catálogo assinado pelo servidor:

1. **Conteúdo do servidor:** o mapa do servidor é obrigatório. Se você já tiver os arquivos originais na sua pasta de mods, o multiplayer copia localmente sem precisar baixar tudo pela rede.
2. **Escolha o ônibus:** selecione o ônibus que vai dirigir (com prévia de imagem e contagem de pinturas), baixe/instale e avance para **Escolher linha** para entrar na partida.

![Tela de conteúdo do servidor destacando o mapa obrigatório](../../../assets/multiplayer/03-conteudo.png)

![Tela de escolha do ônibus com prévia de imagem](../../../assets/multiplayer/04-veiculo.png)

:::note[Seus mods originais ficam intactos]
Todo conteúdo baixado pelo multiplayer fica isolado em `UserData/PBSLoaderCommonMultiplayer/` — seus mods da pasta normal do jogo não são alterados nem apagados. Downloads acima de **100 MB** pedem confirmação mostrando o tamanho e o espaço livre em disco, e podem ser cancelados e retomados de onde pararam.
:::

### 4. Dentro da partida

- Aperte **`Ctrl + Alt + J`** para abrir o **Painel de Jogadores** (lista os jogadores conectados, distância, ônibus e nível de detalhe LOD ativo).
- No menu **Mods > PBSLoaderCommonMultiplayer**, você pode ajustar o limite de cache visual em disco (`CacheVisualMB`, padrão 5 GB) e o máximo de ônibus próximos em detalhe completo (`MaximoLod0`, padrão 6).

---

## Solução de problemas comuns

### O servidor aparece como "Sem resposta" na lista
- Confirme se o processo `mp-servidor` está rodando e sem erros no console.
- Verifique se a porta **UDP** (padrão `7777`) está liberada tanto no firewall do sistema operacional (`ufw` / Firewall do Windows) quanto no painel do provedor de VPS (Security Group / Regras de Entrada) ou no roteador (Port Forwarding).
- Confira se o jogador digitou a porta correta caso não esteja usando `7777`.

### O servidor responde na lista, mas falha ao carregar o catálogo ou baixar arquivos
- A consulta da lista usa **UDP**, mas o catálogo e os downloads usam **TCP** (na mesma porta `7777`) ou o endereço configurado em `conteudo.url_base`.
- Se não estiver usando CDN, libere a porta **TCP `7777`** no firewall/provedor.
- Se estiver usando `url_base`, abra `<url_base>/catalogo.json` no navegador para conferir se os arquivos estão públicos e acessíveis via HTTP/HTTPS.

### Os ônibus de outros jogadores aparecem apenas como blocos coloridos (hologramas)
- Isso significa que o catálogo do servidor foi gerado sem os pacotes visuais (`LOD0/LOD1/LOD2`), ou que o pacote ainda está baixando.
- No PC onde o jogo está instalado, execute a etapa de exportação visual (`--pbsloadercommonmultiplayer-exportar=...`) e depois rode `mp-servidor preparar` novamente — veja o Passo 3 em [Criar e subir um servidor multiplayer](../01-criar-servidor/).

### Aviso "A chave do servidor mudou"
- O servidor apresentou uma chave `identidade.key` diferente da que o jogador salvou no primeiro acesso.
- Se o dono do servidor confirmou que reinstalou a máquina ou trocou a chave propositalmente (e a impressão digital exibida bate com a que ele anunciou), clique em **Aceitar nova chave** nos detalhes do servidor. Caso contrário, não entre.

### Mensagem "Versão diferente"
- O cliente e o servidor estão em versões incompatíveis do protocolo. Peça ao jogador para atualizar pelo **`PbsuLoader.exe`** e confira se o `mp-servidor` está na mesma versão do release atual.

### Erro "You must install or update .NET to run this application" ao abrir o `mp-servidor`
- O pacote `mp-servidor` depende do **ASP.NET Core Runtime 8.0** (não basta o .NET Desktop Runtime comum). Instale o **ASP.NET Core Runtime 8.0** para o sistema e arquitetura corretos (Windows x64, Linux x64 ou Linux ARM64).
