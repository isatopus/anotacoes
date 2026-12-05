# IT

### 1\. Conceitos Iniciais e Definições

Uma rede é um conjunto de dispositivos (nós) conectados por links de comunicação para **compartilhar recursos** (dados, impressoras, internet).

- **Processamento Centralizado:** Antigamente, via *Mainframes*.
- **Processamento Distribuído:** Modelo atual, processamento dividido entre várias máquinas.

### 2\. Tipos de Conexão e Transmissão

Esta parte é **essencial** para entender como os dados fluem.

### Tipos de Enlace (Conexão)

- **Ponto-a-Ponto:** Link dedicado entre **dois** dispositivos.
- **Ponto-Multiponto:** Link compartilhado entre **dois ou mais** dispositivos (ex: Wi-Fi).

### Direções de Transmissão (Sentido) 🔥 *Alto Potencial de Cobrança*

1. **Simplex:** Unidirecional. Apenas um envia, o outro só recebe (Ex: TV, Rádio).
2. **Half-Duplex:** Bidirecional, mas **não simultâneo**. Um fala, depois o outro fala (Ex: Walkie-Talkie).
3. **Full-Duplex:** Bidirecional e **simultâneo**. Ambos falam e ouvem ao mesmo tempo (Ex: Telefone, Redes com Switches modernos).

### Modos de Transmissão (Destinatários)

- **Unicast:** 1 para 1 (Mensagem direta).
- **Multicast:** 1 para um Grupo (Lista de transmissão).
- **Broadcast:** 1 para Todos (Difusão geral na rede). ⸻

### 3\. Classificação das Redes (Abrangência Geográfica) 🔥

As bancas adoram confundir as siglas. Memorize as distâncias aproximadas.

| Sigla                            | Nome                             | Abrangência                      | Exemplo                          |
| -------------------------------- | -------------------------------- | -------------------------------- | -------------------------------- |
| PAN                              | Personal Area Network            | Metros (Pessoal)                 | Bluetooth, fone sem fio.         |
| LAN                              | Local Area Network               | Metros a Km (Local)              | Casa, escritório, prédio.        |
| MAN                              | Metropolitan Area Network        | Dezenas de Km (Cidade)           | Matriz e filial na mesma cidade. |
| WAN                              | Wide Area Network                | Países/Continentes               | Internet.                        |
| BAN                              | Body Area Network                | Corporal                         | Marca-passo, Smartwatch.         |

> **Nota:** Quando sem fio, adiciona-se o "W" na frente (WLAN, WPAN, etc.).

⸻

### 4\. Arquitetura de Rede (Papéis)

- **Ponto-a-Ponto (Peer-to-Peer / P2P):** Sem hierarquia. Todos são clientes e servidores. Baixo custo, baixa segurança, difícil gerenciamento em larga escala. (Ex: Torrent, redes domésticas simples).
- **Cliente/Servidor:** Hierárquico. Máquina dedicada (Servidor) fornece recursos para as outras (Clientes). Maior segurança, desempenho e escalabilidade. ⸻

### 5\. Topologias de Rede (Layout) 🔥

Refere-se ao desenho da rede (Física) ou como os dados trafegam (Lógica).

- **Barramento (Bus):** Um único cabo central (*backbone*) compartilhado. - *Problema:* Se o cabo quebrar, a rede para. Alta colisão de dados. Desuso.

- **Anel (Ring):** Conexão ponto-a-ponto com vizinhos, sentido único. - *Uso:* Token Ring (Token circula para evitar colisão). Se um nó falha, pode derrubar a rede (dependendo da configuração).

- **Estrela (Star):** **Mais cobrada**. Todos conectados a um **nó central** (Switch ou Hub). - *Vantagem:* Se um cabo quebrar, só aquele PC cai. Fácil adicionar novos PCs.
    - *Ponto único de falha:* Se o nó central queimar, a rede para.

- **Malha (Mesh):**- *Full Mesh:* Todos conectados a todos. Tolerância a falhas máxima, custo altíssimo.
    - *Partial Mesh:* Algumas conexões redundantes. ⸻

### 6\. Meios de Transmissão

- **Guiados (Cabos):**- **Coaxial:** Cobre com malha isolante. Resistente a ruído, mas rígido. (Uso: TV a cabo).
    - **Par Trançado (UTP/STP):** O mais comum (Cabo azul RJ-45). Fios trançados para anular interferência. Categorias definem velocidade (Cat5e, Cat6).
    - **Fibra Óptica:** Transmite **luz**. Imune a interferência eletromagnética, longas distâncias, altíssima velocidade. - *Monomodo:* 1 feixe de luz, maior distância, mais cara (WANs).
        - *Multimodo:* Vários feixes, menor distância, mais barata (LANs).

- **Não Guiados (Sem fio):** Rádio, Infravermelho, Micro-ondas. ⸻

### 7\. Equipamentos de Rede 🔥

Diferenciação fundamental para provas.

1. **Placa de Rede (NIC):** Interface hardware. Possui o **Endereço MAC** (físico, único e imutável).
2. **Hub (Concentrador):** Dispositivo "Burro". Recebe dados e envia para **todos** (Broadcast). Gera colisões (Half-Duplex). Topologia física estrela, lógica barramento.
3. **Switch (Comutador):** Dispositivo "Inteligente". Envia dados apenas para o **destinatário** (aprende o MAC). Evita colisões (Full-Duplex).
4. **Roteador (Router):** Interliga redes diferentes (ex: LAN com Internet). Escolhe a **melhor rota** (Caminho lógico/IP).
5. **Modem:** Modula/Demodula sinal (Digital <-> Analógico).
6. **Ponte (Bridge):** Segmenta redes locais para diminuir tráfego. O Switch é uma "ponte multiportas". ⸻

### 8\. Padrões IEEE 802

O IEEE define os padrões de rede. Memorize os números:

- **IEEE 802.3:** **Ethernet** (Rede cabeada). Usa CSMA/CD para detectar colisões.
- **IEEE 802.11:** **Wi-Fi** (Rede sem fio). Usa CSMA/CA para evitar colisões. - *Evolução:* 802\.11b, a, g, n, ac, ax (Wi-Fi 6). Frequências 2.4GHz (maior alcance, interferência) e 5GHz (maior velocidade, menor alcance).

- **IEEE 802.15:** **Bluetooth** (WPAN). Curta distância, baixo consumo.
- **IEEE 802.16:** **WiMAX** (WMAN). Banda larga sem fio de longa distância. ⸻

### 9\. Internet: Funcionamento e Serviços

A Internet é uma rede de redes baseada na pilha de protocolos **TCP/IP**.

- **Comutação de Pacotes:** Os dados são quebrados em "pacotes" que podem seguir caminhos diferentes e são remontados no destino. É mais eficiente que a antiga *comutação de circuitos* (telefonia fixa) que ocupava a linha.
- **Diferença Web vs. Internet:**- **Internet:** A infraestrutura física e lógica global.
    - **Web (WWW):** Um serviço que roda sobre a internet (páginas, HTTP/HTTPS).

### Gerações da Web

- **Web 1.0:** Estática, apenas leitura (usuário passivo).
- **Web 2.0:** Interativa, redes sociais, conteúdo gerado pelo usuário (Blogs, Youtube).
- **Web 3.0:** Semântica, máquinas entendem o conteúdo, personalização inteligente.

### Níveis da Web

1. **Surface Web:** Indexada por buscadores (Google, Bing). Acesso livre. (\~4%).
2. **Deep Web:** Não indexada. Exige login/senha ou link específico (Bancos, Intranets, e-mails). Legítima.
3. **Dark Web:** Parte da Deep Web focada em anonimato. Requer softwares específicos (Tor). Associada a atividades ilícitas, mas também privacidade extrema. ⸻

### 10\. Tecnologias de Acesso

- **Dial-Up:** Discada, ocupava telefone, lenta (56kbps).
- **ADSL:** Banda larga via linha telefônica. Assimétrica (Download > Upload). Não ocupa telefone.
- **HFC:** Híbrido (Fibra + Coaxial). Internet via TV a Cabo.
- **FTTH:** Fibra direto na casa (Fiber to the Home). Mais rápida.
- **PLC:** Internet via rede elétrica (tomada). Pouco uso no Brasil.
- **Redes Móveis:**- 1G (Analógico), 2G (Digital/SMS), 3G (Dados móveis decentes), 4G (LTE/IP), 5G (Altíssima velocidade/IoT). ⸻

### 11\. Internet das Coisas (IoT)

Conceito onde objetos do cotidiano (geladeiras, carros, sensores, lâmpadas) se conectam à internet para coletar dados e agir.

- **Foco:** Automação, monitoramento e eficiência.
- **Desafio:** Segurança e privacidade (muitos dispositivos vulneráveis).
- **IPv6:** Essencial para o IoT, pois fornece endereços IP quase infinitos para todos esses dispositivos.

## Protocolos de Comunicação e Conceitos Básicos

Um **protocolo** é definido como um conjunto de regras, padrões e convenções que permite a comunicação entre equipamentos de uma rede. Fazendo uma analogia, o protocolo é como um "idioma": para que duas máquinas conversem, elas precisam falar a mesma língua (protocolo).

- **Protocolo vs. Serviço:** Protocolo é a regra de comunicação; Serviço é a função fornecida para a camada superior.
- **Padrão da Internet:** A arquitetura utilizada na Internet é o **TCP/IP**. ⸻

## Modelo OSI (Open Systems Interconnection)

O Modelo OSI é uma referência teórica (abstração) criada pela ISO para padronizar a comunicação em redes. Ele divide a comunicação em **7 camadas**.

### As 7 Camadas do Modelo OSI (Mnemônico: F-E-R-T-S-A-A)

1. **Física (Physical):** Transmissão de **bits** brutos por um meio físico (cabos, sinais elétricos/rádio). Define voltagens, pinos e conectores. (Ex: USB, DSL).
2. **Enlace (Data Link):** Organiza os bits em **Frames (Quadros)**. Responsável pelo endereçamento físico (**MAC Address**) e detecção de erros no link físico. Comunicação nó-a-nó. (Ex: Ethernet, Wi-Fi, Switch).
3. **Rede (Network):** Responsável pelo endereçamento lógico (**IP**) e **roteamento** (escolha do melhor caminho). A unidade de dados é o **Pacote/Datagrama**. Comunicação host-a-host. (Ex: IP, Roteador).
4. **Transporte (Transport):** Garante a entrega dos dados fim-a-fim (processo a processo). Divide os dados em **Segmentos**. Controla fluxo e erros na comunicação origem-destino. (Ex: TCP, UDP).
5. **Sessão (Session):** Estabelece, gerencia e termina sessões entre aplicações. Sincronização do diálogo.
6. **Apresentação (Presentation):** Tradutor da rede. Cuida da sintaxe, criptografia, compressão e formatação dos dados (Ex: converter ASCII).
7. **Aplicação (Application):** Interface com o usuário e serviços de rede (e-mail, navegação, transferência de arquivos). (Ex: HTTP, FTP, SMTP).

> **Encapsulamento:** No envio, os dados descem da camada 7 à 1, ganhando cabeçalhos. No recebimento, sobem da 1 à 7, perdendo cabeçalhos (desencapsulamento).

⸻

## Arquitetura TCP/IP

É o modelo prático usado na Internet. Difere do OSI no número de camadas (geralmente 4 ou 5).

**Comparativo OSI vs. TCP/IP:**

- **Aplicação (TCP/IP):** Condensa as camadas de Aplicação, Apresentação e Sessão do OSI.
- **Transporte (TCP/IP):** Equivalente ao Transporte do OSI.
- **Internet (TCP/IP):** Equivalente à Rede do OSI.
- **Acesso à Rede / Interface de Rede (TCP/IP):** Condensa Enlace e Física do OSI. ⸻

## Protocolos da Camada de Rede (Internet)

### IP (Internet Protocol) - *Incidência Altíssima*

É o principal protocolo da internet. Características:

- **Não confiável:** Não garante a entrega.
- **Melhor esforço (Best-effort):** Tenta entregar, mas se houver erro, descarta o pacote.
- **Sem conexão:** Não estabelece circuito prévio.
- **Endereçamento:** Define o endereço lógico (IP) único e universal.

**Versões do IP:**

- **IPv4:** 32 bits, notação decimal (Ex: 192.168.0.1). Esgotamento de endereços.
- **IPv6:** 128 bits, notação hexadecimal (Ex: 2001:0db8::). Solução para a escassez.

**Endereçamento Privado (Não roteável na Internet pública):**

- Classe A: 10.0.0.0 a 10.255.255.255
- Classe B: 172.16.0.0 a 172.31.255.255
- Classe C: 192.168.0.0 a 192.168.255.255

### Protocolos Auxiliares

- **NAT (Network Address Translation):** Traduz endereços IP privados (da rede interna) em um IP público (para acessar a internet), permitindo que vários dispositivos naveguem com um único IP válido.
- **ICMP:** Protocolo de notificação de erros e diagnósticos (utilizado pelo comando ping).
- **ARP:** Converte endereço IP (Lógico) em endereço MAC (Físico).
- **DHCP:** Configuração **dinâmica** e automática de IPs na rede. O servidor DHCP "empresta" um IP para a máquina por um tempo determinado. ⸻

## Protocolos da Camada de Transporte

A diferença fundamental entre os dois principais protocolos é a **confiabilidade**.

| Característica                               | TCP (Transmission Control Protocol)          | UDP (User Datagram Protocol)                 |
| -------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| Conexão                                      | Orientado à conexão (3-way handshake).       | Não orientado à conexão.                     |
| Confiabilidade                               | Confiável. Garante a entrega.                | Não confiável. Não garante a entrega.        |
| Controles                                    | Controle de fluxo, erros e congestionamento. | Sem controles complexos.                     |
| Velocidade                                   | Mais lento (devido aos controles).           | Mais rápido (menor overhead).                |
| Uso Típico                                   | Web (HTTP), E-mail (SMTP), Arquivos (FTP).   | Streaming, VoIP, Jogos online, DNS.          |

⸻

## Protocolos da Camada de Aplicação

Esta é a parte **mais cobrada** em provas. Foca nos serviços utilizados pelo usuário.

### E-mail (Correio Eletrônico)

- **SMTP (Simple Mail Transfer Protocol):** Protocolo de **ENVIO** de e-mail. (Mnemônico: **S**ua **M**ensagem **T**á **P**artindo). - Portas comuns: 25 ou 587.

- **POP3 (Post Office Protocol):** Protocolo de **RECEBIMENTO**. Baixa as mensagens para o computador local e, por padrão, as **exclui do servidor**. - Porta comum: 110.

- **IMAP (Internet Message Access Protocol):** Protocolo de **RECEBIMENTO/ACESSO**. Sincroniza as mensagens, mantendo-as no servidor. Permite acessar o e-mail de vários dispositivos. - Porta comum: 143.

### Navegação Web

- **HTTP (HyperText Transfer Protocol):** Transferência de páginas web (hipertexto). Comunicação em texto claro (**sem segurança**). - Porta: 80.

- **HTTPS (HTTP Secure):** Versão segura do HTTP. Usa criptografia (protocolos **SSL** ou **TLS**) para garantir confidencialidade, integridade e autenticidade. - Porta: 443.

### Transferência de Arquivos

- **FTP (File Transfer Protocol):** Transferência de arquivos (upload e download). Requer autenticação (ou anônimo). Usa duas conexões (controle e dados). - Portas: 20 (dados) e 21 (controle).

### Infraestrutura e Tradução de Nomes

- **DNS (Domain Name System):** *Incidência Altíssima.* Traduz nomes de domínio (URLs amigáveis, ex: ==[www.google.com==](<http://www.google.com==>)) em endereços IP (ex: 216\.58.211.14) e vice-versa. Funciona como uma lista telefônica da internet. - Porta: 53 (TCP/UDP).

### Acesso Remoto

- **Telnet:** Acesso remoto via terminal de texto. **Inseguro** (dados trafegam sem criptografia). Porta 23.
- **SSH (Secure Shell):** Acesso remoto seguro e **criptografado**. Substitui o Telnet. Porta 22.

### Outros Protocolos

- **SNMP:** Gerenciamento e monitoramento de dispositivos de rede.
- **IRC:** Chat (Bate-papo). ⸻

## VoIP (Voz sobre IP)

Tecnologia que permite transmitir voz através de redes IP (como a Internet), transformando sinais de áudio analógicos em dados digitais (pacotes).

- **Vantagem Principal:** Redução de custos (especialmente em chamadas de longa distância).
- **Protocolos:** Utiliza **UDP** para transporte (devido à necessidade de velocidade/tempo real) e **RTP** para o fluxo de mídia. Protocolos de sinalização como SIP ou H.323 estabelecem a chamada.
- **Convergência:** Unificação de redes de dados, voz e vídeo em uma única infraestrutura.

## Videoconferência

Permite interação visual e sonora entre pessoas em locais diferentes.

- **Ponto-a-ponto:** Duas partes.
- **Multiponto:** Três ou mais partes (geralmente requer um MCU - Unidade de Controle Multiponto). ⸻ ****Tabela Resumo de Portas (Decoreba Essencial)****

| Protocolo                      | Porta Padrão                   | Função Chave                   |
| ------------------------------ | ------------------------------ | ------------------------------ |
| FTP                            | 20/21                          | Transferência de Arquivos      |
| SSH                            | 22                             | Acesso Remoto Seguro           |
| Telnet                         | 23                             | Acesso Remoto Inseguro         |
| SMTP                           | 25 (ou 587)                    | Envio de E-mail                |
| DNS                            | 53                             | Tradução Nome <-> IP           |
| DHCP                           | 67/68                          | IP Dinâmico                    |
| HTTP                           | 80                             | Web (Sem segurança)            |
| POP3                           | 110                            | Receber E-mail (Baixa e apaga) |
| IMAP                           | 143                            | Receber E-mail (Sincroniza)    |
| HTTPS                          | 443                            | Web Segura (Criptografada)     |

## Resumo: Internet, Intranet e Extranet

Este resumo consolida os conceitos fundamentais sobre os tipos de redes de computadores (Internet, Intranet e Extranet), focando nas definições, diferenças de acesso e tecnologias envolvidas, com destaque para os pontos de maior incidência em provas de concursos.

### 1\. Conceitos Básicos e Internet

A **Internet** é definida como a "rede mundial de computadores". Trata-se de um conglomerado de redes locais espalhadas pelo mundo, interconectadas e distribuídas.

- **Características Principais:**- **Rede Pública:** Acesso disponível a qualquer pessoa (não significa que é gratuita, mas sim aberta ao público geral).
    - **Abrangência Global:** Classificada como **WAN** (*Wide Area Network*).
    - **Infraestrutura:** Conectada por *backbones* (espinha dorsal de alta velocidade, geralmente fibra óptica) e roteadores.
    - **Linguagem Comum:** Utiliza a pilha de protocolos **TCP/IP**.

**Serviços Comuns:**

- **Web (WWW):** Páginas e hipermídia (HTML, HTTP/HTTPS).
- **E-mail:** Correio eletrônico (SMTP, POP3, IMAP).
- **FTP:** Transferência de arquivos (Upload/Download).
- **VoIP:** Voz sobre IP. ⸻

### 2\. Intranet (Alta Incidência em Provas)

A **Intranet** é a versão corporativa e privada da rede. É desenhada para melhorar a comunicação interna e o compartilhamento de recursos (impressoras, arquivos, sistemas) dentro de uma organização.

- **Definição Chave:** Rede de computadores corporativa, **privada**, **restrita** e exclusiva a um público específico (colaboradores/funcionários).
- **Segurança:** Exige autenticação (login e senha) e é protegida contra acessos não autorizados (frequentemente por *Firewalls*).
- **Acesso:** Pode ser acessada fisicamente de dentro da empresa (LAN) ou remotamente.

> **⚠️ O PONTO MAIS COBRADO (A "Regra de Ouro"):**
> 
> A Intranet utiliza as **MESMAS** tecnologias, arquiteturas, padrões, aplicativos, serviços e protocolos da Internet (TCP/IP, HTTP, FTP, E-mail).

> **Diferença:** A Internet é pública/global; a Intranet é privada/restrita. A tecnologia é idêntica.

**Benefícios:**

- Centralização da informação (manuais, políticas, avisos).
- Aumento da produtividade e colaboração.
- Redução de custos (menos papel). ⸻

### 3\. Extranet

A **Extranet** surge quando há a necessidade de abrir parte da Intranet para usuários externos à organização, mas que possuem uma relação de confiança ou negócios com ela.

- **Definição:** Rede privada que funciona como uma **extensão da Intranet**, permitindo acesso restrito a **usuários externos** (parceiros comerciais, fornecedores, clientes, revendedores).
- **Contexto:** Geralmente utilizada para transações B2B (*Business to Business*), consulta de estoques por fornecedores, acompanhamento de pedidos, etc.
- **Acesso:** Ocorre via Internet, exigindo autenticação forte. ⸻

### 4\. Cenários de Acesso e Diferenciação

Para evitar "pegadinhas" de prova, é útil visualizar os cenários de acesso:

1. **Funcionário DENTRO da empresa:** Acessa a **Intranet** (localmente).
2. **Funcionário FORA da empresa (Remoto):** Acessa a **Intranet** (remotamente via Internet).
3. **Parceiro/Fornecedor FORA da empresa:** Acessa a **Extranet** (acesso externo controlado).

*Nota:* Embora tecnicamente a Extranet seja uma extensão da Intranet, as bancas costumam diferenciar pelo público: **Funcionários = Intranet**; **Parceiros/Externos = Extranet**.  
⸻

### 5\. VPN (Virtual Private Network)

Como acessar dados privados (Intranet/Extranet) através de uma rede pública e insegura (Internet) sem comprometer o sigilo? Utiliza-se uma **VPN**.

- **Conceito:** Rede Privada Virtual. Cria um "túnel" seguro dentro de uma rede pública.
- **Funcionamento:**1. **Criptografia:** Codifica os dados para que fiquem ilegíveis se interceptados.
    2. **Tunelamento:** Encapsula um protocolo dentro de outro para transporte seguro.

- **Vantagem:** Baixo custo (usa a infraestrutura existente da Internet) com segurança comparável a linhas privadas dedicadas.
- **Tipos:**- **Site-to-Site (Gateway-a-Gateway):** Conecta redes inteiras (ex: Matriz conectada à Filial).
    - **Client-to-Site (Acesso Remoto):** Conecta um dispositivo único à rede (ex: Funcionário em *Home Office* acessando a empresa). ⸻ **Resumo Comparativo**

| Característica                    | Internet                          | Intranet                          | Extranet                          |
| --------------------------------- | --------------------------------- | --------------------------------- | --------------------------------- |
| Acesso                            | Público / Global                  | Privado / Restrito (Interno)      | Privado / Restrito (Externo)      |
| Usuários                          | Qualquer pessoa                   | Funcionários / Colaboradores      | Parceiros, Fornecedores, Clientes |
| Tecnologia                        | TCP/IP                            | Mesma da Internet (TCP/IP)        | Mesma da Internet (TCP/IP)        |
| Objetivo                          | Compartilhamento Global           | Comunicação Interna               | Integração de Negócios            |

## Resumo: Navegadores Web e Conceitos de Internet

Este resumo aborda os principais tópicos sobre navegadores web (browsers), focando nos conceitos fundamentais, funcionalidades comuns e as particularidades dos principais softwares cobrados em concursos: Microsoft Edge, Google Chrome, Internet Explorer e Mozilla Firefox.  
⸻

### 1\. Conceitos Básicos e Terminologia

Os navegadores funcionam sob a arquitetura **Cliente/Servidor**. O navegador é o **cliente** (consome serviços) que solicita informações a um **servidor** (fornece serviços/páginas).

- **Definição:** Software aplicativo utilizado para acessar e visualizar documentos hipermídia na World Wide Web (WWW).
- **Hipermídia vs. Hipertexto:**- *Hipertexto:* Texto com referências (links) para outros textos.
    - *Hipermídia:* Extensão do hipertexto, incluindo imagens, sons, vídeos e animações.

- **Protocolos e Linguagens:**- **HTTP/HTTPS:** Protocolo de transferência usado para comunicação entre o navegador e o servidor web.
    - **HTML:** Linguagem de marcação padrão para criar páginas web.

- **URL (Uniform Resource Locator):** O endereço padrão de um recurso na rede. - *Estrutura:* protocolo://domínio:porta/caminho/recurso
    - Exemplo: ==[https://www.exemplo.com==](<https://www.exemplo.com==>)

> **⚠️ Ponto de Atenção:** O DNS (Domain Name System) é o responsável por traduzir o nome do domínio (ex: google.com) para um endereço IP numérico que os computadores entendem.

⸻

### 2\. Funcionalidades Comuns (Alta Incidência em Provas)

Estas são as funções presentes na maioria dos navegadores e **são extremamente cobradas**.

### A. Guias (Abas)

Permitem abrir múltiplas páginas na mesma janela.

- **Agrupamento de Guias:** Recurso presente no Chrome e Edge que permite criar grupos coloridos e nomeados para organizar abas.
- **Fixar Guia:** Reduz o tamanho da aba e a fixa no canto esquerdo, impedindo o fechamento acidental (não disponível no IE antigo).

### B. Histórico de Navegação (Ctrl + H)

Lista das páginas visitadas anteriormente. Pode ser excluído total ou parcialmente. **Não** salva páginas visitadas em modo anônimo/privativo.

### C. Downloads (Ctrl + J)

Gerenciamento de arquivos baixados. Por padrão, salvam na pasta "Downloads" do usuário, mas isso pode ser alterado nas configurações.

### D. Navegação Privativa / Anônima (TOP 1 EM PROVAS 🏆)

Permite navegar sem deixar rastros **locais** no computador.

- **O QUE NÃO FICA SALVO:** Histórico de navegação, Cookies, Dados de sites, Informações de formulários.
- **O QUE FICA SALVO:** Downloads realizados e Favoritos criados durante a sessão. **QUEM AINDA PODE TE VER:** O provedor de internet (ISP), o administrador da rede (empresa) e os sites visitados. **Não garante anonimato na rede, apenas no PC.**

| Navegador                          | Nome do Recurso                    | Atalho                             |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| Google Chrome                      | Navegação Anônima                  | Ctrl + Shift + N                   |
| Microsoft Edge                     | Navegação InPrivate                | Ctrl + Shift + N (Versão Chromium) |
| Mozilla Firefox                    | Navegação Privativa                | Ctrl + Shift + P                   |
| Internet Explorer                  | Navegação InPrivate                | Ctrl + Shift + P                   |

### E. Cookies vs. Cache (TOP 2 EM PROVAS 🏆)

É fundamental saber a diferença:

- **Cookies:** Pequenos arquivos de **texto** (txt) que armazenam **preferências e informações do usuário** (login, carrinho de compras, idioma). - *Cookies de Sessão:* Temporários (apagam ao fechar).
    - *Cookies Persistentes:* Gravados no disco (duram até a validade).

- **Cache (Arquivos Temporários):** Armazena **cópias de partes do site** (imagens, scripts, HTML) para carregar a página mais **rápido** em uma próxima visita.

### F. Outros Recursos de Segurança

- **Pop-ups:** Bloqueador de janelas indesejadas que abrem sobre o site.
- **Phishing / Malware:** Navegadores modernos possuem filtros (ex: Google Safe Browsing, SmartScreen) que alertam se um site é falso (phishing) ou contém vírus.
- **Gerenciador de Senhas:** Permite salvar e sincronizar senhas. O Chrome avisa se senhas foram vazadas. ⸻

### 3\. Detalhes Específicos dos Navegadores

### Microsoft Edge

- **Base:** Atualmente baseado no projeto **Chromium** (o mesmo do Google Chrome), o que permite usar extensões do Chrome.
- **Leitura Avançada:** Recurso nativo para leitura de textos sem distrações e em voz alta.
- **Coleções:** Permite organizar informações, imagens e páginas para projetos.
- **SmartScreen:** Filtro de segurança nativo da Microsoft.

### Google Chrome

- **Líder de mercado:** Conhecido pela velocidade e interface minimalista.
- **Omnibox:** A barra de endereços serve também como barra de pesquisa do Google.
- **Sandbox:** Cada aba roda em um processo separado. Se uma aba travar, não derruba o navegador inteiro (segurança e estabilidade).
- **Sync:** Sincronização robusta de dados via conta Google.
- **Gerenciador de Tarefas Próprio:** Atalho Shift + Esc (permite ver o consumo de memória de cada aba).

### Mozilla Firefox

- **Código Aberto (Open Source):** Diferencial importante. Desenvolvido por uma fundação sem fins lucrativos.
- **Senha Mestra:** Recurso de segurança exclusivo que protege todas as senhas salvas com uma senha principal.
- **Containers:** Permite separar a identidade digital (ex: container para trabalho, outro para pessoal) na mesma janela.
- **Atalhos:** Usa Ctrl + Shift + P para privativo (igual ao IE/Edge antigo).

### Internet Explorer (Legado)

- **Descontinuado:** Substituído pelo Edge, mas ainda cobrado em provas antigas ou específicas.
- **Filtro ActiveX:** Tecnologia antiga da Microsoft para conteúdo dinâmico (frequente vetor de vírus).
- **Modo de Compatibilidade:** Permite abrir sites antigos que não funcionam em navegadores modernos. ⸻ **4\. Principais Atalhos de Teclado (Decoreba Obrigatória)**

| Ação                            | Atalho Padrão                   | Observação                      |
| ------------------------------- | ------------------------------- | ------------------------------- |
| Nova Guia (Tab)                 | Ctrl + T                        | T de Tab                        |
| Nova Janela                     | Ctrl + N                        | N de New                        |
| Fechar Guia Atual               | Ctrl + W ou Ctrl + F4           |                                 |
| Reabrir Última Guia Fechada     | Ctrl + Shift + T                | Salva vidas!                    |
| Imprimir                        | Ctrl + P                        | P de Print                      |
| Histórico                       | Ctrl + H                        | H de History                    |
| Downloads                       | Ctrl + J                        |                                 |
| Buscar na Página                | Ctrl + F                        | F de Find                       |
| Atualizar Página                | F5 ou Ctrl + R                  |                                 |
| Tela Cheia                      | F11                             |                                 |
| Adicionar aos Favoritos         | Ctrl + D                        |                                 |
| Selecionar Barra de Endereço    | F6 ou Alt + D ou Ctrl + L       |                                 |
| Zoom (+ / -)                    | Ctrl + (+) ou Ctrl + (-)        | Ctrl + 0 restaura zoom          |
| Navegação Privada (Chrome/Edge) | Ctrl + Shift + N                |                                 |
| Navegação Privada (Firefox/IE)  | Ctrl + Shift + P                |                                 |

⸻

### 5\. Pontos de Atenção para a Prova (Resumo do Resumo)

1. **Navegação Anônima não te deixa invisível na rede**, apenas não salva o histórico no seu próprio computador.
2. **Cookies** são sobre **preferências/rastreamento**; **Cache** é sobre **velocidade/arquivos temporários**.
3. **Chrome e Edge (novo)** usam a mesma base (Chromium) e compartilham a maioria dos atalhos (incluindo Ctrl + Shift + N).
4. **Firefox** usa Ctrl + Shift + P e possui o recurso de **Senha Mestra**.
5. O **Histórico** registra onde você foi; os **Favoritos** são onde você quer ir (atalhos salvos).
6. A extensão de arquivo padrão de uma página web é **.html** ou **.htm**.

Aqui está um resumo rico e detalhado, focado nos pontos de maior incidência em provas de concursos, estruturado em Markdown.

## Resumo de Correio Eletrônico (E-mail)

O Correio Eletrônico é um método de comunicação **assíncrona** (não exige que emissor e receptor estejam conectados simultaneamente). Ele funciona sob um modelo de armazenamento e encaminhamento utilizando servidores de e-mail.  
⸻

### 1\. Requisitos e Tipos de Acesso

Para utilizar o serviço, é necessário ter uma conta em um provedor e uma ferramenta de acesso. Existem duas formas principais de acesso, e a distinção entre elas é **muito cobrada**:

| Característica                                                               | Cliente de E-mail                                                            | Webmail                                                                      |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Definição                                                                    | Software instalado na máquina local (Ex: Outlook, Thunderbird).              | Interface acessada via Navegador (Browser) (Ex: Gmail, Outlook.com).         |
| Protocolos                                                                   | Utiliza diretamente SMTP, POP3, IMAP.                                        | Utiliza HTTP/HTTPS para interface (o servidor usa os outros nos bastidores). |
| Armazenamento                                                                | Mensagens podem ser baixadas para o HD local.                                | Mensagens ficam no servidor do provedor.                                     |
| Acesso Offline                                                               | Sim (permite ler mensagens já baixadas).                                     | Não (exige internet constante).                                              |
| Contas                                                                       | Gerencia múltiplas contas de domínios diferentes.                            | Geralmente focado no domínio do provedor.                                    |

⸻

### 2\. Protocolos de E-mail (Alta Incidência) 🚨

Este é o tópico técnico mais cobrado. Memorize as funções e as siglas.

- **SMTP (Simple Mail Transfer Protocol):**- **Função:** Responsável pelo **ENVIO** de mensagens.
    - *Mnemônico:* **S**ua **M**ensagem **T**á **P**artindo.
    - **Detalhe:** Envia do cliente para o servidor e entre servidores.
    - **Portas:** 25 (padrão antigo/bloqueada) ou **587** (padrão atual/segura).

- **POP3 (Post Office Protocol v3):**- **Função:** Responsável pelo **RECEBIMENTO**.
    - **Comportamento:** Baixa as mensagens para o computador local e, por padrão, **apaga do servidor** (move para o PC). Não permite sincronização eficiente entre vários dispositivos.
    - *Mnemônico:* "Pegou O Pacote" (tira de lá e traz pra cá).

- **IMAP (Internet Message Access Protocol):**- **Função:** Responsável pelo **RECEBIMENTO**.
    - **Comportamento:** Mantém as mensagens no servidor e **sincroniza** as ações. Se você ler/apagar um e-mail no celular, ele aparecerá lido/apagado no computador. Ideal para múltiplos dispositivos.

> **Atenção:** O **Webmail** usa o protocolo **HTTP/HTTPS** para que o usuário visualize a interface, mas o servidor de e-mail por trás continua usando SMTP/IMAP/POP.

⸻

### 3\. Estrutura do Endereço e Envio

Sintaxe correta: ==[nomedousuario@dominio.com.br](<mailto:nomedousuario@dominio.com.br>)==

- **@ (Arroba):** Obrigatório, significa "em" (at). Separa o usuário do provedor.
- Não pode haver espaços.

### Campos de Endereçamento (Cai Muito!)

1. **De (From):** Remetente.
2. **Para (To):** Destinatário principal.
3. **Cc (Com Cópia / Carbon Copy):** Destinatário secundário. Todos veem que ele recebeu.
4. **Cco / Bcc (Cópia Oculta / Blind Carbon Copy):** 🕵️‍♂️ **Ponto Crítico de Prova!**- O destinatário em Cco recebe a mensagem.
    - **Ninguém** (nem o Para, nem o Cc) sabe que o Cco recebeu.
    - Se houver múltiplos Cco, um **não vê** o outro.
    - O Cco **vê** quem está em Para e Cc.

> **Cenário de Prova:** Se Alice envia um e-mail para Bruno (Para) e coloca Carlos em Cco:

- Bruno **não** sabe que Carlos recebeu.
- Se Bruno clicar em "Responder a Todos", Carlos **não** recebe a resposta. ⸻

### 4\. Ações de Resposta e Encaminhamento

- **Responder (Reply):** Responde apenas ao **Remetente**. Anexos originais **não** vão junto.
- **Responder a Todos (Reply All):** Responde ao Remetente e a todos em **Para** e **Cc**. (Quem estava em Cco não recebe).
- **Encaminhar (Forward):** Envia a mensagem para um **novo destinatário**. - **Importante:** Ao encaminhar, os **anexos originais seguem junto** na nova mensagem (diferente do Responder). ⸻

### 5\. Pastas Padrão

A diferença entre Caixa de Saída e Itens Enviados é clássica em provas.

1. **Caixa de Entrada (Inbox):** Mensagens recebidas.
2. **Caixa de Saída (Outbox):** Armazena mensagens que **estão sendo enviadas** ou aguardando conexão. Se a internet cair no momento do envio, o e-mail fica aqui.
3. **Itens Enviados (Sent):** Mensagens que já foram transmitidas com **sucesso** ao servidor.
4. **Rascunhos (Drafts):** Mensagens que foram escritas/salvas, mas o usuário **ainda não clicou em enviar**.
5. **Lixo Eletrônico (Spam):** Mensagens indesejadas filtradas automaticamente.
6. **Itens Excluídos/Lixeira:** Mensagens apagadas (podem ser recuperadas até que a lixeira seja esvaziada). ⸻

### 6\. Microsoft Outlook (Cliente de E-mail)

- Faz parte do pacote Office (pago).
- **Arquivo de Dados:** Usa a extensão **.PST** para armazenar e-mails, contatos e calendário localmente (backup).
- **Funcionalidades:** E-mail, Calendário, Tarefas, Contatos, Anotações.
- **Regras:** Permite mover e-mails automaticamente baseados em remetente ou assunto.
- **Atalhos Importantes:**- **CTRL + N:** Nova Mensagem (Item).
    - **F9** ou **CTRL + M:** Enviar e Receber Tudo (Sincronizar). ⸻

### 7\. Mozilla Thunderbird (Cliente de E-mail)

- Software Livre, Código Aberto e Gratuito (Mozilla Foundation).
- **Extensões:** Suporta *Add-ons* para adicionar funcionalidades (como calendário *Lightning*).
- **FileLink:** Recurso para enviar anexos grandes (faz upload na nuvem e envia apenas o link).
- **Pastas Inteligentes:** Visualiza e-mails de várias contas em uma única Caixa de Entrada combinada.
- **Perfil:** Armazena configurações e e-mails em uma pasta de perfil separada do executável. ⸻

### 8\. Dicas Rápidas e Pegadinhas ⚡

- **Anexos:** Podem conter vírus. Executáveis (.exe, .bat) geralmente são bloqueados.
- **Lixeira:** Em Webmails e IMAP, ao esvaziar a lixeira, o e-mail some do servidor também.
- **Confirmação de Leitura:** Não garante que a pessoa leu e entendeu, apenas que o e-mail foi aberto/exibido. O destinatário pode recusar enviar a confirmação.
- **Netiqueta:** Escrever em CAIXA ALTA (maiúsculas) é considerado gritar.
- **Spam:** O usuário pode marcar mensagens como Spam para "treinar" o filtro.

## Resumo: Segurança da Informação - Princípios Básicos

Este resumo abrange os conceitos fundamentais, terminologias, criptografia, assinatura digital e infraestrutura de chaves públicas (ICP-Brasil), com foco nos tópicos de maior incidência em provas de concursos públicos.

### 1\. Conceitos Iniciais e a Tríade da Segurança (CID)

A Segurança da Informação visa proteger os ativos de valor (informações) de uma organização contra acessos não autorizados, modificações indevidas ou indisponibilidade. A base dessa disciplina é conhecida como a **Tríade CID** (ou CIA em inglês):

- **Confidencialidade (Sigilo):** Garante que a informação **não esteja disponível ou seja revelada a entidades não autorizadas**. É a proteção contra o "acesso" ou "leitura" indevida. - *Exemplo:* Criptografia, controle de acesso.

- **Integridade:** Garante que a informação mantenha suas características originais, assegurando que **não foi alterada ou corrompida** (acidentalmente ou propositalmente) de forma não autorizada. - *Exemplo:* Funções de Hash, Assinatura Digital.

- **Disponibilidade:** Garante que a informação esteja **acessível e utilizável sob demanda** por uma entidade autorizada sempre que necessário. - *Exemplo:* Backups, redundância de hardware, nobreaks.

> **Atenção:** Confidencialidade e Integridade são princípios independentes. Uma mensagem pode ser interceptada (quebra de confidencialidade) sem ser alterada (mantém a integridade).

### 2\. Princípios Adicionais

Além da tríade clássica, dois princípios são frequentemente cobrados:

- **Autenticidade:** Garante que a identidade de quem envia a informação ou executa uma ação é **realmente quem diz ser**.
- **Irretratabilidade (Não-Repúdio):** Garante que o emissor **não possa negar** a autoria de uma mensagem ou transação posteriormente. - *Relação:* Se garantimos Autenticidade + Integridade, automaticamente garantimos a Irretratabilidade.

### 3\. Terminologia Básica

- **Ativo:** Qualquer coisa que tenha valor para a organização.
- **Vulnerabilidade:** Uma fraqueza ou falha que pode ser explorada.
- **Ameaça:** Agente externo ou evento com potencial para causar dano (explorando uma vulnerabilidade).
- **Risco:** A probabilidade de uma ameaça explorar uma vulnerabilidade e causar impacto.
- **Ataque:** A tentativa deliberada de explorar uma vulnerabilidade.

### 4\. Tipos de Controles de Segurança

- **Físicos:** Barreiras tangíveis (portas, catracas, guardas, biometria física).
- **Lógicos (Técnicos):** Barreiras de software/dados (senhas, firewall, criptografia, IDS).

### 5\. Criptologia: Esteganografia e Criptografia

A Criptologia divide-se em ocultar a existência da mensagem ou tornar seu conteúdo ininteligível.

- **Esteganografia:** Técnica de **ocultar a existência** da mensagem dentro de outro arquivo (ex: esconder um texto dentro de uma imagem ou áudio). O objetivo é que ninguém perceba que há uma mensagem ali.
- **Criptografia:** Torna a mensagem **ininteligível** para quem não possui a chave de decifração. Divide-se em Simétrica e Assimétrica.

### Princípio de Kerckhoffs

A segurança de um sistema criptográfico deve depender apenas do segredo da **chave**, e não do segredo do **algoritmo**. O algoritmo deve ser público e testado.

### 6\. Tipos de Criptografia (Item de Altíssima Incidência)

### Criptografia Simétrica (Chave Privada/Única/Secreta)

- Utiliza uma **única chave** tanto para cifrar (codificar) quanto para decifrar (decodificar).
- **Vantagem:** É muito **rápida** (baixo custo computacional), ideal para grandes volumes de dados.
- **Desvantagem:** Dificuldade na distribuição segura da chave (como enviar a chave ao destinatário sem que ela seja interceptada?). Se a chave vazar, todo o sistema está comprometido.
- **Algoritmos comuns:** DES, 3DES, AES, RC4, IDEA.

### Criptografia Assimétrica (Chave Pública)

- Utiliza um **par de chaves** matematicamente relacionadas: uma **Pública** e uma **Privada**.
- **Regra de Ouro:** O que uma chave faz, **somente** a outra desfaz.
- **Cenário 1 - Confidencialidade:** O emissor usa a **Chave Pública do Destinatário** para cifrar. Somente o destinatário (com sua Chave Privada) pode decifrar.
- **Cenário 2 - Autenticidade/Assinatura:** O emissor usa a sua **própria Chave Privada** para cifrar. Qualquer um com a Chave Pública do emissor pode decifrar, confirmando que foi ele quem enviou.
- **Desvantagem:** Muito **lenta** (alto custo computacional).
- **Algoritmos comuns:** RSA, DSA, ECC, Diffie-Hellman.

### Criptografia Híbrida

Combina os dois métodos para obter o melhor de ambos:

1. Usa-se a **Assimétrica** apenas para trocar uma "chave de sessão" (chave simétrica) de forma segura.
2. Usa-se a **Simétrica** (com essa chave de sessão) para a troca dos dados em si (velocidade). - *Exemplo:* Protocolos SSL/TLS (HTTPS).

### 7\. Função Hash (Resumo)

- Função matemática unidirecional (*one-way*) que transforma dados de qualquer tamanho em uma **saída de tamanho fixo** (o hash ou digest).
- **Objetivo:** Garantir a **Integridade**.
- Qualquer alteração mínima no arquivo original gera um Hash completamente diferente ("Efeito Avalanche").
- Não é possível recuperar o arquivo original a partir do Hash.
- **Algoritmos:** MD5, SHA-1, SHA-256.

### 8\. Assinatura Digital (Item de Altíssima Incidência)

A Assinatura Digital é um mecanismo que garante: **Autenticidade**, **Integridade** e **Não-Repúdio**. Ela **NÃO garante Confidencialidade** (o documento assinado pode ser lido por qualquer um, a menos que seja também cifrado separadamente).

**Como funciona o processo:**

1. Gera-se o **Hash** do documento/mensagem.
2. O Hash é cifrado com a **Chave Privada do Emissor**.
3. O resultado é anexado ao documento original.

**Verificação (pelo receptor):**

1. Calcula-se o Hash do documento recebido.
2. Decifra-se a assinatura digital usando a **Chave Pública do Emissor**.
3. Comparam-se os dois Hashes. Se forem iguais, a assinatura é válida e o documento está íntegro.

### 9\. Autenticação e Controle de Acesso

Os métodos de autenticação classificam-se em:

1. **O que você sabe:** Senhas, PIN, perguntas de segurança.
2. **O que você tem:** Token, Smart Card, Celular.
3. **O que você é:** Biometria (digital, íris, face).

- **Autenticação Forte (MFA/2FA):** Combinação de **dois ou mais** fatores de categorias **diferentes** (ex: Senha + Token). Duas senhas não configuram autenticação forte.

**Fases do Acesso:**

1. **Identificação:** Dizer quem é (Login).
2. **Autenticação:** Provar quem é (Senha).
3. **Autorização:** O sistema verifica quais permissões o usuário tem.

### 10\. Certificação Digital e ICP-Brasil

O **Certificado Digital** é um documento eletrônico que vincula uma entidade (pessoa ou empresa) a uma **Chave Pública**. Ele funciona como uma identidade virtual.

- **Estrutura:** Segue o padrão **X.509**. Contém dados do titular, chave pública, validade e a assinatura da Autoridade Certificadora (AC).
- **Chave Privada:** **NUNCA** está dentro do certificado digital (que é público). Ela fica guardada no token, smartcard ou computador do titular.

### Infraestrutura de Chaves Públicas Brasileira (ICP-Brasil)

Modelo hierárquico de confiança para emissão de certificados com validade jurídica.

- **AC-Raiz (ITI):** O topo da cadeia. Emite certificados para as ACs de 1º nível. Fiscaliza e audita.
- **AC (Autoridade Certificadora):** Emite, renova e **revoga** certificados digitais dos usuários finais. Publica a LCR (Lista de Certificados Revogados).
- **AR (Autoridade de Registro):** A "interface" com o usuário. Recebe a solicitação, **confere a documentação presencialmente** e encaminha para a AC emitir. A AR **não** emite certificados.

### Tipos de Certificados

- **Tipo A (Assinatura):** Para validação de identidade e assinatura. (A1, A2, A3, A4).
- **Tipo S (Sigilo):** Para criptografia de dados.
- **Armazenamento:**- **A1:** Arquivo no computador (Validade 1 ano).
    - **A3:** Token ou Smart Card (Hardware criptográfico) (Validade até 5 anos). Mais seguro.

## Resumo: Segurança da Informação - Malwares e Ataques

### 1\. Conceitos Iniciais e Terminologia

**Malwares (Malicious Softwares)** são programas desenvolvidos para executar ações danosas em um computador.

- **Vetores de infecção:** Exploração de vulnerabilidades, mídias removíveis (pen-drives), páginas maliciosas, e-mails (anexos/links).
- **Prevenção:** Manter softwares atualizados, usar antivírus/firewall, backups regulares, evitar pirataria e ter cautela com links/anexos.

**Terminologia Hacker:**

- **Hacker:** Especialista com conhecimento avançado. Invade para demonstrar vulnerabilidades ou aprender (não necessariamente criminoso).
- **Cracker:** Invade com intuito criminoso/danoso (roubo, destruição).
- **Script Kiddies:** Iniciantes que usam ferramentas prontas.
- **Insiders:** Ameaças internas (funcionários).
- **Phreaking:** Hacker de telefonia.
- **Botnet:** Rede de computadores zumbis controlados remotamente. ⸻

### 2\. Principais Malwares (Foco: Alta Incidência em Provas)

### Vírus

Programa ou trecho de código malicioso que **necessita de um hospedeiro** (arquivo ou programa) para se propagar.

- **Características:** Auto-replicação (insere cópias de si mesmo em outros arquivos), depende da execução do hospedeiro para ativar a carga útil.
- **Fases:** Dormência, Propagação, Ativação e Ação.
- **Tipos Importantes:**- **Vírus de Script:** Escrito em linguagens de script (VBScript, JavaScript). Recebido em páginas web ou e-mail.
    - **Vírus de Macro:** Infecta arquivos do **Microsoft Office** (Word, Excel, PowerPoint). *Muito cobrado*.
    - **Vírus de Boot:** Infecta o setor de inicialização (MBR) do disco/mídia. Carregado antes do Sistema Operacional.
    - **Vírus de Arquivo/Programa:** Infecta executáveis (.exe, .com).
    - **Vírus Polimórfico (Mutante):** Muda sua assinatura a cada infecção (mantém funcionalidade) para burlar antivírus.
    - **Vírus Metamórfico:** Reescreve-se completamente (muda assinatura e corpo/tamanho) a cada infecção. Mais complexo que o polimórfico.
    - **Vírus Stealth (Furtivo):** Tenta se esconder do antivírus (ex: remove-se da memória durante varredura).
    - **Vírus Time Bomb (Bomba Relógio):** Ativado em data/hora específica (ex: Sexta-feira 13, Michelangelo).

### Worm (Verme)

Programa **autônomo** e completo.

- **Diferença chave para o Vírus:** **Não precisa de hospedeiro** e não infecta arquivos. Ele *é* o arquivo.
- **Propagação:** Replica-se **automaticamente** pelas redes (explora vulnerabilidades ou envia cópias por e-mail).
- **Ação:** Consome muitos recursos, causando lentidão e congestionamento de redes.

### Bot e Botnet

- **Bot:** Similar ao Worm na propagação, mas dispõe de mecanismos de controle remoto. O computador infectado vira um **Zumbi**.
- **Botnet:** Rede de computadores zumbis controlada por um invasor. Usada para ataques DDoS, envio de Spam em massa, etc.

### Trojan (Cavalo de Troia)

Programa que se passa por algo benéfico/útil ("presente"), mas executa ações maliciosas ocultas.

- **Características:** Não se autorreplica (geralmente precisa ser baixado/executado pelo usuário).
- **Ações:** Abre portas (backdoors), rouba dados, instala outros malwares.
- **Tipos:** Downloader (baixa outros malwares), Clicker, Banker (rouba dados bancários), Backdoor (abre acesso remoto).

### Spyware (Programa Espião)

Monitora atividades do sistema e envia informações a terceiros sem consentimento.

- **Keylogger:** Captura tudo o que é **digitado** no teclado (físico).
- **Screenlogger:** Captura as coordenadas do mouse e a tela (print screen) nos cliques. Usado para burlar teclados virtuais de bancos.
- **Adware:** Exibe **propagandas** indesejadas (pop-ups). Pode monitorar hábitos de navegação.

### Backdoor (Porta dos Fundos)

Permite o **retorno** de um invasor ao computador comprometido, contornando a autenticação normal e garantindo acesso remoto futuro.

### Rootkit

Conjunto de ferramentas/técnicas para **esconder** a presença do invasor ou de outros malwares.

- **Características:** Atua em nível profundo (Kernel do SO). Remove logs, esconde processos e arquivos. Difícil detecção. ⸻

### 3\. Outros Malwares e Conceitos Relacionados

- **Ransomware (Sequestro de Dados):** Criptografa os dados do usuário (Crypto) ou bloqueia o acesso ao sistema (Locker) e **exige resgate** (geralmente em Bitcoin). *Altíssima incidência*.
- **Sniffer (Farejador):** Analisador de tráfego de rede. Pode ser legítimo (diagnóstico) ou malicioso (roubo de senhas não criptografadas trafegando na rede).
- **Bomba Lógica:** Código malicioso inserido intencionalmente que é ativado sob condições específicas (ex: funcionário demitido para de logar no sistema e a bomba apaga arquivos).
- **Exploits:** Códigos que exploram vulnerabilidades conhecidas ("brechas") de softwares.
- **Hijacker:** Sequestrador de navegador. Altera a página inicial, mecanismo de busca e instala barras de ferramentas indesejadas. ⸻

### 4\. Ataques e Golpes (Segurança de Redes)

### Engenharia Social

Técnica que explora a **falha humana**. Usa persuasão, ingenuidade ou confiança para obter informações sigilosas (senhas, dados bancários) sem precisar de força bruta técnica.

### Phishing (Pescaria)

Tipo de engenharia social via e-mail/mensagem.

- **Objetivo:** Enganar o usuário com mensagens falsas (se passando por bancos, lojas, órgãos oficiais) para que ele clique em links maliciosos ou entregue dados pessoais em sites falsos.
- **Spear Phishing:** Phishing direcionado a um alvo específico.

### Pharming

Envenenamento de **DNS**.

- **Ação:** Redireciona o usuário para um site falso, mesmo que ele digite a URL correta (ex: [www.banco.com.br](<http://www.banco.com.br>)).
- **Mecanismo:** Altera o arquivo hosts local ou corrompe o servidor DNS.

### DoS e DDoS (Negação de Serviço)

- **DoS:** Um atacante sobrecarrega um servidor para torná-lo **indisponível**.
- **DDoS (Distribuído):** Vários computadores (Botnet) atacam o alvo simultaneamente. Esgota recursos (banda, processamento).

### Spoofing (Mascaramento/Falsificação)

Técnica para falsificar a identidade.

- **IP Spoofing:** Falsifica o endereço IP de origem.
- **E-mail Spoofing:** Falsifica o remetente do e-mail.

### Man-in-the-Middle (Homem no Meio)

O atacante intercepta a comunicação entre duas partes (ex: usuário e banco) sem que elas percebam, podendo ler ou alterar os dados.

### Defacement (Pichação)

Alteração visual/estética de uma página web (geralmente sites governamentais) para passar uma mensagem política ou por vandalismo.

### Força Bruta (Brute Force)

Tentativa e erro para descobrir senhas, testando todas as combinações possíveis.

### Hoax (Boato)

Mensagens alarmantes ou falsas espalhadas por e-mail/redes sociais (Correntes, Fake News).

### Fraude de Antecipação de Recursos (Advance Fee Fraud)

Golpe onde a vítima é induzida a pagar uma quantia adiantada com a promessa de receber um grande benefício futuro (ex: Golpe da Nigéria, Noiva Russa, Loteria).  
⸻  
**Tabela Resumo Simplificada (Para Memorização Rápida)**

| Termo                                         | Palavra-Chave / Ação Principal                |
| --------------------------------------------- | --------------------------------------------- |
| Vírus                                         | Precisa de hospedeiro + Execução + Cópia.     |
| Worm                                          | Automático + Rede + Consome banda.            |
| Bot                                           | Controle remoto + Zumbi.                      |
| Trojan                                        | Presente de grego + Executa ação oculta.      |
| Spyware                                       | Espião + Monitoramento.                       |
| Keylogger                                     | Teclado.                                      |
| Screenlogger                                  | Tela/Mouse (cliques).                         |
| Ransomware                                    | Criptografia + Resgate.                       |
| Rootkit                                       | Esconde + Kernel.                             |
| Backdoor                                      | Retorno + Porta dos fundos.                   |
| Phishing                                      | E-mail falso + Isca + Site clonado.           |
| Pharming                                      | DNS + Redirecionamento (mesmo com URL certa). |
| DoS/DDoS                                      | Indisponibilidade + Sobrecarga.               |
| Sniffer                                       | Monitora tráfego de rede.                     |

## Resumo: Microsoft Excel para Concursos

Este resumo aborda os principais pontos teóricos e práticos do Microsoft Excel, com foco nos itens de **maior incidência em provas** (especialmente bancas como FCC, CESPE/Cebraspe e FGV).  
⸻

### 1\. Conceitos Básicos e Interface

O Excel é um editor de **planilhas eletrônicas** composto por uma matriz de linhas e colunas.

- **Pasta de Trabalho (Workbook):** É o arquivo em si (extensão padrão **.xlsx**). Uma pasta pode conter várias planilhas.
- **Planilha (Worksheet):** É a grade onde trabalhamos.
- **Extensões Importantes:**- .xlsx: Padrão atual (sem macros).
    - .xlsm: Habilitado para macros.
    - .csv: Arquivo de texto separado por vírgulas (ou ponto e vírgula), sem formatação, usado para troca de dados entre sistemas.

**Limites (Versões atuais):**

- **Linhas:** 1\.048.576 (Identificadas por Números).
- **Colunas:** 16\.384 (Identificadas por Letras: A... Z, AA... XFD).

**Elementos da Tela:**

- **Barra de Fórmulas:** Exibe o conteúdo real da célula ativa.
- **Caixa de Nome:** Mostra o endereço da célula ativa ou nome de um intervalo selecionado.
- **Alça de Preenchimento:** Pequeno quadrado no canto inferior direito da seleção. Usado para copiar fórmulas ou criar sequências (progressões aritméticas, dias da semana, meses). ⸻

### 2\. Referências de Células (ALTA INCIDÊNCIA)

Entender como o Excel trata os endereços das células ao copiar e colar fórmulas é crucial.

1. **Referência Relativa (Ex: A1)**- Ajusta-se automaticamente conforme a nova posição ao ser copiada.
    - Se você copia =A1+1 uma linha para baixo, vira =A2+1.

2. **Referência Absoluta (Ex: ==A1==)**- **Não muda** ao ser copiada. O cifrão ($) "tranca" a linha e/ou a coluna.
    - Atalho para inserir cifrão: **F4**.

3. **Referência Mista (Ex: ==A1== ou ==A1==)**- $A1: Coluna travada, linha solta.
    - A$1: Coluna solta, linha travada.

> **Atenção:** Mover/Recortar (Ctrl+X) uma fórmula **nunca** altera as referências, mesmo que sejam relativas. Apenas Copiar/Colar altera.

⸻

### 3\. Operadores e Precedência

A ordem de cálculo segue a matemática, mas com atenção à sintaxe do Excel:

1. : (Dois pontos) → Intervalo ("até").
2. ; (Ponto e vírgula) → União ("e").
3. ^ (Exponenciação).
4. \* e / (Multiplicação e Divisão).
5. \+ e \- (Soma e Subtração).
6. & (Concatenação de texto).
7. =, \>, <, <> (Comparação). ⸻

### 4\. Funções Matemáticas e Estatísticas (ALTA INCIDÊNCIA)

### Soma e Contagem

- **=SOMA(A1:A5)**: Soma os valores do intervalo.
- **=CONT.NÚM(A1:A5)**: Conta quantas células contêm **números**.
- **=CONT.VALORES(A1:A5)**: Conta quantas células **não estão vazias** (números, textos, erros).
- **=CONT.VAZIO(A1:A5)**: Conta células vazias.

### Condicionais (Critérios)

- **=SOMASE(Intervalo; Critério; [Intervalo\_Soma])**: Soma valores que atendem a um critério. - *Ex:* =SOMASE(A1:A10; ">20"; B1:B10) (Verifica A, soma B).

- **=CONT.SE(Intervalo; Critério)**: Conta células que atendem a um critério. - *Ex:* =CONT.SE(A1:A10; "Aprovado").

- **=SOMASES(...)**: Permite múltiplos critérios. **Cuidado:** O intervalo da SOMA vem *primeiro* nesta função.

### Média e Posição

- **=MÉDIA(A1:A5)**: Média aritmética simples.
- **=MED(A1:A5)**: Mediana (valor central do conjunto).
- **=MODO(A1:A5)**: Moda (valor que mais se repete).
- **=MÁXIMO(A1:A5)**: Maior valor numérico.
- **=MÍNIMO(A1:A5)**: Menor valor numérico.
- **=MAIOR(A1:A5; k)**: Retorna o **k-ésimo** maior valor (ex: 2º maior, 3º maior).
- **=MENOR(A1:A5; k)**: Retorna o **k-ésimo** menor valor.

### Arredondamento

- **=ARRED(núm; dígitos)**: Arredonda seguindo regra matemática (>=5 sobe).
- **=TRUNCAR(núm; dígitos)**: Corta as casas decimais sem arredondar.
- **=INT(núm)**: Arredonda para o inteiro inferior mais próximo. ⸻

### 5\. Funções Lógicas (ALTÍSSIMA INCIDÊNCIA)

- **=SE(Teste\_Lógico; Valor\_se\_V; Valor\_se\_F)**: - Analisa uma condição. Se for verdadeira, retorna o primeiro valor; se falsa, retorna o segundo.
    - *Ex:* =SE(A1>=6; "Aprovado"; "Reprovado").

- **=E(Lógica1; Lógica2)**: Retorna VERDADEIRO apenas se **todas** as condições forem verdadeiras.
- **=OU(Lógica1; Lógica2)**: Retorna VERDADEIRO se **pelo menos uma** condição for verdadeira.

> **Dica:** É comum cair "SE aninhado" (um SE dentro de outro) ou SE com E/OU. Ex: =SE(E(A1>0; A1<10); "Válido"; "Inválido").

⸻

### 6\. Funções de Pesquisa e Referência (ALTÍSSIMA INCIDÊNCIA)

### PROCV (VLOOKUP)

Procura um valor na **primeira coluna** de uma matriz e retorna um valor na mesma linha de uma coluna especificada.

- **Sintaxe:** =PROCV(Valor\_Procurado; Matriz\_Tabela; Núm\_Índice\_Coluna; [Procura\_Intervalo])
- **Parâmetro Final:**- 0 ou FALSO: Correspondência **Exata** (mais usado em provas).
    - 1 ou VERDADEIRO: Correspondência Aproximada (lista deve estar classificada).

### Outras

- **PROCH:** Igual ao PROCV, mas procura na horizontal (primeira linha).
- **PROCX:** Versão mais nova e poderosa, procura em qualquer direção (substitui PROCV e PROCH).
- **ESCOLHER:** Retorna um valor de uma lista com base em um número índice. ⸻

### 7\. Funções de Texto e Data

- **=CONCATENAR(A1; " "; B1)** ou **=A1 & " " & B1**: Junta textos.
- **=ESQUERDA(Texto; [num\_caract])**: Extrai caracteres do início.
- **=DIREITA(Texto; [num\_caract])**: Extrai caracteres do fim.
- **=HOJE()**: Retorna a data atual (dinâmica).
- **=AGORA()**: Retorna data e hora atuais (dinâmica). ⸻

### 8\. Ferramentas e Recursos Avançados

- **Formatação Condicional:** Altera a aparência das células (cor, ícones, barras) automaticamente com base no seu valor (ex: valores duplicados, maiores que a média).
- **Filtros:** Permite exibir apenas linhas que atendam a critérios específicos.
- **Tabela Dinâmica (Pivot Table):** Ferramenta poderosa para resumir, analisar e agrupar grandes volumes de dados sem usar fórmulas complexas.
- **Validar Dados:** Restringe o tipo de dado que pode ser inserido numa célula (ex: criar uma lista suspensa).
- **Macros:** Automação de tarefas repetitivas. Utiliza linguagem **VBA**. Por segurança, geralmente vêm desabilitadas. ⸻

### 9\. Principais Erros no Excel

- **\#####**: A coluna é muito estreita para exibir o número ou data negativa.
- **\#DIV/0!**: Tentativa de divisão por zero.
- **\#NOME?**: Excel não reconhece o texto da fórmula (erro de digitação no nome da função).
- **\#VALOR!**: Tipo de argumento errado (ex: somar texto com número).
- **\#REF!**: Referência de célula inválida (geralmente após excluir uma célula usada na fórmula). ⸻

### 10\. Teclas de Atalho (Incidência Média)

- **F2:** Edita a célula ativa.
- **F4:** Repete última ação ou alterna referência absoluta/relativa ($) na fórmula.
- **CTRL + ;**: Insere a **Data** atual.
- **CTRL + :** (ou Ctrl + Shift + ;): Insere a **Hora** atual.
- **CTRL + T:** Seleciona **Tudo** (diferente do Word que é Ctrl+A em português).
- **CTRL + 1:** Abre janela de **Formatar Células**.
- **CTRL + PAGE DOWN / UP:** Alterna entre as planilhas (abas) da pasta.
- **ALT + =:** Insere a função **SOMA** automática.

Aqui está um resumo rico e detalhado do conteúdo do PDF sobre o **LibreOffice Calc**, focado nos pontos de maior incidência em provas de concurso e estruturado para facilitar a revisão.

## 1\. Conceitos Básicos e Visão Geral

O **LibreOffice Calc** é o software de planilha eletrônica do pacote LibreOffice. Ele é **gratuito**, de **código aberto** e multiplataforma (roda em Windows, Linux, macOS).

- **Formato de Arquivo Padrão:** ODF (*Open Document Format*).
- **Extensão Padrão do Calc:** **.ODS** (*Open Document Spreadsheet*). - *Nota:* O Calc abre e salva formatos do Excel (.xls, .xlsx), CSV e HTML.

- **Exportação:** Possui funcionalidade nativa para exportar como **PDF**.

### Estrutura da Planilha

- **Célula:** Interseção de uma coluna (Letras: A, B, C...) e uma linha (Números: 1, 2, 3...). Ex: A1.
- **Limites:**- Máximo de Linhas: **1\.048.576**.
    - Máximo de Colunas: **1\.024** (a última é AMJ). ⸻

## 2\. Interface Gráfica

A interface segue o padrão clássico de menus e barras de ferramentas.

- **Barra de Fórmulas:** Exibe o conteúdo da célula ativa (dados ou a fórmula por trás do resultado). **Não pode ser flutuante** (é fixa). - *Caixa de Nome:* Mostra a referência da célula ativa (ex: A1).

- **Barra de Status:** Localizada na parte inferior, permite alterar o zoom e visualizar informações rápidas (soma, média) de células selecionadas.
- **Guia de Planilhas:** Abas na parte inferior para navegar entre diferentes planilhas de um mesmo arquivo. ⸻

## 3\. Fórmulas e Operadores (Alta Incidência)

Toda fórmula no Calc deve começar com o sinal de **igualdade (=)**.

**Operadores Aritméticos**

| Operador      | Função        | Exemplo       |
| ------------- | ------------- | ------------- |
| ^             | Exponenciação | =3^2 (9)      |
| \*            | Multiplicação | =3\*3 (9)     |
| /             | Divisão       | =15/3 (5)     |
| \+            | Adição        | =3+3 (6)      |
| \-            | Subtração     | =3-1 (2)      |
| %             | Porcentagem   | =20% (0,2)    |

### Operadores de Referência (Muito Cobrado)

- **Dois pontos (:):** Indica um **intervalo** ("até"). - Ex: A1:A5 (Envolve A1, A2, A3, A4 e A5).

- **Ponto e vírgula (;):** Indica **união/separação** ("e"). - Ex: A1;A5 (Envolve apenas a célula A1 e a célula A5).

### Operadores de Comparação

Retornam VERDADEIRO ou FALSO.

- = (Igual)
- \> (Maior), < (Menor)
- \>= (Maior ou igual), <= (Menor ou igual)
- <> (Diferente)

### Operador de Texto

- & (E comercial): Concatena (junta) textos. Ex: ="Ouro" & "Preto" resulta em "OuroPreto".

### Precedência de Operadores

A ordem de cálculo é crucial:

1. Operadores de referência (:, ;)
2. Negação (\-)
3. Porcentagem (%)
4. Exponenciação (^)
5. Multiplicação e Divisão (\*, /)
6. Adição e Subtração (\+, \-)
7. Concatenação (&)
8. Comparação (=, <, \>) ⸻

## 4\. Referências de Células (Essencial)

O comportamento das fórmulas ao serem copiadas e coladas (ou arrastadas pela **Alça de Preenchimento**) depende do tipo de referência.

### Tipos de Referência

1. **Relativa (Ex: A1):** A referência **muda** conforme a fórmula é movida. Se você copiar =A1+1 da célula B1 para B2, ela vira =A2+1.
2. **Absoluta (Ex: ==A1==):** A referência é **fixa**. O cifrão ($) "congela" a linha e a coluna. Ao copiar, ela não muda.
3. **Mista (Ex: ==A1== ou ==A1==):**- $A1: Coluna fixa, linha relativa.
    - A$1: Coluna relativa, linha fixa.

### Referência Externa (Outras Planilhas/Arquivos)

- **Mesmo arquivo:** =Planilha2.A1 (Note o **ponto** . separando o nome da planilha da célula).
- **Outro arquivo:** ='file:///caminho/arquivo.ods'#Planilha.A1 (Usa o \#).

### Alça de Preenchimento

O quadrado pequeno no canto inferior direito da seleção.

- **Arrastar Números:** Se selecionar apenas 1 número e arrastar, ele repete (se segurar CTRL, incrementa). Se selecionar 2 números (ex: 1 e 3) e arrastar, ele cria uma **Progressão Aritmética** (1, 3, 5, 7...).
- **Arrastar Fórmulas:** Copia a lógica ajustando as referências relativas. ⸻

## 5\. Principais Funções (O que mais cai)

A sintaxe geral é =NOME.DA.FUNÇÃO(Argumentos).

### Funções Matemáticas e Estatísticas

- **=SOMA(A1:A5)**: Soma os valores do intervalo.
- **=MÉDIA(A1:A5)**: Calcula a média aritmética.
- **=MED(A1:A5)**: Retorna a **Mediana** (o valor central do conjunto).
- **=MODO(A1:A5)**: Retorna a **Moda** (o valor que mais se repete).
- **=MÍNIMO(A1:A5)** / **=MÁXIMO(A1:A5)**: Menor e maior valor.
- **=MENOR(Intervalo; k)** / **=MAIOR(Intervalo; k)**: Retorna o k-ésimo menor ou maior valor (ex: o 2º maior).
- **=CONT.NÚM(Intervalo)**: Conta quantas células têm números.
- **=CONT.VALORES(Intervalo)**: Conta quantas células **não estão vazias**.
- **=ARRED(Número; Dígitos)**: Arredonda um número (>=5 sobe, <5 mantém). - Se o dígito for negativo, arredonda à esquerda da vírgula (dezenas, centenas).

- **=TRUNCAR(Número)**: Corta as casas decimais sem arredondar.
- **=MOD(Dividendo; Divisor)**: Retorna o **Resto** da divisão.

### Funções Condicionais (Alta Incidência)

- **=SE(Teste\_Lógico; Valor\_se\_Verdadeiro; Valor\_se\_Falso)**: - Ex: =SE(A1>=7; "Aprovado"; "Reprovado").

- **=SOMASE(Intervalo; Critério; [Intervalo\_Soma])**: Soma apenas as células que atendem a um critério. - Ex: =SOMASE(A1:A10; ">10").

- **=CONT.SE(Intervalo; Critério)**: Conta quantas células atendem ao critério.

### Funções de Pesquisa e Referência

- **=PROCV(Valor\_Procurado; Matriz; Índice\_Coluna; [Ordenado])**: - Procura um valor na **primeira coluna** vertical de uma matriz e retorna o valor na mesma linha de uma coluna especificada.
    - O último argumento 0 ou FALSO indica busca exata.

- **=PROCH(...)**: Similar ao PROCV, mas procura na primeira **linha** (Horizontal).

### Funções de Texto e Data

- **=CONCATENAR(Texto1; Texto2)**: Junta textos.
- **=ESQUERDA(Texto; n)** / **=DIREITA(Texto; n)**: Extrai caracteres do início ou fim.
- **=HOJE()**: Retorna a data atual (dinâmica).
- **=AGORA()**: Retorna a data e hora atuais (dinâmica). ⸻

## 6\. Principais Atalhos de Teclado

- **F2:** Edita a célula ativa.
- **F5:** Navegador.
- **F9:** Recalcula fórmulas.
- **Ctrl + 1:** Formatar Células.
- **Ctrl + Home:** Vai para a célula A1.
- **Ctrl + End:** Vai para a última célula com dados.
- **Ctrl + Page Up / Page Down:** Alterna entre as planilhas (abas).
- **Shift + F3:** Assistente de Funções. ⸻

## 7\. Dicas Finais para Prova

1. **Diferença SOMA vs SOMASE:** SOMA soma tudo; SOMASE soma apenas o que passar no teste.
2. **Erro #NOME?:** Geralmente erro de digitação no nome da função.
3. **Erro #DIV/0!:** Tentativa de divisão por zero.
4. **Erro #VALOR!:** Tipo de argumento errado (ex: somar texto com número).
5. **Referência Circular:** Quando uma fórmula refere-se à própria célula onde está escrita (direta ou indiretamente).
6. **PROCV:** Lembre-se que ele **sempre** procura na primeira coluna da matriz selecionada. Se o dado procurado estiver na coluna B e a matriz começar em A, não funcionará.

## Resumo: Microsoft Word para Concursos

### 1\. Conceitos Iniciais e Visão Geral

O **Microsoft Word** é um processador de texto (e não apenas um editor). Diferente de editores simples como o Bloco de Notas (que manipula apenas texto puro .txt), o Word permite formatações complexas, inserção de objetos gráficos e automatizações.

- **Extensões de Arquivo:**- **.docx**: Padrão a partir do Word 2007 (baseado em XML, mais leve e seguro). Não suporta macros.
    - **.docm**: Documento habilitado para Macros.
    - **.dotx**: Modelo de documento (template).
    - **.pdf**: O Word (versões recentes) consegue abrir e editar PDFs nativamente. ⸻

### 2\. Interface Gráfica

A interface é composta por faixas e barras essenciais para a navegação e edição.

- **Barra de Ferramentas de Acesso Rápido:** Localizada no canto superior esquerdo. É personalizável. Por padrão contém: Salvar, Desfazer e Refazer.
- **Barra de Status:** Parte inferior. Exibe contagem de palavras, número da página, idioma de revisão, zoom e atalhos de modos de exibição.
- **Faixa de Opções (Ribbon):** Organiza as funcionalidades em **Guias**, **Grupos** e **Botões de Comando**. - *Atalho:* CTRL + F1 (Minimizar/Maximizar a Faixa). ⸻

### 3\. Principais Guias e Comandos (Foco no que cai em prova)

### 3\.1 Guia ARQUIVO (Modo Backstage)

Aqui gerencia-se o arquivo, não o conteúdo do texto.

- **Informações:** Exibe metadados (autor, tamanho, data de criação).
- **Proteger Documento:** Permite **Criptografar com Senha**, restringir edição ou marcar como final.
- **Salvar (CTRL + B) vs Salvar Como (F12):**- *Salvar:* Atualiza o arquivo atual.
    - *Salvar Como:* Cria uma cópia, muda o nome, local ou extensão (ex: salvar como PDF).

### 3\.2 Guia PÁGINA INICIAL (Home) - Altíssima Incidência

Contém os comandos mais utilizados de formatação.

- **Grupo Área de Transferência:**- **Pincel de Formatação (CTRL + SHIFT + C copia / CTRL + SHIFT + V cola):** Copia apenas a *formatação* (cor, fonte, tamanho) de um texto para outro. - *Dica:* Clique duplo no pincel permite aplicar a formatação múltiplas vezes.

    - **Recortar (CTRL + X)** vs **Copiar (CTRL + C)**: Recortar remove da origem; Copiar mantém.

- **Grupo Fonte:**- Negrito (CTRL + N), Itálico (CTRL + I), Sublinhado (CTRL + S).
    - **Subscrito (X₂)** e **Sobrescrito (X²)**.
    - **Maiúsculas e Minúsculas (SHIFT + F3):** Alterna entre caixa alta, baixa e primeira letra maiúscula.

- **Grupo Parágrafo:**- **Marcadores e Numeração:** Listas simples ou de vários níveis.
    - **Alinhamentos:** Esquerda (CTRL + Q), Centralizado (CTRL + E), Direita (CTRL + G), Justificado (CTRL + J).
    - \**Mostrar Tudo (==¶== ou ==CTRL + *==):** Exibe caracteres não imprimíveis (espaços, quebras de parágrafo, tabulações). **MUITO COBRADO.**

- **Grupo Edição:**- **Localizar (CTRL + L)**: Busca texto.
    - **Substituir (CTRL + U)**: Busca e troca termos.

### 3\.3 Guia INSERIR - Altíssima Incidência

Utilizada para adicionar elementos ao texto.

- **Páginas:** Folha de Rosto, Página em Branco. - **Quebra de Página (CTRL + ENTER):** Joga o cursor para o início da próxima página imediatamente.

- **Tabelas:** Criação e formatação de tabelas. É possível desenhar ou converter texto em tabela.
- **Ilustrações:**- **SmartArt:** Elementos gráficos para processos, hierarquias (organogramas), ciclos, etc.
    - **Instantâneo:** Tira um "print" de janelas abertas.

- **Cabeçalho e Rodapé:** Repete informações no topo/base de todas as páginas. - **Número de Página:** Insere paginação automática.

- **Links:**- **Hiperlink (CTRL + K):** Link para web, e-mail ou local no documento.
    - **Indicador:** Marca um ponto específico no texto para referência futura.
    - **Referência Cruzada:** Link dinâmico para itens dentro do documento (ex: "ver Figura 2").

- **Texto:**- **Letra Capitular:** Letra grande no início do parágrafo (estilo jornal).

- **Símbolos:** Equações matemáticas e caracteres especiais.

### 3\.4 Guia DESIGN

Focada na estética global do documento.

- **Temas:** Conjunto de cores, fontes e efeitos.
- **Plano de Fundo da Página:**- **Marca D'água:** Texto ou imagem "fantasma" ao fundo (ex: "Confidencial").

### 3\.5 Guia LAYOUT (antiga Layout da Página) - Alta Incidência

Configurações estruturais da página.

- **Configurar Página:**- **Margens:** Espaço entre a borda e o texto.
    - **Orientação:** Retrato (vertical) ou Paisagem (horizontal).
    - **Tamanho:** A4, Carta, Ofício, etc.
    - **Colunas:** Divide o texto em colunas jornalísticas.
    - **Quebras (Breaks) - PONTO CRÍTICO:**- *Quebra de Página:* Apenas muda de página.
        - *Quebra de Seção:* Permite formatações diferentes no mesmo documento (ex: uma página em retrato e outra em paisagem; numeração diferente).

- **Parágrafo:** Configura recuos (indentação) e espaçamentos (antes e depois) de forma precisa.

### 3\.6 Guia REFERÊNCIAS

Essencial para trabalhos acadêmicos e longos.

- **Sumário:** Cria índice automático baseados nos Estilos de Título.
- **Notas de Rodapé (ALT + CTRL + F):** Explicação no fim da página.
- **Notas de Fim (ALT + CTRL + D):** Explicação no fim do documento.
- **Legendas:** Para figuras e tabelas.

### 3\.7 Guia CORRESPONDÊNCIAS

- **Mala Direta:** Cria documentos em massa (cartas, etiquetas) mesclando um documento padrão com uma base de dados (lista de nomes/endereços).

### 3\.8 Guia REVISÃO - Média/Alta Incidência

Ferramentas de correção e trabalho em equipe.

- **Revisão de Texto:**- **Ortografia e Gramática (F7):** Verifica erros. (Vermelho = Ortografia, Azul = Gramática/Contexto).
    - **Dicionário de Sinônimos (SHIFT + F7).**

- **Controle (Track Changes) - PONTO CRÍTICO:**- **Controlar Alterações (CTRL + SHIFT + E):** Registra tudo que é inserido, deletado ou formatado. Fundamental para revisão colaborativa.

- **Comentários:** Notas à margem que não alteram o texto.

### 3\.9 Guia EXIBIR (View)

Como o usuário vê o documento na tela (não afeta necessariamente a impressão).

- **Modos de Exibição:**- *Layout de Impressão:* Padrão. Mostra como sairá no papel.
    - *Modo de Leitura:* Otimiza para leitura em tela cheia.
    - *Layout da Web:* Como se fosse uma página HTML.
    - *Estrutura de Tópicos:* Mostra a hierarquia dos títulos.
    - *Rascunho:* Simplificado, sem imagens/cabeçalhos.

- **Mostrar:** Régua (ajuste manual de margens/tabulação), Linhas de Grade, Painel de Navegação.
- **Macros:** Automatização de tarefas repetitivas. ⸻

### 4\. Conceitos Avançados e Contextuais

- **Guias de Contexto:** Aparecem apenas quando um objeto específico é selecionado. - *Ex:* Ao clicar em uma imagem, surge a guia **Formatar** (Ferramentas de Imagem). Ao clicar em uma tabela, surgem **Design** e **Layout** (Ferramentas de Tabela).

- **Seleção de Texto (Mouse):**- 1 clique na margem esquerda: Seleciona a linha.
    - 2 cliques na palavra: Seleciona a palavra.
    - 3 cliques no parágrafo (ou na margem): Seleciona o parágrafo (ou documento todo, dependendo da versão/local).
    - CTRL \+ clique na frase: Seleciona o período (até o ponto final).
    - ALT \+ arraste do mouse: Seleção vertical (bloco retangular). ⸻

### 5\. Principais Atalhos de Teclado (Versão PT-BR)

*Decorar estes atalhos é essencial para a aprovação.*

- **Gestão de Arquivos:**- CTRL + A: **A**brir.
    - CTRL + O: N**o**vo.
    - CTRL + B: Salvar (**B**ackup/Bombeiro).
    - CTRL + P: Imprimir (**P**rint).
    - CTRL + W: Fechar documento.
    - F12: Salvar Como.

- **Edição e Área de Transferência:**- CTRL + Z: Desfazer.
    - CTRL + R ou CTRL + Y: Refazer.
    - CTRL + C / X / V: Copiar / Recortar / Colar.
    - CTRL + T: Selecionar **T**udo.

- **Formatação de Texto:**- CTRL + N: **N**egrito.
    - CTRL + I: **I**tálico.
    - CTRL + S: **S**ublinhado.
    - CTRL + [ ou ]: Diminuir/Aumentar fonte.
    - SHIFT + F3: Alternar maiúsculas/minúsculas.

- **Alinhamento:**- CTRL + Q: Es**q**uerda.
    - CTRL + E: C**e**ntralizado.
    - CTRL + G: Direita (mnemônico: de **G**ireita - erro proposital para lembrar).
    - CTRL + J: **J**ustificado.

- **Busca:**- CTRL + L: **L**ocalizar.
    - CTRL + U: S**u**bstituir.
    - CTRL + K: Hyperlin**k**.

Aqui está um resumo detalhado e rico em formatação Markdown, focado nos pontos de maior incidência em provas de concurso, baseado no material fornecido.

## Resumo: LibreOffice Writer

O **LibreOffice Writer** é um processador de texto de código aberto (software livre), multiplataforma (Windows, Linux, Mac) e gratuito. Ele é a principal alternativa ao Microsoft Word em editais que não exigem softwares proprietários.

### 1\. Conceitos Básicos e Formatos

- **Formato Padrão:** O LibreOffice utiliza o padrão **ODF** (*Open Document Format*).
- **Extensão Nativa:** .odt (*Open Document Text*).
- **Compatibilidade:** Abre e salva arquivos do MS Word (.doc, .docx), além de HTML, RTF, e TXT.
- **Exportação:** Possui recurso nativo para **Exportar como PDF** e também **EPUB**. ⸻

### 2\. Interface Gráfica

A interface é composta por diversas barras que podem ser fixas ou flutuantes.

- **Barra de Títulos:** Exibe o nome do arquivo. (Padrão: *Sem título X*).
- **Barra de Menus:** Acesso a todas as funcionalidades (Arquivo, Editar, Exibir, etc.).
- **Barra de Ferramentas (Padrão e Formatação):** Atalhos para as funções mais usadas (Salvar, Negrito, Alinhar).
- **Barra Lateral:** Localizada à direita, contém painéis para Propriedades, Página, Estilos, Galeria e Navegador.
- **Barra de Status:** Localizada na parte inferior. Exibe: - Número da página.
    - **Contagem de palavras e caracteres**.
    - Estilo da página.
    - Idioma (para correção ortográfica).
    - **Modo de Inserção/Sobrescrever** (Alternado pela tecla INSERT).
    - **Zoom** e Layout de visualização (Página única, múltiplas páginas). ⸻

### 3\. Principais Menus e Funcionalidades (Foco em Provas)

Aqui estão os itens com maior incidência de cobrança, organizados por Menu.

### Menu Arquivo (File)

Foca na manipulação do arquivo como um todo.

- **Salvar (CTRL + S):** Salva o documento.
- **Salvar Como (CTRL + SHIFT + S):** Salva uma cópia com outro nome ou formato.
- **Exportar como PDF:** Recurso nativo muito cobrado. Permite gerar um PDF (não editável facilmente) preservando a formatação visual.
- **Assinaturas Digitais:** Permite assinar o documento com certificado digital para garantir integridade e autenticidade.
- **Imprimir (CTRL + P):** Permite configurar impressão de páginas específicas (ex: 1;5 imprime as páginas 1 e 5; 1-5 imprime de 1 a 5).

### Menu Editar (Edit)

Comandos de edição e alteração de conteúdo.

- **Localizar e Substituir (CTRL + H):** *Alta Incidência*. Permite buscar termos e substituí-los. Diferente do Word (que usa Ctrl+L/U), no Writer usa-se **Ctrl+H**.
- **Registrar Alterações (Track Changes):** Permite revisar o documento, aceitando ou rejeitando modificações feitas por outros usuários.
- **Modo de Seleção:** Permite alternar para seleção de **Bloco** (seleção vertical de texto), útil para copiar colunas de dados.

### Menu Exibir (View)

Controla como o usuário vê o documento na tela.

- **Caracteres Não Imprimíveis (CTRL + F10):** *Alta Incidência*. Exibe marcas de parágrafo (¶), espaços (pontos) e tabulações (setas).
- **Limites do Texto:** Exibe uma linha cinza ao redor da área digitável (margens).
- **Navegador (F5):** Ferramenta poderosa para navegar rapidamente por títulos, tabelas, imagens e páginas do documento.
- **Tela Inteira (CTRL + SHIFT + J):** Maximiza a visualização.

### Menu Inserir (Insert)

Para adicionar elementos ao texto.

- **Quebras:**- **Quebra de Página (CTRL + ENTER):** Joga o cursor para a próxima página.
    - **Quebra de Linha (SHIFT + ENTER):** Pula linha sem criar novo parágrafo.

- **Cabeçalho e Rodapé:** Áreas nas margens superior e inferior que se repetem nas páginas (vinculadas ao Estilo de Página).
- **Campos:** Inserir número de página, data, hora, autor.
- **Hiperlink (CTRL + K):** Links para web, e-mail ou partes do documento.
- **FontWork:** Equivalente ao *WordArt* do Office. Cria textos artísticos.
- **Figuras e Gráficos:** Importação de imagens e criação de gráficos simples.

### Menu Formatar (Format)

Formatação visual do texto e da página.

- **Texto e Parágrafo:** Alinhamentos, recuos, espaçamentos.
- **Estilo de Página:** Onde se configura **Margens** e **Orientação** (Retrato/Paisagem). *Atenção: No Word, isso fica em Layout, no Writer fica em Formatar > Estilo de Página.*
- **Colunas:** Divide o texto em colunas jornalísticas.
- **Marcadores e Numeração:** Listas de itens.
- **Limpar Formatação Direta (CTRL + M):** Remove negrito, itálico, fontes, retornando ao estilo padrão.

### Menu Estilos (Styles)

Gerenciamento de estilos (Títulos, Corpo de texto).

- Essencial para criar sumários automáticos.
- Atalho para gerenciar estilos: **F11**.

### Menu Tabela (Table)

- Inserir Tabela (**CTRL + F12**).
- **Fórmulas:** Tabelas no Writer aceitam fórmulas simples (Soma, Média) iniciadas com =, similar ao Excel/Calc. Atalho da barra de fórmulas: **F2**.

### Menu Ferramentas (Tools)

Funções utilitárias e de correção.

- **Ortografia (F7):** Verifica erros ortográficos.
- **Contagem de Palavras:** Exibe estatísticas de palavras e caracteres (com e sem espaço).
- **Autocorreção:** Configura substituições automáticas (ex: digitar (c) vira ©).
- **Mala Direta:** Assistente para criar cartas/e-mails em massa personalizados.
- **Opções:** Configurações gerais do programa (dados do usuário, caminhos, memória). ⸻

### 4\. Atalhos de Teclado (Essenciais)

O LibreOffice possui atalhos que diferem do Microsoft Word (que geralmente usa termos em português para os atalhos). O Writer tende a seguir o padrão internacional (Inglês).

| Ação                 | LibreOffice Writer   | MS Word (PT-BR)      |
| -------------------- | -------------------- | -------------------- |
| Abrir                | CTRL + O (Open)      | CTRL + A             |
| Novo                 | CTRL + N (New)       | CTRL + O             |
| Salvar               | CTRL + S (Save)      | CTRL + B             |
| Salvar Como          | CTRL + SHIFT + S     | F12                  |
| Imprimir             | CTRL + P             | CTRL + P             |
| Selecionar Tudo      | CTRL + A (All)       | CTRL + T             |
| Localizar/Substituir | CTRL + H             | CTRL + L / U         |
| Negrito              | CTRL + B (Bold)      | CTRL + N             |
| Itálico              | CTRL + I (Italic)    | CTRL + I             |
| Sublinhado           | CTRL + U (Underline) | CTRL + S             |
| Refazer              | CTRL + Y             | CTRL + R (ou Y)      |
| Centralizar          | CTRL + E             | CTRL + E             |
| Justificar           | CTRL + J             | CTRL + J             |
| Alinhar à Esquerda   | CTRL + L (Left)      | CTRL + Q             |
| Alinhar à Direita    | CTRL + R (Right)     | CTRL + G             |
| Limpar Formatação    | CTRL + M             | CTRL + Espaço        |

⸻

### 5\. Seleção de Texto Avançada

- **Duplo clique:** Seleciona a **palavra**.
- **Triplo clique:** Seleciona a **frase** inteira.
- **Quádruplo clique:** Seleciona o **parágrafo** inteiro.
- **Segurar ALT + Seleção com Mouse:** Realiza seleção vertical (em bloco/coluna) do texto.
- **Segurar CTRL + Seleção:** Permite selecionar múltiplos trechos de texto não contíguos. ⸻

### 6\. Dicas Finais para Prova

1. **Ícones:** Conheça os ícones de "Exportar PDF", "Ortografia (ABC com visto)", "Caracteres não imprimíveis (¶)" e "Pincel de Formatação".
2. **Fórmulas:** Lembre-se que tabelas no Writer aceitam fórmulas básicas (Menu Tabela > Fórmula ou F2).
3. **Comparação:** As bancas adoram confundir atalhos do Word com os do Writer (ex: Salvar é CTRL+S no Writer, mas CTRL+B no Word).
4. **Símbolos:** A opção de inserir caracteres especiais (símbolos) fica no Menu Inserir.

## Resumo: Microsoft PowerPoint para Concursos

Este resumo aborda os principais tópicos do Microsoft PowerPoint, focando nos itens de **alta incidência** em provas, conforme sinalizado no material base. O conteúdo abrange desde a interface básica até guias específicas e atalhos essenciais.  
⸻

### 1\. Visão Geral e Conceitos Básicos

O PowerPoint é um editor de apresentações da suíte Microsoft Office.

- **Extensão Padrão:** .pptx (apresentação editável).
- **Extensão de Apresentação:** .ppsx (executa diretamente a apresentação).
- **Extensão de Modelo:** .potx (salva layout, fontes e estilos para reuso).
- **Compatibilidade:** Disponível para Windows, MacOS, Android e iOS. **Não possui versão nativa para Linux.**

> **Novidades Recentes (2013/2016/2019):**

- **Modo de Exibição do Apresentador:** Aprimorado para mostrar notas em um monitor e slides no outro automaticamente.
- **Zoom de Resumo:** Permite navegar não linearmente entre seções.
- **Transição Transformar (Morph):** Cria animações suaves entre slides similares.
- **Diga-me o que você deseja fazer:** Caixa de pesquisa de ferramentas (Alt + Q). ⸻

### 2\. Interface Gráfica

A interface é composta por elementos fundamentais para a navegação e edição:

- **Barra de Ferramentas de Acesso Rápido:** Localizada no topo esquerdo (Salvar, Desfazer, Refazer). É personalizável.
- **Faixa de Opções (Ribbon):** Organizada em **Guias**\ > **Grupos**\ > **Botões/Comandos**. - *Dica:* Pode ser ocultada/exibida com CTRL + F1.

- **Painel de Slides:** À esquerda, mostra miniaturas para navegação e reordenação.
- **Painel de Anotações (Alta Incidência):** Área abaixo do slide para inserir notas do orador. Estas notas **não aparecem** para o público durante a apresentação padrão, apenas no Modo do Apresentador ou se impressas.
- **Barra de Status:** Rodapé com zoom, número do slide e atalhos de visualização. ⸻

### 3\. Principais Guias (Faixa de Opções)

### 🏠 Guia Página Inicial (Incidência: ALTÍSSIMA)

Contém os comandos mais utilizados.

- **Área de Transferência:** Colar, Recortar, Copiar e **Pincel de Formatação**.
- **Slides:**- **Novo Slide (CTRL + M):** Insere um novo slide.
    - **Layout:** Altera o layout do slide atual (ex: Título e Conteúdo, Duas Partes).
    - **Redefinir:** Volta a formatação do slide para o padrão do original.

- **Fonte e Parágrafo:** Formatação de texto, alinhamento, marcadores e numeração.
- **Desenho:** Inserção rápida de formas e organização de objetos.

### 🖼️ Guia Inserir (Incidência: Média)

Tudo o que se coloca *dentro* do slide.

- **Tabelas e Imagens:** Inclui o recurso **Instantâneo** (print screen de janelas abertas).
- **Ilustrações:** Formas, Ícones, Modelos 3D e **SmartArt** (organogramas, diagramas).
- **Links:** Hiperlink (CTRL + K) e Ação.
- **Texto:** Caixa de Texto, Cabeçalho e Rodapé, WordArt, Data e Hora.
- **Mídia:** Vídeo, Áudio e Gravação de Tela.

### 🎨 Guia Design (Incidência: Média)

Trata da estética global.

- **Temas:** Conjunto de cores, fontes e efeitos.
- **Variantes:** Variações do tema escolhido.
- **Tamanho do Slide:** Padrão (4:3) ou Widescreen (16:9).
- **Ideias de Design:** Sugestões automáticas de layout (requer internet).

### 🔁 Guia Transições (Incidência: ALTA)

Efeitos visuais que ocorrem na **passagem de um slide para outro**.

- **Intervalo:** Define som, duração e **como avançar** (ao clicar com o mouse ou automaticamente após tempo 'X').
- *Exemplos:* Esmaecer, Empurrão, Transformar.

### ✨ Guia Animações (Incidência: ALTA)

Efeitos visuais aplicados a **objetos dentro do slide** (texto, imagens).

- **Tipos de Animação:**1. 🟢 **Entrada:** Objeto surge no slide.
    2. 🟡 **Ênfase:** Chama atenção para objeto já presente (ex: pulsar, mudar cor).
    3. 🔴 **Saída:** Objeto desaparece do slide.
    4. 〰️ **Caminho de Animação:** Move o objeto por uma trajetória.

- **Painel de Animação:** Gerencia a ordem e tempo das animações.
- **Pincel de Animação (ALT + SHIFT + C):** Copia o efeito de um objeto para outro.
- **Disparar (Trigger):** A animação ocorre apenas ao clicar em um objeto específico.

### 📺 Guia Apresentação de Slides (Incidência: ALTA)

Configurações da exibição final.

- **Iniciar Apresentação:**- Do Começo: F5
    - Do Slide Atual: SHIFT + F5
    - Apresentação Personalizada: Cria uma seleção de slides para exibir (sem excluir os outros).

- **Configurar:**- Ocultar Slide: Não aparece na apresentação, mas continua no arquivo.
    - Testar Intervalos: Grava o tempo gasto em cada slide.

- **Monitores:** Configura o **Modo de Exibição do Apresentador**.

### 👁️ Guia Exibir (Incidência: ALTA)

Define como você vê a área de trabalho.

- **Modos de Exibição:**- **Normal:** Edição padrão (slides + miniaturas).
    - **Estrutura de Tópicos:** Foca no texto dos slides.
    - **Classificação de Slides:** Exibe apenas miniaturas (ótimo para reordenar).
    - **Anotações:** Visualiza como ficará a impressão com notas.
    - **Modo de Leitura:** Tela cheia, mas com controles de janela.

- **Modos Mestres (Slide Mestre):**- O **Slide Mestre** controla a aparência de **toda** a apresentação (logotipo, fontes, fundo). Alterou no Mestre, altera em todos os slides baseados nele.

- **Mostrar:** Régua, Linhas de Grade e Guias. ⸻

### 4\. Principais Atalhos de Teclado (Português)

Os atalhos são itens frequentes de cobrança ("decoreba").

| Atalho                                   | Função                                   |
| ---------------------------------------- | ---------------------------------------- |
| CTRL + M                                 | Inserir Movo Slide                       |
| CTRL + N                                 | Negrito (No Word também)                 |
| CTRL + D                                 | Duplicar slide ou objeto selecionado     |
| F5                                       | Iniciar apresentação do começo           |
| SHIFT + F5                               | Iniciar apresentação do slide atual      |
| ESC                                      | Encerrar apresentação                    |
| CTRL + K                                 | Inserir Hiperlink                        |
| CTRL + L                                 | Localizar                                |
| CTRL + U                                 | Substituir                               |
| F7                                       | Verificar Ortografia                     |
| SHIFT + F9                               | Exibir/Ocultar Linhas de Grade           |
| E ou . (Ponto)                           | Tela Preta (durante apresentação)        |
| C ou , (Vírgula)                         | Tela Clara/Branca (durante apresentação) |

⸻

### 5\. Pontos de Atenção (Dicas de Ouro)

1. **Animação vs. Transição:** Transição é **entre slides**. Animação é **nos objetos** do slide.
2. **Slide Mestre:** É a ferramenta para padronização. Se a questão fala em "inserir um logotipo em todos os slides de uma vez", a resposta é **Slide Mestre**.
3. **Impressão:** É possível imprimir slides (1, 2, 3, 4, 6, 9 por página), folhetos, anotações ou estrutura de tópicos.
4. **Área de Transferência:** O PowerPoint permite colar especial, mas as opções variam (Imagem, Texto não formatado, etc.).
5. **SmartArt:** Recurso para criar diagramas visuais (processos, ciclos, hierarquias) rapidamente a partir de listas de texto.

## Resumo: LibreOffice Impress

### 1\. Conceitos Básicos e Visão Geral

O **LibreOffice Impress** é a ferramenta de apresentação da suíte LibreOffice, equivalente ao Microsoft PowerPoint. É um software livre, de código aberto e gratuito.

- **Formato Nativo:** O padrão é o **ODF** (Open Document Format). A extensão específica do Impress é **.odp** (Open Document Presentation).
- **Modelos:** A extensão para modelos de apresentação é **.otp**.
- **Compatibilidade:** É capaz de abrir e salvar formatos do Microsoft Office (.ppt, .pptx, .pps).
- **Exportação:** Possui recurso nativo para exportar como **PDF** e diversos formatos de imagem (HTML, SWF, BMP, GIF, JPEG, PNG, SVG, TIF). - *Atenção:* O Impress exporta para PDF, mas nativamente não edita PDFs como se fossem documentos de texto comuns (embora o LibreOffice Draw possa abrir PDFs).

### 2\. Interface Gráfica

A interface é composta por barras e painéis que podem ser exibidos ou ocultados (Menu *Exibir*):

- **Barra de Títulos:** Exibe o nome do arquivo (padrão "Sem título X").
- **Barra de Menu:** Acesso a todos os comandos (Arquivo, Editar, Exibir, etc.).
- **Barra Lateral:** Localizada à direita, possui 7 seções essenciais: 1. **Propriedades:** Formato, orientação, plano de fundo.
    2. **Transição de Slides:** Efeitos na passagem de um slide para outro.
    3. **Animação:** Efeitos em objetos dentro do slide.
    4. **Slides Mestres:** Seleção de estilos de página.
    5. **Estilos:** Gerenciamento de estilos gráficos.
    6. **Galerias:** Inserção de objetos/clipart.
    7. **Navegador:** Movimentação rápida entre slides e objetos.

- **Painel de Slides:** Fica à esquerda, mostrando miniaturas. Permite ações rápidas como duplicar, excluir, renomear e **ocultar slides** (slides ocultos não aparecem na apresentação).
- **Barra de Status:** Rodapé da janela, mostra zoom, posição do cursor, assinatura digital e se o arquivo foi alterado.

### 3\. Modos de Visualização (Área de Trabalho)

O Impress oferece 5 modos principais de visualização (acessíveis pelo Menu *Exibir*), cada um com um propósito:

1. **Normal:** O principal modo para edição e design dos slides.
2. **Estrutura de Tópicos:** Mostra apenas o **texto** dos slides em formato de lista numerada. *Imagens e caixas de texto fora do padrão não aparecem aqui.*
3. **Notas:** Permite adicionar anotações para o apresentador (não são vistas pelo público na projeção).
4. **Folheto:** Configura o layout para impressão (ex: imprimir 1, 2, 3, 4, 6 ou 9 slides por página).
5. **Classificador de Slides:** Exibe todas as miniaturas para facilitar a reordenação e visão geral.

### 4\. Tópicos de Alta Incidência em Provas

### A. Slide Mestre (Master Slide)

Este é um dos itens mais cobrados. O **Slide Mestre** funciona como um "gabarito" ou template global.

- **Caminho:** Menu *Exibir*\ > *Slide Mestre*.
- **Função:** Tudo o que é inserido ou formatado no Slide Mestre (logotipo, fontes, cores, rodapé) aparecerá automaticamente em todos os slides baseados nele.
- **Tipos de Estilos:**- *Estilos de Apresentação:* Afetam plano de fundo e estrutura de tópicos.
    - *Estilos Gráficos:* Englobam elementos de desenho e outros objetos.

### B. Transição de Slides vs. Animação

As bancas costumam confundir os dois conceitos:

- **Transição:** É o efeito visual que ocorre na **passagem** de um slide para o próximo.
- **Animação Personalizada:** É o efeito aplicado a **elementos específicos** dentro de um slide (ex: fazer um texto surgir, uma imagem girar).

### C. Atalhos de Teclado (Versão Português)

Os atalhos são frequentemente questionados, especialmente as teclas de função para apresentação:

- **F5:** Inicia a apresentação do **primeiro slide**.
- **SHIFT + F5:** Inicia a apresentação a partir do **slide atual**.
- **F7:** Verificação ortográfica.
- **CTRL + M:** Inserir **Novo Slide**. *(Diferente do MS Office, onde é Ctrl+M para novo slide, mas no Writer Ctrl+M limpa formatação. No contexto do Impress/questões, atente-se ao Novo Slide).*
- **CTRL + S:** Salvar.
- **CTRL + O:** Abrir.
- **ESC:** Encerrar a apresentação.
- **B** ou **.** (ponto): Tela preta (Black) durante a apresentação.
- **W** ou **,** (vírgula): Tela branca (White) durante a apresentação.

### 5\. Resumo dos Menus Principais

- **Arquivo:** Salvar, Exportar (PDF), Imprimir, Assinaturas Digitais.
- **Editar:** Desfazer, Localizar e Substituir, Colar Especial.
- **Exibir:** Barras de ferramentas, Régua, Grade, **Slide Mestre**, Modos de Visualização.
- **Inserir:** Figuras, Áudio/Vídeo, Gráficos, Tabelas, Hiperlink, Número do Slide, Cabeçalho e Rodapé.
- **Formatar:** Texto, Espaçamento, Alinhamento, Listas.
- **Apresentação de Slides:** Configurações da apresentação, cronometrar, ocultar slide.

### 6\. Pontos de Atenção (Pegadinhas)

- **Ocultar Slide:** Um slide oculto continua existindo no arquivo e no modo de edição, apenas é pulado durante a apresentação em tela cheia.
- **Conversão de Texto:** O Impress converte automaticamente parágrafos em tópicos na estrutura de tópicos.
- **Navegador:** Serve para se mover rapidamente, não para acessar a internet (pegadinha comum de prova).

Aqui está um resumo detalhado em Markdown, focado nos pontos de maior incidência em provas, baseado no material fornecido.

## Resumo: Microsoft Windows 10 para Concursos

### 1\. Noções Iniciais e Conceitos Básicos

O **Sistema Operacional** atua como um intermediário entre o hardware (parte física) e o software (programas), gerenciando recursos.

- **Kernel:** O núcleo do sistema. Gerencia memória, processos e hardware. Se falhar, ocorre a famosa "Tela Azul da Morte".
- **Driver:** Software específico que permite ao SO comunicar-se com um dispositivo de hardware (ex: impressora).

**Novidades do Windows 10 (vs. Versões Anteriores):**

- **Menu Iniciar:** Retornou (após sair no Win8), mesclando a lista clássica com "ladrilhos" (tiles) de apps.
- **Cortana:** Assistente digital (pesquisa por voz e texto).
- **Central de Ações:** Reúne notificações e botões de ação rápida (Wi-Fi, Bluetooth, Modo Avião).
- **Windows Hello:** Autenticação biométrica (face, íris, digital).
- **Microsoft Edge:** Novo navegador padrão (substituto do Internet Explorer), com motor Chromium atualmente.
- **Visão de Tarefas (Task View):** Permite criar **Áreas de Trabalho Virtuais**. ⸻

### 2\. Área de Trabalho e Barra de Tarefas

A interface principal é composta por:

- **Ícones:** Representações gráficas.
- **Atalhos:** Links para arquivos/programas. Identificados por uma **pequena seta** no canto inferior esquerdo.
- **Barra de Tarefas:** Geralmente na parte inferior. Contém: 1. Botão Iniciar.
    2. Caixa de Pesquisa/Cortana (Win + S).
    3. **Visão de Tarefas (Win + Tab):** Mostra janelas abertas e desktops virtuais.
    4. Área de Notificação (Relógio, Rede, Som).
    5. Botão "Mostrar Área de Trabalho" (fina linha no extremo direito, atalho Win + D). ⸻

### 3\. Gerenciamento de Janelas

- **Snap (Aero Snap):** Redimensiona janelas ao arrastar para as bordas. - Arrastar para o topo: Maximiza.
    - Arrastar para os lados: Ocupa metade da tela (Win + Setas).

- **Aero Shake:** "Chacoalhar" a janela ativa minimiza todas as outras.
- **Alternância:**- Alt + Tab: Alterna janelas exibindo miniaturas.
    - Alt + Esc: Alterna janelas diretamente sem exibir menu visual.

**Componentes da Janela do Explorador:**

- **Faixa de Opções (Ribbon):** Guias (Início, Compartilhar, Exibir) com comandos.
- **Barra de Endereços:** Mostra o caminho (path). Permite digitar endereços de pastas ou até sites.
- **Painéis (Guia Exibir):**- *Painel de Visualização:* Mostra o conteúdo do arquivo sem abrir.
    - *Painel de Detalhes:* Mostra metadados (autor, data, tamanho).
    - *Nota:* Não podem ser ativados simultaneamente. ⸻

### 4\. Painel de Controle e Configurações (Win + I)

Embora o Windows 10 incentive o uso do app "Configurações" (Win + I), o Painel de Controle clássico ainda existe. Principais Categorias cobradas:

- **Sistema e Segurança:** Firewall, BitLocker, Backup, Windows Update, Espaços de Armazenamento.
- **Hardware e Sons:** Dispositivos e Impressoras, Reprodução Automática.
- **Programas:** Desinstalar programas, Ativar/Desativar recursos do Windows.
- **Contas de Usuário:** Gerenciar contas, tipos de conta (Administrador vs. Padrão).
- **Aparência e Personalização:** Fontes, Barra de Tarefas, Opções do Explorador de Arquivos (mostrar pastas ocultas). ⸻

### 5\. Gerenciamento de Arquivos e Pastas (⚠️ ALTA INCIDÊNCIA)

### Nomes de Arquivos e Caracteres Inválidos

O Windows não diferencia maiúsculas de minúsculas, mas **proíbe** o uso de 9 caracteres específicos nos nomes de arquivos e pastas.

> **Regra do Boneco (Proibidos):**

- Aspas "
- Asterisco \*
- Dois pontos :
- Menor que <
- Maior que \>
- Interrogação ?
- Barra /
- Contra-barra 
- Pipe \|

> *Mnemônico:* **BASIADO** (Barras, Asterisco, Setas, Interrogação, Aspas, Dois pontos, Ou/Pipe).

### Manipulação (Copiar e Mover - "Arrastar e Soltar")

Regras fundamentais para provas:

1. Arrastar na **MESMA** unidade (ex: de C: para C:) = **MOVER** (Recortar).
2. Arrastar para **OUTRA** unidade (ex: de C: para D: ou Pendrive) = **COPIAR**.

**Forçando a ação com teclas (durante o arrasto):**

- Arrastar + **CTRL** = **C**opiar.
- Arrastar + **SHIFT** = **M**over.
- Arrastar + **ALT** = Criar **A**talho.

### Exclusão e Lixeira

- **Delete:** Envia para a Lixeira (pode ser restaurado).
- **Shift + Delete:** Exclusão **permanente** (sem passar pela Lixeira).
- **Casos onde NÃO vai para Lixeira:** Arquivos em Pendrives/Cartões de Memória e arquivos de Rede. (HDs externos possuem lixeira).

### Explorador de Arquivos (Win + E)

- Modos de Exibição importantes: - **Detalhes:** Mostra colunas classificáveis (Data, Tipo, Tamanho).
    - **Ícones (Médios/Grandes):** Exibe miniaturas de imagens. ⸻

### 6\. Ferramentas Administrativas e Utilitários

- **Desfragmentador de Disco (Otimizar Unidades):** Reorganiza fisicamente os dados no HD para que fiquem contíguos, tornando a leitura mais rápida. *Não é necessário/recomendado para SSDs da mesma forma que HDs.*
- **Limpeza de Disco:** Remove arquivos temporários, lixeira e restos de instalações para liberar espaço. **Não** reorganiza arquivos.
- **Windows Defender:** Antivírus e Firewall nativo.
- **Agendador de Tarefas:** Executa programas/scripts em horários pré-definidos.
- **Utilitários:**- *Bloco de Notas:* Texto puro (.txt), sem formatação rica.
    - *WordPad:* Texto com formatação básica (.rtf), aceita .doc e .odt. ⸻

### 7\. Conceitos Avançados

### Sistemas de Arquivos

- **NTFS (New Technology File System):** Padrão atual do Windows. Suporta segurança (permissões), criptografia, compressão e arquivos maiores que 4GB.
- **FAT32:** Mais antigo, muito compatível (pendrives, som automotivo), mas não aceita arquivos individuais maiores que 4GB.

### BitLocker

Recurso de **criptografia** de disco completo. Protege os dados caso o computador ou HD/Pendrive seja roubado. Disponível nas versões Pro, Enterprise e Education (não na Home padrão antiga).

### Restauração do Sistema

Permite reverter o computador a um estado anterior (**Ponto de Restauração**) no tempo. Corrige problemas causados por instalações ruins de drivers ou softwares. **Não afeta arquivos pessoais** (documentos, fotos), apenas arquivos do sistema e programas.

### Modo de Segurança

Inicia o Windows com um conjunto mínimo de drivers e serviços. Usado para diagnóstico e remoção de vírus. Acessado via Configurações de Inicialização (antigamente F8, agora via menus de recuperação).  
⸻  
**8\. Lista de Atalhos Essenciais (Decoreba Obrigatória)**

| Atalho                                                          | Função                                                          |
| --------------------------------------------------------------- | --------------------------------------------------------------- |
| Win + E                                                         | Abre o Explorador de Arquivos                                   |
| Win + D                                                         | Mostra a área de trabalho (Desktop) / Minimiza tudo             |
| Win + L                                                         | Bloqueia a tela (Lock)                                          |
| Win + R                                                         | Executar (Run)                                                  |
| Win + I                                                         | Configurações                                                   |
| Win + A                                                         | Central de Ações                                                |
| Win + S                                                         | Pesquisar (Search)                                              |
| Win + Tab                                                       | Visão de Tarefas (Desktops Virtuais)                            |
| Alt + Tab                                                       | Alterna entre janelas abertas                                   |
| Alt + F4                                                        | Fecha janela ou desliga o PC                                    |
| Ctrl + Shift + Esc                                              | Abre o Gerenciador de Tarefas (Direto)                          |
| Ctrl + Alt + Del                                                | Tela de segurança (Opções: Bloquear, Trocar Senha, Gerenciador) |
| Shift + Delete                                                  | Exclui permanentemente                                          |
| F2                                                              | Renomear arquivo/pasta                                          |
| F3                                                              | Pesquisar no Explorador                                         |
| F5                                                              | Atualizar                                                       |

## Resumo: Linux para Concursos

O Linux é um sistema operacional baseado no Unix, criado por Linus Torvalds em 1991. É um **Software Livre** (licença GPL), o que significa que seu código-fonte é aberto e pode ser usado, estudado, modificado e distribuído livremente.

### 1\. Características Principais

- **Multitarefa:** Pode executar vários programas simultaneamente.
- **Multiusuário:** Permite várias contas de usuário (proteção entre arquivos de diferentes usuários).
- **Preemptivo:** O sistema pode interromper processos para dar vez a outros (gerenciamento eficiente da CPU).
- **Case-sensitive:** Diferencia letras maiúsculas de minúsculas (ex: Arquivo é diferente de arquivo).
- **Kernel:** É o núcleo do sistema, responsável pela comunicação entre software e hardware.
- **Não usa letras de unidade:** Diferente do Windows (C:, D:), o Linux usa uma estrutura de árvore única iniciando na raiz (/).

### 2\. Interfaces e Inicialização

- **CLI (Linha de Comando):** O Shell é o interpretador de comandos.
- **GUI (Interface Gráfica):** O Linux permite escolher a interface. As principais são: - **KDE:** Visual similar ao Windows (bom para transição).
    - **Gnome:** Foco em usabilidade e simplicidade.
    - **XFCE:** Leve e modular.

- **Boot Loaders (Gerenciadores de Inicialização):**- **LILO:** Antigo, rústico.
    - **GRUB:** Mais moderno, poderoso, suporta dual-boot e sistemas de arquivos maiores.

### 3\. Tipos de Usuários

1. **Usuário Comum ($):** Tem acesso limitado, geralmente apenas ao seu diretório /home.
2. **Root / Superusuário (#):** Administrador total do sistema. Pode modificar qualquer arquivo.
3. **Usuário de Sistema:** Contas para serviços (ex: www-data), sem login interativo. ⸻

### 4\. Estrutura de Diretórios (Padrão FHS)

*Incidência em Prova: Média/Alta. É crucial saber o que cada pasta armazena.*

- / **(Raiz):** O início de toda a estrutura.
- /bin: Binários (comandos) essenciais para todos os usuários (ex: ls, cp).
- /sbin: Binários essenciais de **sistema** (admin/root) (ex: fdisk).
- /boot: Arquivos de inicialização do sistema (kernel, bootloader).
- /dev: Arquivos de **dispositivos** de hardware (disco, mouse, etc).
- /etc: Arquivos de **configuração** do sistema.
- /home: Diretórios pessoais dos usuários comuns (ex: /home/diego).
- /root: Diretório pessoal do usuário **root** (não confundir com a raiz /).
- /lib: Bibliotecas essenciais compartilhadas.
- /mnt e /media: Pontos de montagem (CD-ROM, Pendrive, HDs externos).
- /tmp: Arquivos temporários (limpos periodicamente).
- /usr: Programas e arquivos acessados pelos usuários (aplicações instaladas).
- /var: Arquivos **variáveis** (logs, spool de impressão, emails). ⸻

### 5\. Gerenciamento de Permissões e Arquivos

*Incidência em Prova: Média. Focar na lógica rwx.*  
O Linux usa um sistema de permissões baseado em **Dono (u)**, **Grupo (g)** e **Outros (o)**.  
As permissões são:

- **r (read/leitura):** Valor **4**.
- **w (write/escrita):** Valor **2**.
- **x (execute/execução):** Valor **1**.

**Exemplo de listagem (ls -l):** drwxr-xr--

- d: Indica diretório (se fosse \- seria arquivo).
- rwx (7): Dono lê, escreve e executa.
- r-x (5): Grupo lê e executa.
- r-- (4): Outros apenas leem. ⸻

### 6\. Principais Comandos (O item mais cobrado)

Para fins de estudo, os comandos estão divididos por nível de cobrança em provas, conforme indicado no material.

### 🔴 Incidência ALTÍSSIMA

- **ls**: Lista o conteúdo de diretórios. - ls -l: Lista detalhada (permissões, tamanho, dono).
    - ls -a: Mostra arquivos ocultos (que começam com .).
    - ls -t: Ordena por data de modificação.

- **cd**: Muda o diretório de trabalho (*change directory*). - cd ..: Sobe um nível (vai para a pasta pai).
    - cd \~: Vai para a pasta home do usuário.
    - cd -: Volta para o diretório anterior.

- **rm**: Remove arquivos ou diretórios. - rm -r: Remove diretórios e conteúdo (recursivo).
    - rm -f: Força a remoção sem pedir confirmação.

### 🟠 Incidência ALTA

- **cp**: Copia arquivos e diretórios. - cp -r: Copia diretórios recursivamente.

- **mv**: Move ou **renomeia** arquivos e diretórios.
- **mkdir**: Cria diretórios (*make directory*). - mkdir -p: Cria uma árvore de diretórios (ex: pasta1/pasta2).

- **pwd**: Exibe o caminho completo do diretório atual (*print working directory*).
- **cat**: Exibe, cria ou concatena arquivos. Mostra o conteúdo na tela.

### 🟡 Incidência MÉDIA

- **chmod**: Altera as permissões de acesso (modo octal ou simbólico). - Ex: chmod 777 arquivo (dá permissão total a todos).

- **grep**: Busca por um texto/string dentro de arquivos. - Ex: grep "erro" log.txt (procura a palavra "erro" dentro de log.txt).

- **find**: Procura arquivos no disco (por nome, tamanho, data).
- **kill**: Envia sinal para fechar processos (geralmente usa o PID). - kill -9: Força bruta (mata o processo imediatamente).

- **tar**: Agrupa/Empacota arquivos (não comprime sozinho, geralmente usado com gzip).

### ⚪ Incidência BAIXA (Mas importantes)

- **ps**: Lista os processos em execução (estático).
- **top**: Gerenciador de tarefas em tempo real (uso de CPU/Memória).
- **touch**: Cria um arquivo vazio ou atualiza a data/hora de um arquivo existente.
- **man**: Abre o manual de um comando.
- **df**: Mostra espaço livre/ocupado no disco (*disk free*).
- **du**: Mostra espaço ocupado por um diretório (*disk usage*).
- **head**: Mostra as primeiras linhas de um arquivo (padrão 10).
- **tail**: Mostra as últimas linhas de um arquivo (padrão 10).
- **sudo**: Executa comando com privilégios de superusuário.
- **passwd**: Altera a senha do usuário.
- **shutdown**: Desliga ou reinicia (\-r) o sistema.
- **ln**: Cria links. - ln -s: Cria link simbólico (atalho).

### 7\. Caracteres Especiais e Redirecionadores

- **\* (Asterisco):** Curinga que substitui qualquer conjunto de caracteres (ex: \*.txt).
- **? (Interrogação):** Substitui exatamente um caractere.
- **\>**: Redireciona a saída para um arquivo (sobrescreve).
- **\>>**: Redireciona a saída para um arquivo (adiciona ao final, sem apagar).
- **\| (Pipe):** Pega a saída de um comando e joga como entrada do próximo (ex: ls \| grep texto).

### 8\. Sistemas de Arquivos

- **EXT4:** O mais comum e moderno padrão do Linux (evolução do Ext3 e Ext2). Possui *Journaling* (recuperação rápida pós-falha).
- **ReiserFS:** Alta performance com arquivos pequenos.
- **Swap:** Área de troca (memória virtual no disco).

### 9\. Distribuições (Distros)

Como o Kernel é livre, existem várias versões do SO empacotadas com softwares diferentes:

- **Debian:** Foco em estabilidade e software livre. Base para o Ubuntu.
- **Ubuntu:** A mais popular e amigável.
- **Red Hat:** Focada no mercado corporativo (paga/suporte).
- **Fedora:** Versão comunitária e de testes da Red Hat.
- **CentOS:** Versão gratuita baseada no Red Hat Enterprise (focada em servidores).
- **Brasileiras (Históricas):** Kurumin, Conectiva, Mandriva.

## Resumo de Hardware para Concursos

### 1\. Conceitos Básicos

- **Hardware:** Parte física e mecânica (o que se "chuta"). Ex: Teclado, Mouse, Monitor, Placa-mãe, Memória RAM, CPU.
- **Software:** Parte lógica ou virtual (o que se "xing"). Conjunto de instruções. Ex: Windows, Linux, Word, BIOS.

> **Sistema Computacional:** Integração de Hardware + Software para processamento de dados.

⸻

### 2\. Arquitetura de Von Neumann

Modelo base dos computadores modernos, composto por 5 componentes principais:

1. **Unidade de Entrada:** Insere dados.
2. **Unidade de Saída:** Exibe resultados.
3. **Memória:** Armazena dados e instruções.
4. **Unidade Lógica e Aritmética (ULA/ALU):** Realiza cálculos e lógica.
5. **Unidade de Controle (UC):** Gerencia o fluxo de dados. ⸻

### 3\. Unidades de Medida e Conversão

- **Bit (b):** Menor unidade (0 ou 1).
- **Byte (B):** Conjunto de 8 bits (representa um caractere).
- **Escala:** KB (2^{10}), MB (2^{20}), GB (2^{30}), TB (2^{40}). - *Atenção:* Em armazenamento, comercialmente usa-se base 10 (1KB = 1000B), mas em sistemas operacionais usa-se base 2 (1KB = 1024B). ⸻

### 4\. Periféricos (Dispositivos de E/S)

Classificados pela direção do fluxo de dados em relação à CPU (Homem \leftrightarrow Máquina).

| Tipo                                                                                                        | Função                                                                                                      | Exemplos Principais                                                                                         |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Entrada (Input)                                                                                             | Envia dados para a CPU                                                                                      | Teclado (Padrão QWERTY/ABNT2), Mouse (Óptico/Laser), Scanner (OCR), Webcam, Microfone, Mesa Digitalizadora. |
| Saída (Output)                                                                                              | Recebe dados da CPU                                                                                         | Monitor, Impressora, Caixas de Som, Projetor, Placa de Vídeo.                                               |
| Híbridos (E/S)                                                                                              | Envia e Recebe dados                                                                                        | Monitor Touchscreen, Impressora Multifuncional, Modem, Pendrive, SSD, HD.                                   |

- **Destaque - Impressoras:**- *Matricial:* Impacto (agulhas/fita), barulhenta, usada para notas fiscais (papel carbono).
    - *Jato de Tinta (Deskjet):* Uso doméstico, cartuchos líquidos (CMYK), custo por página alto.
    - *Laser:* Uso corporativo, **Toner** (pó), fusor aquecido, rápida e de alta qualidade.

- **Destaque - Monitores:**- Resolução medida em **Pixels**.
    - Sistema de cores: **RGB** (Luz).
    - Tipos: CRT (Tubo), LCD, LED (Mais comum atualmente). ⸻

### 5\. Placa-Mãe (Motherboard)

A espinha dorsal que conecta todos os componentes.

- **On-board vs. Off-board:**- *On-board:* Componentes soldados/integrados (vídeo, som, rede). Mais barato, compartilha RAM e processamento (menor desempenho).
    - *Off-board:* Placas dedicadas encaixadas em slots. Mais caro, memória e processamento próprios (alto desempenho).

### Componentes da Placa-Mãe (Alta Incidência)

- **Chipset:** Conjunto de chips que controla o fluxo de dados. - *Ponte Norte (Northbridge):* Alta velocidade (CPU \leftrightarrow RAM \leftrightarrow Vídeo).
    - *Ponte Sul (Southbridge):* Baixa velocidade (Periféricos, USB, HD).

- **BIOS (Basic Input/Output System):** Firmware (software gravado em hardware). Responsável pelo *boot* (inicialização). - **POST:** Autoteste ao ligar a máquina.
    - **SETUP:** Programa de configuração da placa.

- **CMOS:** Memória volátil que armazena as configurações do SETUP (data/hora).
- **Bateria (CR2032):** Mantém a CMOS energizada quando o PC está fora da tomada (para não perder a hora).

### Barramentos (Conexões)

- **PCI Express (PCIe):** Padrão atual para placas de vídeo e expansão. Transmissão serial de alta velocidade.
- **USB (Universal Serial Bus):** Serial, Plug and Play (PnP), Hot-swap (troca a quente), fornece energia (5V).
- **SATA:** Padrão atual para HDs e SSDs internos. Transmissão serial. ⸻

### 6\. Processador (CPU/UCP)

O "cérebro" do computador. Responsável por buscar, interpretar e executar instruções.

- **Componentes Internos:**1. **UC (Unidade de Controle):** Gerencia o fluxo, busca e decodifica instruções ("Gerente").
    2. **ULA (Unidade Lógica e Aritmética):** Faz cálculos matemáticos e comparações lógicas ("Operário").
    3. **Registradores:** Memória interna da CPU. **Mais rápida** e de menor capacidade de todo o sistema. Armazena dados imediatos.

- **Conceitos Chave:**- **Clock:** Frequência de operação (medida em Hz/GHz). Não é o único fator de velocidade.
    - **Cores (Núcleos):** Múltiplas CPUs em um único chip (Multicore). Permite processamento paralelo.
    - **Word (Palavra):** Quantidade de bits processados por vez (32 bits/x86 vs. 64 bits/x64).
    - **Overclock:** Forçar o componente a trabalhar acima da frequência padrão.

- **Arquiteturas:**- **CISC:** Conjunto complexo de instruções (x86 - PCs).
    - **RISC:** Conjunto reduzido e simples de instruções (ARM - Celulares). ⸻

### 7\. Memórias (Alta Incidência em Provas)

Classificação crucial: **Volatilidade**.

- **Volátil:** Perde dados sem energia (Ex: RAM, Cache).
- **Não-Volátil:** Mantém dados sem energia (Ex: HD, ROM, Pendrive).

### Hierarquia de Memória (Pirâmide)

*(Do topo para a base: Aumenta a capacidade, diminui a velocidade e o custo)*

1. Registradores (Topo - Mais rápido, menor capacidade).
2. Memória Cache.
3. Memória Principal (RAM).
4. Memória Secundária (HD, SSD).

### Tipos de Memória

**A. Memória RAM (Random Access Memory)**

- **Memória Principal** do computador.
- Leitura e escrita.
- **Volátil**.
- **DRAM (Dinâmica):** Precisa de *refresh* (renovação de energia). Mais lenta e barata. Usada nos pentes de memória (DDR3, DDR4).
- **SRAM (Estática):** Não precisa de *refresh*. Muito mais rápida e cara. Usada na **Cache**.

**B. Memória Cache**

- Tipo SRAM.
- Fica entre a CPU e a RAM.
- Armazena dados acessados frequentemente para evitar que a CPU lenta espere pela RAM.
- Níveis: L1 (no núcleo, mais rápida), L2, L3.

**C. Memória ROM (Read Only Memory)**

- Memória apenas de leitura (originalmente).
- **Não-Volátil**.
- Armazena firmwares (BIOS).
- Evolução: - *PROM:* Gravada uma vez.
    - *EPROM:* Apagada com luz ultravioleta.
    - *EEPROM:* Apagada eletricamente (Flash é uma variação desta).

**D. Memória Secundária (Armazenamento em Massa)**  
Não voláteis, armazenam dados permanentemente.

1. **Magnéticos:**- **HD (Disco Rígido):** Discos, braços mecânicos. Mais barato por GB, maior capacidade, frágil, lento.
    - *Fita Magnética:* Acesso sequencial (lento), usada para **Backup**.

2. **Ópticos:** Leitura por laser. - *CD:* \~700MB.
    - *DVD:* \~4.7GB.
    - *Blu-Ray:* \~25GB (camada simples).

3. **Sólidos (Tecnologia Flash):**- **SSD (Solid State Drive):** Substituto do HD. Usa circuitos integrados (memória flash). - *Vantagens:* Muito mais rápido, silencioso, resistente a choques, menor consumo.
        - *Desvantagem:* Mais caro por GB que o HD.

    - *Pendrive / Cartão SD:* Portáteis, usam memória Flash/EEPROM.

> **Dica de Ouro:** A **Memória Virtual** é uma técnica onde o sistema operacional usa um espaço do **HD/SSD** para simular mais memória **RAM** quando esta se esgota. É lenta, mas evita travamento.

## Resumo de Informática: Software

Este resumo aborda os conceitos fundamentais, classificações e tipos de licenciamento de software, com foco nos tópicos de maior incidência em provas de concursos públicos.  
⸻

### 1\. Conceitos Básicos

**Software** é a parte lógica do computador, composta por conjuntos de instruções e programas que comandam o hardware (parte física). O termo *soft* (macio) contrasta com *hard* (duro/físico), indicando que o software é facilmente alterável, enquanto o hardware é rígido.

- **Código-fonte:** É a "receita do bolo", o texto escrito pelo programador em linguagem de programação.
- **Relação:** O hardware é inerte sem o software para instruí-lo. ⸻

### 2\. Classificação quanto à Finalidade/Utilização (Alta Incidência)

Esta é uma das distinções mais cobradas em provas. Os softwares dividem-se em três grandes grupos:

- **Software Básico:**- É **indispensável** para o funcionamento da máquina.
    - Permite que o hardware funcione e serve de base para outros programas.
    - **Exemplos:** Sistemas Operacionais (Windows, Linux, Android), BIOS, Compiladores e Interpretadores.

- **Software Utilitário:**- Voltado para **manutenção, análise, configuração e otimização** do computador.
    - Supre deficiências do sistema operacional e cuida da "saúde" da máquina.
    - **Exemplos:** Antivírus, desfragmentadores de disco, compactadores de arquivos (WinRar, Zip), ferramentas de backup, limpeza de disco.

- **Software Aplicativo:**- Focado na solução de problemas do **usuário** ou realização de tarefas específicas.
    - Não é vital para a máquina ligar, mas é vital para o uso prático do usuário.
    - **Exemplos:** Editores de texto (Word, Writer), Planilhas (Excel), Navegadores (Chrome, Firefox), Jogos, Editores de imagem. ⸻

### 3\. Licenciamento e Distribuição

Ao desenvolver um software, o autor detém os direitos autorais (*Copyright*). A forma como ele libera o uso define o tipo de distribuição:

### Software Proprietário (Não Livre)

O uso, redistribuição ou modificação são proibidos ou restritos. O código-fonte geralmente é fechado.

- **Freeware:** Gratuito, funcionalidade completa, mas **código fechado** (proprietário). O autor mantém os direitos.
- **Shareware:** Gratuito para testar (trial), geralmente com limitações de tempo ou funcionalidades. Exige pagamento posterior.
- **Demo:** Versão de demonstração, incompleta ou limitada.
- **Beta:** Versão de teste, ainda em desenvolvimento (pode conter erros), liberada para feedback.
- **Adware:** Gratuito, mas exibe propagandas (ads).

### Domínio Público

Obras sem proteção de direitos autorais (seja por antiguidade ou vontade do autor). Podem ser usadas, copiadas e alteradas livremente por qualquer um.  
⸻

### 4\. Software Livre (Free Software) - Tópico Crítico

O conceito de Software Livre (definido pela *Free Software Foundation* \- FSF) refere-se à **liberdade** e não ao preço ("Free speech", not "free beer").

**Características Principais:**

- **Não precisa ser gratuito:** Pode ser vendido.
- **Código-fonte aberto:** O acesso ao código é pré-requisito essencial.
- **Copyleft:** Mecanismo legal que garante que o software e suas derivações permaneçam livres.

### As 4 Liberdades Essenciais

Para ser considerado Software Livre, o programa deve garantir aos usuários:

1. **Liberdade 0 (Executar):** Rodar o programa para **qualquer propósito**.
2. **Liberdade 1 (Estudar/Adaptar):** Estudar como o programa funciona e adaptá-lo (exige acesso ao código-fonte).
3. **Liberdade 2 (Redistribuir):** Redistribuir cópias para ajudar o próximo.
4. **Liberdade 3 (Melhorar/Distribuir modificações):** Melhorar o programa e liberar as melhorias para a comunidade (exige acesso ao código-fonte).

> **Mnemônico MEDE:** **M**odificar, **E**xecutar, **D**istribuir, **E**studar.

⸻

### 5\. Tipos de Licenças de Software Livre

As licenças definem as regras de uso do software livre. As bancas costumam cobrar a diferença entre as restritivas (GPL) e as permissivas (BSD/MIT).

- **GPL (General Public License):**- Licença **recíproca total (viral)**.
    - Garante que qualquer modificação ou derivado **continue sendo software livre** sob a mesma licença.
    - Impede que o software seja fechado ou privatizado.
    - Exemplo principal: **Linux**.

- **LGPL (Lesser GPL):**- Recíproca parcial.
    - Permite o uso de bibliotecas de código livre dentro de softwares proprietários sem "contaminar" o software proprietário inteiro.

- **Licenças Permissivas (BSD, MIT, Apache):**- São mais liberais que a GPL.
    - Permitem que o código seja modificado e **fechado** posteriormente (transformado em software proprietário).
    - Não exigem que as obras derivadas sejam distribuídas sob a mesma licença. ⸻

### 6\. Exemplos Importantes de Software Livre

Memorize estes nomes, pois frequentemente aparecem em questões pedindo para identificar softwares livres:

- **Sistema Operacional:** Linux, FreeBSD, Android (base).
- **Navegadores:** Mozilla Firefox.
- **Escritório:** LibreOffice (Writer, Calc, Impress), BrOffice, OpenOffice.
- **Gráficos:** GIMP (editor de imagens), Inkscape.
- **Servidores/Ferramentas:** Apache HTTP Server, GCC (compilador), KDE e GNOME (interfaces gráficas), Mozilla Thunderbird (e-mail).

## Resumo: Computação em Nuvem (Cloud Computing)

Este resumo aborda os principais conceitos de Computação em Nuvem, focando nos itens de alta incidência em provas de concursos públicos, baseados nas definições do NIST (*National Institute of Standards and Technology*) e nas principais ferramentas de mercado.  
⸻

### 1\. Conceitos Básicos

A **Computação em Nuvem** utiliza a metáfora da "nuvem" para representar a **Internet**.

- **Definição:** É um modelo que permite acesso onipresente, conveniente e sob demanda, via rede, a um conjunto compartilhado de recursos de computação configuráveis (redes, servidores, armazenamento, aplicações e serviços).
- **Principal Vantagem:** **Redução de Custos**. - Elimina a necessidade de a empresa manter um *Data Center* (CPD) físico próprio.
    - Reduz gastos com energia, refrigeração, manutenção de hardware e pessoal especializado.
    - Transforma despesas de capital (CapEx - comprar máquinas) em despesas operacionais (OpEx - pagar pelo serviço). ⸻

### 2\. Características Essenciais (As 5 do NIST)

*Alta cobrança em provas!* Para ser considerada "Nuvem", a solução deve apresentar:

1. **Autosserviço sob Demanda (*On-demand Self-service*):** O usuário pode adquirir recursos (como mais armazenamento ou processamento) **automaticamente**, sem necessidade de interação humana com o provedor.
2. **Amplo Acesso à Rede (*Broad Network Access*):** Os serviços estão disponíveis via rede e acessíveis por plataformas heterogêneas (celulares, tablets, laptops, workstations).
3. **Agrupamento de Recursos (*Resource Pooling*):** Os recursos do provedor são agrupados para atender a múltiplos consumidores (modelo *multi-tenant*). O usuário geralmente não sabe a localização exata do recurso físico (independência de localização).
4. **Elasticidade Rápida (*Rapid Elasticity*):** Capacidade de escalar os recursos para cima ou para baixo, muitas vezes automaticamente, para acompanhar a demanda. Para o usuário, os recursos parecem **ilimitados**.
5. **Serviços Mensurados (*Measured Service*):** O uso é monitorado, controlado e relatado. O cliente paga apenas pelo que usa (**Pay-per-use**). ⸻

### 3\. Modelos de Serviço (A Pirâmide SPI)

Esta é a classificação mais cobrada. Define *o que* está sendo oferecido.

### IaaS - Infrastructure as a Service (Infraestrutura como Serviço)

- **O que é:** O provedor entrega o "hardware virtualizado".
- **Foco:** Servidores, armazenamento, redes, virtualização.
- **Responsabilidade do Cliente:** Sistema Operacional, drivers, dados, aplicações.
- **Público-alvo:** Administradores de TI e Arquitetos de Rede.
- **Exemplos:** Amazon Web Services (EC2), Microsoft Azure (Máquinas Virtuais), Google Compute Engine.

### PaaS - Platform as a Service (Plataforma como Serviço)

- **O que é:** O provedor entrega um ambiente para desenvolvimento e deploy.
- **Foco:** Sistema Operacional, banco de dados, linguagens de programação, ferramentas de desenvolvimento.
- **Responsabilidade do Cliente:** Apenas as aplicações desenvolvidas e os dados.
- **Público-alvo:** Desenvolvedores de Software (Programadores).
- **Exemplos:** Google App Engine, Microsoft Azure (Serviços de App), Heroku.

### SaaS - Software as a Service (Software como Serviço)

- **O que é:** O provedor entrega a aplicação pronta para uso final.
- **Foco:** O software em si, acessado geralmente via navegador.
- **Responsabilidade do Cliente:** Apenas configurar seu acesso e usar. O cliente **não gerencia** nada da infraestrutura subjacente.
- **Público-alvo:** Usuários Finais.
- **Exemplos:** Gmail, Google Drive, Office 365, Netflix, Dropbox, Salesforce.

> **Dica de Prova:** Lembre-se da acumulação de responsabilidades.

- **On-Premises (Local):** Você cuida de tudo.
- **IaaS:** Provedor cuida do Hardware.
- **PaaS:** Provedor cuida do Hardware + Sistema Operacional.
- **SaaS:** Provedor cuida de TUDO.

**Outros modelos (menos cobrados):**

- **CaaS:** Communication as a Service.
- **DaaS:** Data as a Service (Dados) ou Desktop as a Service.
- **BaaS:** Backend as a Service. ⸻

### 4\. Modelos de Implantação (Tipos de Nuvem)

Define *quem* pode acessar a nuvem.

1. **Nuvem Pública:** Aberta ao público geral (gratuitamente ou paga). Infraestrutura pertence ao provedor. (Ex: Google, Amazon AWS).
2. **Nuvem Privada:** Uso exclusivo de uma única organização. Pode ser gerenciada pela própria organização ou por terceiros, e pode estar *on-premises* (local) ou *off-premises* (remota). Foco em **segurança** e controle total.
3. **Nuvem Híbrida:** Composição de duas ou mais nuvens (pública, privada ou comunitária) que permanecem entidades únicas, mas unidas por tecnologia que permite a portabilidade de dados e aplicações. (Ex: Dados sensíveis na privada + Site institucional na pública).
4. **Nuvem Comunitária:** Compartilhada por várias organizações que possuem interesses em comum (ex: missão, requisitos de segurança, políticas). ⸻

### 5\. Armazenamento em Nuvem (Cloud Storage)

Conceito de armazenamento virtualizado ou backup online. Permite sincronização entre dispositivos.

- **Google Drive:** Serviço do Google. Criação e edição de documentos (Docs, Sheets, Slides).
- **OneDrive:** Serviço da Microsoft. Nativo no Windows 10/11. Integração com Office 365.
- **Dropbox:** Pioneiro no modelo de sincronização de pastas.
- **iCloud:** Serviço da Apple. Sincronização automática entre dispositivos iOS e Mac. ⸻

### 6\. Ferramentas Colaborativas

Focadas em produtividade e trabalho simultâneo.

- **Suítes de Escritório:** Google Workspace (G Suite), Microsoft Office 365.
- **Gestão de Projetos:** Trello (Kanban), Asana.
- **Comunicação:** Microsoft Teams (videoconferência + chat), Zoom (líder em vídeo), Slack (chat corporativo). ⸻

### ⚠️ Pontos de Atenção e Pegadinhas Comuns:

- **Nuvem Pública ≠ Nuvem Gratuita:** "Pública" refere-se à disponibilidade, não ao custo.
- **Segurança:** Geralmente, a segurança em nuvens públicas é altíssima, mas a responsabilidade é compartilhada. O usuário é responsável pela segurança *na* nuvem (senhas, acesso), o provedor pela segurança *da* nuvem (infraestrutura).
- **IaaS vs PaaS:** Se falar em "instalar o Sistema Operacional", é IaaS. Se o Sistema Operacional já vem pronto para rodar código, é PaaS.
- **Localização:** A nuvem oferece independência de localização, mas os dados estão fisicamente gravados em algum lugar (Data Centers).

