# Arquitetura de Redes: Modelos de Referência OSI e TCP/IP

Este repositório documenta os fundamentos teóricos e arquiteturais das redes de computadores, estabelecendo um estudo comparativo entre o **Modelo de Referência OSI (Open Systems Interconnection)** e a **Arquitetura TCP/IP (Transmission Control Protocol / Internet Protocol)**.

---

## 1. Fundamentação Teórica

A comunicação entre sistemas computacionais heterogêneos exige a padronização de interfaces e regras sintáticas e semânticas — denominadas **protocolos**. Para mitigar a complexidade do projeto de redes, utiliza-se o princípio da **arquitetura em camadas** (modularização), no qual cada nível oferece serviços específicos à camada imediatamente superior, abstraindo os detalhes de implementação das camadas inferiores.

### 1.1 Modelo de Referência OSI
Desenvolvido pela *International Organization for Standardization* (ISO) na década de 1980 (padrão ISO/IEC 7498), o modelo OSI é um **framework conceitual** composto por **7 camadas**. Seu objetivo principal é servir como referência teórica para o ensino, a padronização e o diagnóstico de falhas em redes, dissociando explicitamente três conceitos: *serviços*, *interfaces* e *protocolos*.

### 1.2 Arquitetura TCP/IP
Originada das pesquisas da DARPA (ARPANET) e formalizada por Vint Cerf e Bob Kahn, a pilha TCP/IP consolidou-se como o **padrão de facto** da Internet moderna. Diferentemente do modelo OSI — onde a teoria precedeu a implementação —, no TCP/IP os protocolos foram desenvolvidos primeiro, originando posteriormente um modelo abstrato de **4 camadas** (frequentemente representado em 5 camadas na literatura acadêmica de Tanenbaum e Kurose ao separar a camada Física da camada de Enlace).

---

## 2. Mapeamento Comparativo: OSI vs. TCP/IP

A tabela a seguir sintetiza a correspondência estrutural, as unidades de dados de protocolo (<abbr title="Protocol Data Unit">PDU</abbr>) e os principais protocolos associados a cada nível:

| Camada OSI | Camada TCP/IP | PDU | Função Principal | Protocolos e Padrões |
| :--- | :--- | :--- | :--- | :--- |
| **7. Aplicação** | **Aplicação** | Dados | Interface direta com processos do usuário e serviços de rede. | HTTP/HTTPS, DNS, SMTP, FTP, SSH |
| **6. Apresentação** | **Aplicação** | Dados | Tradução de sintaxe, codificação, compressão e criptografia. | TLS/SSL, JPEG, ASCII, UTF-8 |
| **5. Sessão** | **Aplicação** | Dados | Estabelecimento, gerenciamento e sincronização de diálogos. | NetBIOS, RPC, sockets de sessão |
| **4. Transporte** | **Transporte** | Segmento / Datagrama | Comunicação fim-a-fim (*end-to-end*), controle de fluxo e congestionamento. | TCP, UDP, SCTP, QUIC |
| **3. Rede** | **Internet** | Pacote | Endereçamento lógico global e roteamento entre redes distintas. | IPv4, IPv6, ICMP, IPSec, BGP |
| **2. Enlace de Dados** | **Acesso à Rede** | Quadro (*Frame*) | Endereçamento físico (MAC), detecção de erros e controle de acesso ao meio. | Ethernet (IEEE 802.3), Wi-Fi (802.11), ARP |
| **1. Física** | **Acesso à Rede** | Bit | Transmissão bruta de bits através de sinais elétricos, ópticos ou eletromagnéticos. | Cabos UTP, Fibra Óptica, Rádio (RF) |

---

## 3. Detalhamento das Camadas (Abordagem TCP/IP)

### 3.1 Camada de Aplicação
Agrupa as funcionalidades das camadas de **Aplicação, Apresentação e Sessão** do modelo OSI. Na arquitetura TCP/IP, a responsabilidade pela formatação de dados e pelo controle de sessão é delegada diretamente às aplicações finais, evitando sobrecarga (*overhead*) no núcleo da rede.

### 3.2 Camada de Transporte
Garante a transferência lógica de dados entre processos executados em *hosts* distintos:
* **TCP (*Transmission Control Protocol*):** Orientado à conexão, confiável, com entrega ordenada, controle de fluxo (janela deslizante) e controle de congestionamento.
* **UDP (*User Datagram Protocol*):** Não orientado à conexão, não confiável (*best-effort*), com baixa latência e cabeçalho reduzido, indicado para aplicações em tempo real (VoIP, streaming, DNS).

### 3.3 Camada de Internet (Rede)
Responsável pela interconexão de redes autônomas e pelo encaminhamento de pacotes da origem ao destino final através de múltiplos saltos (*hops*):
* Utiliza endereçamento lógico hierárquico (**IPv4** de 32 bits ou **IPv6** de 128 bits).
* Opera de forma não orientada à conexão (*stateless*), delegando a recuperação de pacotes perdidos às camadas superiores.

### 3.4 Camada de Acesso à Rede (Host-Rede)
Engloba as camadas de **Enlace e Física** do modelo OSI. A especificação TCP/IP não define protocolos rígidos para este nível, exigindo apenas que o protocolo utilizado seja capaz de encapsular datagramas IP em quadros compatíveis com o meio físico local (ex.: Ethernet, Wi-Fi, PPP).

---

## 4. Processo de Encapsulamento

Durante a transmissão, os dados percorrem a pilha de protocolos de cima para baixo (*top-down*). Cada camada adiciona suas próprias informações de controle (cabeçalhos ou *headers*) à carga útil (*payload*) recebida da camada superior:

```text
[ Dados da Aplicação ]                                        -> Camada de Aplicação
[ Cabeçalho TCP | Dados ]                                     -> Camada de Transporte (Segmento)
[ Cabeçalho IP  | Cabeçalho TCP | Dados ]                     -> Camada de Internet (Pacote)
[ Cabeçalho MAC | Cabeçalho IP  | Cabeçalho TCP | Dados | FCS ] -> Camada de Acesso à Rede (Quadro)