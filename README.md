<p align="center"><img src="docs/imagens/principal.png" alt="SocksRoute" width="760"></p>

# SocksRoute

**Escolha qual servidor usar para cada programa, domínio ou rede no Windows.**
Cadastre seus servidores SOCKS5, SSH ou HTTP, escolha os destinos e ative o roteamento. O restante do tráfego continua pela conexão normal.

[**Baixar v3.1.23 para Windows x64**](https://github.com/Dorflex-DD/SocksRoute-atualizacoes/releases/download/v3.1.23/SocksRoute_v3.1.23_executavel_sem-runtime.zip) · [Novidades](#novidades-da-v3123) · [English](#socksroute-english)

> ⚠️ **Aviso:** aos finais de semana (sábado e domingo) o acesso aos canais de atualização pode ficar fechado.

## O que ele faz

| | |
|---|---|
| **Regras por destino** | Domínios, `*.domínios`, IPs e redes inteiras, cada um pela saída escolhida. Vale a primeira regra que combina. |
| **Vários servidores** | SOCKS5, SSH e HTTP, mais as saídas locais da máquina. Modo Automático (pelas regras) ou um servidor só. |
| **Por programa** | Um servidor pode valer só para os programas que você indicar. |
| **TCP e UDP** | Com opção de bloquear QUIC para que o navegador use o caminho certo. |
| **DNS** | Resolvido pelo servidor, pelo computador ou com nomes fixos, como no arquivo hosts. |
| **Conexões ao vivo** | Veja o que está passando agora, por onde saiu e o que falhou, com registro. |
| **Testar destino** | Digite um domínio ou IP e veja por onde ele sairia com as regras de agora. |
| **Menu ao lado do relógio** | Liga, desliga e troca de servidor sem abrir a janela; a cor na frente do servidor mostra o estado. |
| **Credenciais protegidas** | Usuário e senha guardados uma vez, protegidos, e escolhidos nos servidores. |
| **Backup** | Importa e exporta servidores, credenciais e regras, com ou sem as senhas. |
| **Do seu jeito** | Tema claro, escuro ou igual ao Windows, cores de destaque, português e inglês. |
| **Atualização em um clique** | O app procura versões novas em segundo plano. Você escolhe quando instalar. |

## Telas

### Servidores
Todos os servidores numa lista: escolha qual usar, ligue ou desligue, e mude a ordem arrastando ou digitando o número.

<p align="center"><img src="docs/imagens/servidores.png" alt="Servidores" width="640"></p>

### Regras
Cada destino com a sua saída. Cole várias de uma vez, com prévia antes de gravar.

<p align="center"><img src="docs/imagens/regras.png" alt="Regras" width="600"> <img src="docs/imagens/colar-regras.png" alt="Colar regras" width="480"></p>

### Conexões ao vivo

<p align="center"><img src="docs/imagens/conexoes.png" alt="Conexões" width="620"></p>

### Menu ao lado do relógio

<p align="center"><img src="docs/imagens/menu-relogio.png" alt="Menu ao lado do relógio" width="460"></p>

### Editar servidor, testar destino e aparência

<p align="center"><img src="docs/imagens/editar-servidor.png" alt="Editar servidor" width="360"> <img src="docs/imagens/testar-destino.png" alt="Testar destino" width="300"></p>
<p align="center"><img src="docs/imagens/configuracoes.png" alt="Configurações" width="460"></p>

*As telas usam dados fictícios.*

## Novidades da v3.1.23

- A busca por novas versões roda em segundo plano. Em **Configurações → Atualizações**, clique em **Verificar atualização**. Se houver uma versão nova, clique uma vez em **Baixar e instalar**.
- Ao reabrir, o SocksRoute confere a versão do serviço desta instalação. Se o serviço ainda estiver na versão anterior, o app pede que ele reinicie.
- Quem está na v3.1.22 ou em uma versão anterior ainda pode ver a confirmação antiga ao instalar esta versão.

## Baixar

- [SocksRoute v3.1.23 — portátil (.zip)](https://github.com/Dorflex-DD/SocksRoute-atualizacoes/releases/download/v3.1.23/SocksRoute_v3.1.23_executavel_sem-runtime.zip)

Extraia o ZIP em uma pasta vazia e abra `socksroute.exe`. Se já usa o app, prefira atualizar por **Configurações → Atualizações**.

**Precisa estar instalado:** [.NET 11 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/11.0) · Windows 10 ou 11, 64 bits.

**Arquivos da v3.1.23** · [GitHub](https://github.com/Dorflex-DD/SocksRoute-releases/releases/tag/v3.1.23) · [GitLab](https://gitlab.com/fabioffg/SocksRoute/-/releases/v3.1.23) · [SHA-256](https://github.com/Dorflex-DD/SocksRoute-atualizacoes/releases/download/v3.1.23/SHA256.txt) · [Assinatura](https://github.com/Dorflex-DD/SocksRoute-atualizacoes/releases/download/v3.1.23/SHA256.txt.sig) · [Histórico](https://github.com/Dorflex-DD/SocksRoute-atualizacoes/releases/download/v3.1.23/CHANGELOG.txt)

## Licença

**Uso gratuito, somente com autorização por escrito do autor.**
O pedido de autorização é feito por e-mail, como descrito nos Termos de Uso que acompanham o app.
Empresas e órgãos precisam de autorização própria. Não pode modificar, copiar para outras pessoas nem vender.
O uso sem autorização sujeita o infrator às sanções das Leis 9.609/98 e 9.610/98, incluindo multa e indenização.
Os Termos de Uso completos e as licenças das bibliotecas de terceiros vão dentro do zip.

---

<a name="english"></a>
# SocksRoute (English)

**Choose which server each Windows app, domain or network uses.**
SocksRoute is a routing client for Windows: add your SOCKS5, SSH or HTTP servers, choose which destinations use each server and enable routing. Other traffic stays on your usual connection.

> ⚠️ **Notice:** Update channels may be closed on weekends.

## Features

- **Rules by destination** — domains, `*.domains`, IPs and whole networks, each through the chosen exit; the first matching rule wins.
- **Several servers** — SOCKS5, SSH and HTTP, plus the machine's local exits; Automatic mode (by rules) or a single server.
- **Per program** — a server can apply only to the programs you name.
- **TCP and UDP** — with an option to block QUIC.
- **DNS** — resolved by the server, by the computer, or with fixed names as in the hosts file.
- **Live connections** — what is going through now, where it went out and what failed, with a log.
- **Test destination** — type a domain or IP and see where it would go out with the current rules.
- **Tray menu** — turn on or off and switch server without opening the window; a colored dot shows each server's state.
- **Protected credentials**, **backup** (import/export, with or without passwords), light/dark themes, accent colors, Portuguese and English, and **one-click updates**.

The screenshots above are in Portuguese and use fictitious data; the app also runs in English.

**New in 3.1.23** — SocksRoute checks for updates in the background. Check for updates under **Settings → Updates**. When a new version is available, click **Download and install** once. After restarting, SocksRoute checks its service version and requests a restart if the service is still running the older version. When upgrading from v3.1.22 or earlier, you may still see the previous confirmation prompt.

## Download

- [SocksRoute v3.1.23 — portable (.zip)](https://github.com/Dorflex-DD/SocksRoute-atualizacoes/releases/download/v3.1.23/SocksRoute_v3.1.23_executavel_sem-runtime.zip)

Extract the ZIP into an empty folder and open `socksroute.exe`.

**Required:** [.NET 11 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/11.0) · Windows 10 or 11, 64-bit.

**Release files** · [GitHub](https://github.com/Dorflex-DD/SocksRoute-releases/releases/tag/v3.1.23) · [GitLab](https://gitlab.com/fabioffg/SocksRoute/-/releases/v3.1.23) · [SHA-256](https://github.com/Dorflex-DD/SocksRoute-atualizacoes/releases/download/v3.1.23/SHA256.txt) · [Signature](https://github.com/Dorflex-DD/SocksRoute-atualizacoes/releases/download/v3.1.23/SHA256.txt.sig)

## License

**Free to use, only with written authorization from the author.** Request it by e-mail, as described in the Terms of Use shipped with the app. You may not modify, redistribute or sell it.

© 2024-2026 Fabio Fernando Giacomelli. Todos os direitos reservados.
