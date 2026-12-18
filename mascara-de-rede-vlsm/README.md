# Arquitetura de Redes, Protocolos TCP/IP, Cálculo de Sub-redes (VLSM) e Segurança da Informação

![Comparação entre os modelos OSI e TCP/IP](./docs/osi-vs-tcpip.png)

Este repositório reúne a fundamentação teórica e prática de **Redes de Computadores**, cobrindo desde a estrutura conceitual dos modelos **OSI** e **TCP/IP** até o guia completo de **endereçamento IPv4**, **conversão binária**, **máscaras de rede**, **broadcast**, **dimensionamento de sub-redes por setor (VLSM)** e **arquitetura de Segurança da Informação (Intranet, DMZ, VPN e Zero Trust)**.

---

## 1. Modelos de Referência: OSI vs. TCP/IP

Para que dispositivos distintos se comuniquem em uma rede, utiliza-se uma arquitetura modular dividida em **camadas**, onde cada nível executa uma função específica e entrega dados encapsulados para a camada seguinte.

### 1.1 Mapeamento Comparativo

| Camada OSI (7 Camadas) | Camada TCP/IP (4 Camadas) | Unidade de Dados (PDU) | Responsabilidade Principal | Exemplos de Protocolos |
| :--- | :--- | :--- | :--- | :--- |
| **7. Aplicação** | **Aplicação** | Dados | Interface com o usuário e serviços de rede. | HTTP/HTTPS, DNS, SMTP, FTP, SSH |
| **6. Apresentação** | **Aplicação** | Dados | Codificação, compressão e criptografia de dados. | TLS/SSL, UTF-8, JPEG |
| **5. Sessão** | **Aplicação** | Dados | Controle, abertura e encerramento de sessões. | RPC, NetBIOS, Sockets |
| **4. Transporte** | **Transporte** | Segmento / Datagrama | Entrega fim-a-fim (*end-to-end*), portas e controle de fluxo. | TCP (confiável), UDP (rápido) |
| **3. Rede** | **Internet** | Pacote | Endereçamento lógico (IP), máscaras e roteamento entre redes. | IPv4, IPv6, ICMP, ARP |
| **2. Enlace de Dados** | **Acesso à Rede** | Quadro (*Frame*) | Endereçamento físico (MAC) e detecção de erros no meio. | Ethernet (802.3), Wi-Fi (802.11) |
| **1. Física** | **Acesso à Rede** | Bit | Transmissão física de sinais elétricos, ópticos ou rádio. | Cabo UTP, Fibra Óptica, RF |

### 1.2 Processo de Encapsulamento
Na origem, cada camada adiciona seu cabeçalho (*header*) antes de enviar o dado para baixo; no destino, os cabeçalhos são removidos de baixo para cima:

```text
[ Dados da Aplicação ]                                          -> Camada de Aplicação
[ Cabeçalho TCP | Dados ]                                       -> Camada de Transporte (Segmento)
[ Cabeçalho IP  | Cabeçalho TCP | Dados ]                       -> Camada de Internet (Pacote)
[ Cabeçalho MAC | Cabeçalho IP  | Cabeçalho TCP | Dados | FCS ] -> Camada de Acesso à Rede (Quadro)
```

---

## 2. Endereçamento IPv4, Binário e Máscara de Rede

Um endereço **IPv4** possui **32 bits**, divididos em **4 octetos** de 8 bits cada (ex.: `192.168.1.45`). Cada bit dentro de um octeto tem um **peso fixo** baseado em potências de 2, da esquerda para a direita:

![Tabela de Atalho de Sub-redes](./docs/tabela-atalho-subredes.png)

| Posição do Bit | 1º Bit | 2º Bit | 3º Bit | 4º Bit | 5º Bit | 6º Bit | 7º Bit | 8º Bit |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Potência de 2** | $2^7$ | $2^6$ | $2^5$ | $2^4$ | $2^3$ | $2^2$ | $2^1$ | $2^0$ |
| **Valor da Tabela** | **128** | **64** | **32** | **16** | **8** | **4** | **2** | **1** |
| **CIDR no 4º Octeto** | `/25` | `/26` | `/27` | `/28` | `/29` | `/30` | `/31` | `/32` |

### 2.1 Passo 1 — Conversão Decimal para Binário (Método da Subtração)

![Passo 1: Conversão Decimal para Binário](./docs/passo1-decimal-binario.png)

Para converter qualquer número decimal (de `0` a `255`) para binário, percorre-se a tabela da esquerda para a direita perguntando: *"O valor da coluna cabe no resto?"*
* **Se SIM:** marca **`1`** e subtrai o valor.
* **Se NÃO:** marca **`0`** e avança para o próximo bit.

**Exemplo (`192.168.1.45`):**
* **192** = `128 + 64` = **`11000000`**
* **168** = `128 + 32 + 8` = **`10101000`**
* **1** = `1` = **`00000001`**
* **45** = `32 + 8 + 4 + 1` = **`00101101`**

### 2.2 Passo 2 — Máscara de Rede e Notação CIDR

![Passo 2: Máscara de Rede e CIDR em Binário](./docs/passo2-mascara-cidr.png)

A **Máscara de Rede** (*Subnet Mask*) atua como um filtro de 32 bits:
* **Bits `1`:** travam a parte do IP que identifica a **Rede**.
* **Bits `0`:** liberam a parte do IP que identifica os **Hosts**.

Para obter a máscara decimal a partir do tamanho do bloco escolhido na tabela (`128, 64, 32...`), basta somar os pesos da esquerda para a direita **até** o valor do bloco:
* Bloco de **64** (`/26`): `128 + 64 = 192` → **`255.255.255.192`**
* Bloco de **32** (`/27`): `128 + 64 + 32 = 224` → **`255.255.255.224`**
* Bloco de **8** (`/29`): `128 + 64 + 32 + 16 + 8 = 248` → **`255.255.255.248`**
* Bloco de **4** (`/30`): `128 + 64 + 32 + 16 + 8 + 4 = 252` → **`255.255.255.252`**

### 2.3 Passo 3 — Como o Computador Descobre a Rede (Operação Lógica `AND`)

![Passo 3: Operação Lógica AND Bit a Bit](./docs/passo3-operacao-and.png)

Para decidir se um destino está na mesma rede local ou se precisa enviar o pacote ao **roteador (gateway)**, o sistema executa a operação **`AND`** bit a bit (`1 AND 1 = 1`; qualquer outro caso `= 0`):

```text
IP (192.168.1.45):       11000000 . 10101000 . 00000001 . 00101101
Máscara (255.255.255.0): 11111111 . 11111111 . 11111111 . 00000000
------------------------------------------------------------------
Rede Resultante (AND):   11000000 . 10101000 . 00000001 . 00000000 -> 192.168.1.0
```

---

## 3. O Papel do Broadcast, a Regra do `- 2` e o Macete do Salto

![Passo 4: O Endereço de Broadcast em Binário](./docs/passo4-broadcast-binario.png)

Em toda sub-rede IPv4, **2 endereços são reservados** e **nunca podem ser atribuídos a computadores ou dispositivos**:
1. **Endereço de Rede (Primeiro IP do bloco):** todos os bits de host em `0`.
2. **Endereço de Broadcast (Último IP do bloco):** todos os bits de host em `1`. Envia pacotes simultaneamente para todos os hosts daquela sub-rede (usado por DHCP e ARP) e é bloqueado pelos roteadores.

Por isso, a fórmula de hosts utilizáveis sempre subtrai 2:

$$	ext{Hosts Utilizáveis} = 2^h - 2$$

### Macete Prático para Não Errar o Broadcast:
1. Pegue o **endereço de rede atual** (ex.: `.0`).
2. Some o **tamanho do bloco (salto)** da tabela (ex.: `+ 64`) para achar o **próximo endereço de rede** (`.64`).
3. O **Broadcast** da rede atual é sempre **1 número antes da próxima rede** (`.63`).
4. Os **Hosts Utilizáveis** ficam no miolo: de `Rede + 1` (`.1`) até `Broadcast - 1` (`.62`).

---

## 4. Projeto Prático: Divisão de Sub-redes por Setor (VLSM)

![Passo 5: Cálculo VLSM Completo por Setor](./docs/passo5-calculo-vlsm.png)

O **VLSM (*Variable Length Subnet Mask*)** permite fatiar a rede **`192.168.1.0/24`** em blocos sob medida para cada setor, ordenando sempre do **maior para o menor**:

| Setor | Demanda | CIDR | Máscara Decimal | Bloco (Salto) | Hosts Úteis | Endereço de Rede | Faixa de Hosts Utilizáveis | Broadcast |
| :--- | :---: | :---: | :--- | :---: | :---: | :--- | :--- | :--- |
| **Financeiro** | ~60 PCs | `/26` | `255.255.255.192` | 64 | **62** | `192.168.1.0` | `192.168.1.1` – `192.168.1.62` | `192.168.1.63` |
| **TI** | 4 PCs | `/29` | `255.255.255.248` | 8 | **6** | `192.168.1.64` | `192.168.1.65` – `192.168.1.70` | `192.168.1.71` |
| **Link Roteador** | 2 IPs | `/30` | `255.255.255.252` | 4 | **2** | `192.168.1.72` | `192.168.1.73` – `192.168.1.74` | `192.168.1.75` |
| *Espaço Livre* | — | — | — | *180* | — | `192.168.1.76` | *Disponível para expansão até `.255`* | — |

---

## 5. Intranet, VPN e Segurança da Informação

![Arquitetura de Segurança: Intranet, DMZ e VPN](./docs/seguranca-intranet-vpn.png)

* **Intranet:** rede privada interna restrita à organização, isolada da Internet pública e segmentada por VLANs/sub-redes para evitar movimento lateral de ameaças.
* **DMZ (*Demilitarized Zone*):** sub-rede intermediária entre dois firewalls onde ficam servidores acessíveis externamente (Web, DNS, E-mail), protegendo a Intranet interna.
* **VPN (*Virtual Private Network*):** cria um túnel criptografado (WireGuard, OpenVPN, IPsec) sobre redes públicas para conectar trabalhadores remotos ou filiais à Intranet com segurança.
* **Defesa em Profundidade e Zero Trust:** múltiplas camadas de proteção (firewalls, segmentação, IDS/IPS, MFA e criptografia) combinadas com verificação contínua de identidade e acesso.

---

## 6. Estrutura de Pastas do Repositório

```text
arquitetura-redes-vlsm-seguranca/
├── README.md
└── docs/
    ├── osi-vs-tcpip.png
    ├── tabela-atalho-subredes.png
    ├── passo1-decimal-binario.png
    ├── passo2-mascara-cidr.png
    ├── passo3-operacao-and.png
    ├── passo4-broadcast-binario.png
    ├── passo5-calculo-vlsm.png
    └── seguranca-intranet-vpn.png
```
