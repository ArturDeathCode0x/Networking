<h1 align="center">🌐 Modelo OSI — As 7 camadas na prática</h1>

<p align="center">
  <em>Open Systems Interconnection — da teoria ao diagnóstico e à segurança</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Redes-OSI-1E88E5?style=for-the-badge" alt="Redes">
  <img src="https://img.shields.io/badge/Seguran%C3%A7a-da%20Informa%C3%A7%C3%A3o-E53935?style=for-the-badge" alt="Segurança da Informação">
  <img src="https://img.shields.io/badge/Linux-comandos-43A047?style=for-the-badge&logo=linux&logoColor=white" alt="Linux">
</p>

<p align="center">
  <img src="img/osi-camadas.svg" alt="Diagrama colorido das 7 camadas do Modelo OSI" width="800">
</p>

---

## 📑 Índice

1. [As 7 camadas](#-as-7-camadas)
2. [Encapsulamento e desencapsulamento](#-encapsulamento)
3. [Mão na massa: comandos por camada](#-mão-na-massa-comandos-por-camada)
4. [Diagnóstico: em qual camada está o erro?](#-diagnóstico-em-qual-camada-está-o-erro)
5. [Segurança: ataques por camada](#-segurança-ataques-por-camada)
6. [OSI vs TCP/IP](#-osi-vs-tcpip)
7. [Como decorar](#-como-decorar)

---

## 📚 As 7 camadas

| Nº | Camada | O que faz | Unidade de dados | Exemplos | Dispositivos |
|:--:|--------|-----------|------------------|----------|--------------|
| 🟥 **7** | **Aplicação** | Serviços de rede utilizados pelos programas. | Dados | HTTP • HTTPS • DNS • SMTP | Proxy • WAF |
| 🟧 **6** | **Apresentação** | Formato, codificação, compressão e criptografia dos dados. | Dados | UTF-8 • JPEG • JSON • TLS | — |
| 🟨 **5** | **Sessão** | Estabelece, mantém e encerra sessões de comunicação. | Dados | Controle e sincronização de sessões | — |
| 🟩 **4** | **Transporte** | Organiza a comunicação entre aplicações usando portas. | Segmento (TCP) / Datagrama (UDP) | TCP • UDP | Firewall |
| 🟦 **3** | **Rede** | Endereçamento IP e escolha de caminhos entre redes. | Pacote | IPv4 • IPv6 • ICMP | Roteador |
| 🔵 **2** | **Enlace de Dados** | Organiza quadros e identifica dispositivos por endereço MAC. | Quadro | Ethernet • Wi-Fi • ARP | Switch • Placa de rede |
| 🟪 **1** | **Física** | Transmite bits por sinais elétricos, luz ou ondas de rádio. | Bits | Cabos • Fibra óptica • Rádio | Hub • Cabos |

> As camadas **7 → 1** representam o **envio** dos dados. No **recebimento**, o caminho é **1 → 7**.

---

## 📤 Encapsulamento

Quando um computador envia dados, **cada camada adiciona informações** (cabeçalhos) necessárias para a comunicação.

<p align="center">
  <img src="img/osi-encapsulamento.svg" alt="Encapsulamento: dados, segmento, pacote, quadro e bits" width="800">
</p>

| Etapa | Unidade de dados | O que acontece |
|-------|------------------|----------------|
| Camadas 7, 6 e 5 | **DADOS** | A aplicação gera os dados; são formatados e a sessão é controlada. |
| Camada 4 — Transporte | **SEGMENTO** / **DATAGRAMA** | Adiciona informações TCP/UDP (portas). |
| Camada 3 — Rede | **PACOTE** | Adiciona endereços IP de origem e destino. |
| Camada 2 — Enlace | **QUADRO** | Adiciona endereços MAC. |
| Camada 1 — Física | **BITS** `01010101...` | Transmite os sinais pelo meio físico (cabo, fibra ou Wi-Fi). |

### 📥 Desencapsulamento

No computador de destino acontece o **processo inverso**:

1. **Física** recebe os bits.
2. **Enlace** interpreta os quadros.
3. **Rede** interpreta os pacotes IP.
4. **Transporte** organiza os segmentos ou datagramas.
5. **Sessão, Apresentação e Aplicação** processam os dados recebidos.

> **Encapsulamento** é *adicionar* informações ao enviar.
> **Desencapsulamento** é *interpretar e remover* essas informações ao receber.

---

## 🛠️ Mão na massa: comandos por camada

Troque `wlan0` pelo nome da sua interface (descubra com `ip link`).

| Camada | Comando | Para que serve |
|:------:|---------|----------------|
| **1** | `ip link show wlan0` | Ver se o link está `UP` ou `DOWN` |
| **2** | `ip neigh` | Ver a tabela ARP (MACs dos vizinhos) |
| **3** | `ip addr show wlan0` • `ip route` | Ver IP e rota padrão |
| **3** | `ping -c 3 8.8.8.8` • `traceroute 8.8.8.8` | Testar alcance e caminho até outra rede |
| **4** | `ss -tuln` | Ver portas abertas na máquina |
| **4** | `nc -zv google.com 443` | Testar se uma porta responde |
| **5** | `ss -tn state established` | Ver conexões/sessões ativas |
| **6** | `file -i arquivo.txt` | Ver a codificação do arquivo |
| **6** | `openssl s_client -connect google.com:443` | Ver a negociação TLS |
| **7** | `dig google.com` | Testar DNS |
| **7** | `curl -v http://example.com` | Ver o diálogo HTTP |

### 🔬 Ver as camadas ao vivo no Wireshark

1. Abra o Wireshark (ou `sudo tcpdump -i wlan0 -n -e icmp`).
2. Em outro terminal: `ping -c 3 8.8.8.8`
3. Clique em um pacote e expanda:
   - **Frame** → camada 1 (bits capturados)
   - **Ethernet II** → camada 2 (MAC origem e destino)
   - **Internet Protocol** → camada 3 (IP origem e destino)
   - **ICMP** → o protocolo do ping
4. Repita com `curl http://example.com` e veja aparecer **TCP** (camada 4) e **HTTP** (camada 7).

---

## 🩺 Diagnóstico: em qual camada está o erro?

**Método:** teste de **baixo pra cima (1 → 7)** e **pare na primeira camada que falhar**.

| Camada | Teste | Sintoma de falha |
|:------:|-------|------------------|
| **1** | `ip link show wlan0` | `DOWN` ou `NO-CARRIER`; sinal fraco com muita perda de pacotes |
| **2** | `ip neigh` | Gateway aparece como `FAILED` ou `INCOMPLETE` |
| **3** | `ping <gateway>` e `ping 8.8.8.8` | Sem IP, sem rota, ou ping por IP falha |
| **4** | `nc -zv host porta` | `Connection refused` ou `timed out` |
| **7** | `dig` e `curl -I` | `ping` por IP funciona, por nome não (DNS); erros HTTP 4xx/5xx |
| **6** | `curl https://site` | Certificado expirado, erro TLS ou caracteres quebrados (`Ã§Ã£o`) |

### Exemplos rápidos

| Situação | Camada |
|----------|:------:|
| Cabo solto, Wi-Fi desligado | 1 |
| Switch/VLAN errada, ARP não resolve | 2 |
| Ping no gateway funciona, em `8.8.8.8` não | 3 |
| Ping funciona, mas a porta 22 recusa conexão | 4 |
| Ping por IP funciona, por nome não | 7 (DNS) |
| Porta 443 abre, mas o site retorna erro 503 | 7 |
| Certificado SSL expirado | 6 (ou 7, dependendo do material) |

> 💡 Se a camada **N** funciona, o problema está **acima** dela. Se falha, o problema está **nela** (ou abaixo, se você pulou algum teste).

---

## 🛡️ Segurança: ataques por camada

| Camada | Ataque comum | Como funciona | Defesa |
|:------:|--------------|---------------|--------|
| **7** | DNS poisoning, SQL Injection, XSS | Explora o serviço ou a aplicação | WAF, validação de entrada, DNSSEC |
| **6** | SSL stripping, cifras fracas | Rebaixa ou quebra a criptografia | HTTPS forçado (HSTS), TLS atualizado |
| **5** | Session hijacking | Rouba o cookie/token de sessão | Cookies `Secure`/`HttpOnly`, expiração de sessão |
| **4** | SYN flood, port scan | Esgota conexões ou mapeia portas abertas | Firewall, SYN cookies, limitação de taxa |
| **3** | IP spoofing, ICMP flood | Falsifica origem ou inunda a rede | Filtros de entrada, ACLs, limite de ICMP |
| **2** | ARP spoofing, MAC flooding | Envenena a tabela ARP ou lota a do switch | Dynamic ARP Inspection, port security |
| **1** | Grampo no cabo, jamming | Intercepta ou interfere no meio físico | Controle de acesso físico, fibra, criptografia |

> ⚠️ Teste ataques **apenas em laboratório próprio** (máquinas virtuais suas) ou com autorização por escrito.

---

## 🔁 OSI vs TCP/IP

| OSI (7 camadas) | TCP/IP (4 camadas) |
|-----------------|--------------------|
| 7 Aplicação | **Aplicação** |
| 6 Apresentação | **Aplicação** |
| 5 Sessão | **Aplicação** |
| 4 Transporte | **Transporte** |
| 3 Rede | **Internet** |
| 2 Enlace de Dados | **Acesso à rede** |
| 1 Física | **Acesso à rede** |

O OSI é o **modelo de referência** para estudo e diagnóstico. O TCP/IP é o modelo usado **na prática** pela internet.

---

## 🧠 Como decorar

**7 → 1:** **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing
*(Application, Presentation, Session, Transport, Network, Data Link, Physical)*

**1 → 7:** **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way

---

<p align="center">
  Feito por <a href="https://github.com/deathcode0x"><b>deathcode0x</b></a> • Estudo de Segurança da Informação 🛡️
</p>
