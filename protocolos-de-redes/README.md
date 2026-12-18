<h1 align="center">📡 Protocolos de Redes — Porta e Serviço</h1>

<p align="center">
  <em>Qual protocolo usa qual porta, e para qual serviço ele funciona, com laboratório prático</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Redes-Protocolos-1E88E5?style=for-the-badge" alt="Redes">
  <img src="https://img.shields.io/badge/Linux-laborat%C3%B3rio-43A047?style=for-the-badge&logo=linux&logoColor=white" alt="Linux">
  <img src="https://img.shields.io/badge/Ethical-Hacking-E53935?style=for-the-badge" alt="Ethical Hacking">
</p>

<p align="center">
  <img src="img/protocolo-porta-servico.svg" alt="Diagrama animado: protocolo, porta e serviço" width="800">
</p>

> **Como usar este material:** aprenda primeiro **qual serviço** cada protocolo atende e **em qual porta** ele funciona. Depois pratique em **laboratório autorizado**, observando portas, tráfego e ferramentas de diagnóstico.
> As portas indicadas são padrões comuns; as configurações podem variar.

**Legenda:** ⚠️ = sem criptografia ou legado/obsoleto • **—** = não usa porta (funciona direto sobre o IP ou dentro da rede local)

---

## ⭐ As portas mais importantes

| Porta | Protocolo | Serviço |
|:-----:|-----------|---------|
| **80** | HTTP ⚠️ | Sites e APIs sem criptografia |
| **443** | HTTPS | Sites e APIs seguros |
| **22** | SSH | Terminal remoto seguro e transferência de arquivos (SFTP/SCP) |
| **21** | FTP ⚠️ | Upload e download de arquivos em servidor |
| **23** | Telnet ⚠️ | Terminal remoto sem criptografia |
| **25** | SMTP | Envio de e-mail entre servidores |
| **53** | DNS | Tradução de nome de site em IP |
| **67/68** | DHCP | IP automático para os dispositivos da rede |
| **445** | SMB | Pastas e impressoras compartilhadas (Windows) |
| **3389** | RDP | Área de trabalho remota do Windows |

---

## 📑 Índice

1. [Comunicação e Internet](#-1-comunicação-e-internet)
2. [Protocolos Web](#-2-protocolos-web)
3. [Transferência e compartilhamento de arquivos](#-3-transferência-e-compartilhamento-de-arquivos)
4. [Acesso e administração remota](#-4-acesso-e-administração-remota)
5. [Nomes e configuração de rede](#-5-nomes-e-configuração-de-rede)
6. [E-mail](#-6-e-mail)
7. [Segurança e autenticação](#-7-segurança-e-autenticação)
8. [Roteamento e redundância](#-8-roteamento-e-redundância)
9. [Gerenciamento e monitoramento](#-9-gerenciamento-e-monitoramento)
10. [Rede local (LAN)](#-10-rede-local-lan)
11. [Protocolos importantes para Ethical Hacking](#-11-protocolos-importantes-para-ethical-hacking)
12. [Portas 80 e 443 em detalhe](#-portas-80-e-443-em-detalhe)
13. [Estados de porta e laboratório](#-estados-de-porta-e-laboratório)
14. [Ordem de estudo com laboratório](#-ordem-de-estudo-com-laboratório)

---

## 🌍 1. Comunicação e Internet

| Protocolo | Porta | Transporte | Serviço (para que funciona) | Exemplos |
|-----------|:-----:|:----------:|-----------------------------|----------|
| **TCP** | — | — | Transporte confiável e orientado à conexão; é a base de HTTP, SSH, SMTP, FTP... | Todo serviço que precisa de entrega garantida |
| **UDP** | — | — | Transporte sem conexão e leve; é a base de DNS, DHCP, NTP, SNMP... | Voz, vídeo, jogos, consultas rápidas |
| **IP** (IPv4/IPv6) | — | — | Endereçamento e encaminhamento de pacotes entre redes | Toda comunicação na Internet |
| **ICMP** | — | — | Mensagens de controle e diagnóstico | `ping`, `traceroute` |
| **IGMP** | — | — | Gerenciamento de grupos multicast IPv4 | IPTV, transmissões em grupo na rede local |
| **ARP** | — | — | Descobre o endereço MAC associado a um IPv4 na rede local | `ip neigh`, `arp -a` |
| **RARP** ⚠️ | — | — | Protocolo legado para descobrir IP a partir do MAC | Substituído pelo DHCP |

> 💡 TCP e UDP **carregam** as portas. Os números abaixo são as portas TCP/UDP dos serviços.

## 🌐 2. Protocolos Web

| Protocolo | Porta | Transporte | Serviço (para que funciona) | Exemplos |
|-----------|:-----:|:----------:|-----------------------------|----------|
| **HTTP** ⚠️ | **80** | TCP | Sites e APIs, em texto puro | Apache, Nginx, IIS |
| **HTTPS** | **443** | TCP | Sites e APIs protegidos por TLS | Nginx, Apache, Cloudflare |
| **HTTP/2** | **443** | TCP | HTTPS mais rápido, com multiplexação | Navegadores e servidores modernos |
| **HTTP/3** | **443** | UDP | HTTP executado sobre QUIC | Google, Cloudflare |
| **QUIC** | **443** | UDP | Transporte moderno baseado em UDP, usado pelo HTTP/3 | Chrome, Firefox |

## 📁 3. Transferência e compartilhamento de arquivos

| Protocolo | Porta | Transporte | Serviço (para que funciona) | Exemplos |
|-----------|:-----:|:----------:|-----------------------------|----------|
| **FTP** ⚠️ | **21** (controle) • **20** (dados, modo ativo) | TCP | Upload e download de arquivos em servidor | vsftpd, ProFTPD, FileZilla |
| **SFTP** | **22** | TCP | Transferência segura de arquivos sobre SSH | OpenSSH, FileZilla |
| **FTPS** | **21** (explícito) ou **990** (implícito) | TCP | FTP protegido por TLS; as portas dependem do modo | FileZilla, vsftpd com TLS |
| **TFTP** ⚠️ | **69** | UDP | Transferência simples, sem autenticação: boot de rede e firmware | tftpd-hpa, roteadores, telefones IP |
| **SCP** | **22** | TCP | Cópia de arquivos usando SSH | `scp arquivo usuario@host:/pasta` |
| **SMB** | **445** | TCP | Compartilhamento de arquivos e impressoras | Windows, Samba |
| **NFS** | **2049** | TCP/UDP | Compartilhamento de pastas entre Linux/Unix | nfs-kernel-server |

## 🖥️ 4. Acesso e administração remota

| Protocolo | Porta | Transporte | Serviço (para que funciona) | Exemplos |
|-----------|:-----:|:----------:|-----------------------------|----------|
| **SSH** | **22** | TCP | Terminal remoto e execução segura de comandos | OpenSSH, PuTTY |
| **Telnet** ⚠️ | **23** | TCP | Terminal remoto **sem criptografia** (legado, ainda em equipamentos antigos) | `telnet`, PuTTY |
| **RDP** | **3389** | TCP/UDP | Área de trabalho remota do Windows | `mstsc`, Remmina |
| **VNC** | **5900+** | TCP | Controle remoto gráfico; as portas variam | TigerVNC, RealVNC |
| **WinRM** | **5985** (HTTP) • **5986** (HTTPS) | TCP | Gerenciamento remoto de máquinas Windows | PowerShell Remoting |

## 🔎 5. Nomes e configuração de rede

| Protocolo | Porta | Transporte | Serviço (para que funciona) | Exemplos |
|-----------|:-----:|:----------:|-----------------------------|----------|
| **DNS** | **53** | TCP/UDP | Traduz nomes de domínio em IP | BIND, Unbound, dnsmasq |
| **DHCP** | **67** (servidor) • **68** (cliente) | UDP | Distribui IP e parâmetros de rede automaticamente | Roteadores, dnsmasq, ISC DHCP |
| **mDNS** | **5353** | UDP | Resolução de nomes `.local` na rede local | Avahi, Bonjour (impressoras, AirPlay) |
| **LLMNR** ⚠️ | **5355** | UDP/TCP | Resolução de nomes local, comum em ambientes Windows | Windows |
| **NetBIOS** ⚠️ | **137/138** (UDP) • **139** (TCP) | UDP/TCP | Serviços legados de nomes e sessão | Windows antigo, Samba |

## ✉️ 6. E-mail

| Protocolo | Porta | Transporte | Serviço (para que funciona) | Exemplos |
|-----------|:-----:|:----------:|-----------------------------|----------|
| **SMTP** | **25** | TCP | Envio e retransmissão de e-mails entre servidores | Postfix, Exim |
| **SMTP Submission** | **587** | TCP | Envio autenticado por clientes de e-mail | Outlook, Thunderbird |
| **SMTP sobre TLS** | **465** | TCP | Envio com TLS implícito | Gmail, Outlook |
| **POP3 / POP3S** | **110** / **995** | TCP | Baixa o e-mail para o computador | Dovecot |
| **IMAP / IMAPS** | **143** / **993** | TCP | Acessa e sincroniza o e-mail direto no servidor | Dovecot, Gmail |

## 🔐 7. Segurança e autenticação

| Protocolo | Porta | Transporte | Serviço (para que funciona) | Exemplos |
|-----------|:-----:|:----------:|-----------------------------|----------|
| **TLS** | — | — | Protege dados em trânsito com criptografia e autenticação; não tem porta própria e protege outros serviços (443, 465, 993...) | HTTPS, e-mail seguro |
| **SSL** ⚠️ | — | — | Antecessor **obsoleto** do TLS; não deve ser usado | — |
| **IPsec** | — | — | Protege comunicações no nível do IP, comum em VPNs | VPN site-to-site |
| **IKE / IKEv2** | **500** • **4500** | UDP | Negocia parâmetros e chaves para o IPsec | strongSwan, Libreswan |
| **Kerberos** | **88** | TCP/UDP | Autenticação baseada em tickets (login único em domínio) | Active Directory |
| **RADIUS** | **1812** (autenticação) • **1813** (contabilização) | UDP | Autenticação, autorização e contabilização de acesso | FreeRADIUS, Wi-Fi corporativo |
| **TACACS+** | **49** | TCP | Controle centralizado de acesso administrativo | Login em switches e roteadores |
| **EAP** | — | — | Estrutura de autenticação usada, por exemplo, em redes corporativas | 802.1X com RADIUS |
| **WPA2 / WPA3** | — | — | Mecanismos de segurança para redes Wi-Fi | Roteadores Wi-Fi |

## 🧭 8. Roteamento e redundância

| Protocolo | Porta | Transporte | Serviço (para que funciona) | Exemplos |
|-----------|:-----:|:----------:|-----------------------------|----------|
| **RIP** | **520** | UDP | Roteamento interno simples, por vetor de distância | Redes pequenas |
| **OSPF** | — (protocolo IP 89) | — | Roteamento interno baseado em estado de enlace | FRRouting, Cisco |
| **BGP** | **179** | TCP | Troca de rotas entre sistemas autônomos na Internet | Provedores de Internet |
| **EIGRP** | — (protocolo IP 88) | — | Roteamento avançado associado à Cisco | Cisco |
| **IS-IS** | — | — | Roteamento interno baseado em estado de enlace | Redes de provedores |
| **VRRP** | — (protocolo IP 112) | — | Redundância de gateway padrão | keepalived |
| **HSRP** | **1985** | UDP | Redundância de gateway, desenvolvido pela Cisco | Cisco |

> 💡 OSPF, EIGRP e VRRP **não usam portas TCP/UDP**: rodam direto sobre o IP, com número de protocolo próprio. Por isso não aparecem num `nmap` de portas.

## 📊 9. Gerenciamento e monitoramento

| Protocolo | Porta | Transporte | Serviço (para que funciona) | Exemplos |
|-----------|:-----:|:----------:|-----------------------------|----------|
| **SNMP** | **161** (consultas) • **162** (traps) | UDP | Monitoramento e gerenciamento de equipamentos | Zabbix, LibreNMS, `snmpd` |
| **Syslog** ⚠️ | **514** | UDP | Centralização de mensagens de log | rsyslog, syslog-ng |
| **NTP** | **123** | UDP | Sincronização de relógios | chrony, ntpd |
| **NetFlow** | **2055** (comum, configurável) | UDP | Exporta informações sobre fluxos de tráfego | ntopng, nfdump |
| **IPFIX** | **4739** | UDP/TCP | Formato/protocolo padrão para exportar fluxos de tráfego | ntopng, nfdump |
| **LLDP** | — | — | Descobre dispositivos vizinhos na rede local | lldpd |
| **CDP** | — | — | Descoberta de dispositivos vizinhos Cisco | Switches Cisco |

## 🔌 10. Rede local (LAN)

| Protocolo | Porta | Transporte | Serviço (para que funciona) | Exemplos |
|-----------|:-----:|:----------:|-----------------------------|----------|
| **Ethernet** (IEEE 802.3) | — | — | Redes locais cabeadas | Cabos, switches |
| **Wi-Fi** (IEEE 802.11) | — | — | Redes locais sem fio | Roteadores Wi-Fi |
| **VLAN** (IEEE 802.1Q) | — | — | Segmenta a rede em redes lógicas separadas | Visitantes × funcionários |
| **STP** | — | — | Evita loops em redes Ethernet com switches | Switches gerenciáveis |
| **RSTP** | — | — | Versão do STP de convergência mais rápida | Switches gerenciáveis |
| **LACP** | — | — | Negocia a agregação de vários links em um só | Servidores e switches |
| **PPP** | — | — | Enlace ponto a ponto | Links dedicados |
| **PPPoE** | — | — | Transporta PPP sobre Ethernet: conexão de provedor com usuário e senha | Internet residencial (ADSL/fibra) |

---

## 🎯 11. Protocolos importantes para Ethical Hacking

| Protocolo | Porta | O que estudar | Pratique (somente em laboratório autorizado) |
|-----------|:-----:|---------------|----------------------------------------------|
| **HTTP/HTTPS** | 80 / 443 | Métodos, cabeçalhos, cookies, sessões e requisições | `curl -v http://localhost:3000` • DevTools (F12 → Network) |
| **DNS** | 53 | Consultas, registros e transferência de zona autorizada | `dig exemplo.com ANY` • `dig +trace exemplo.com` |
| **SMB** | 445 | Compartilhamentos, versões e permissões | `smbclient -L //IP-DO-LAB -N` |
| **LDAP** | 389 / 636 | Acesso a serviços de diretório (LDAPS na 636) | `ldapsearch -x -H ldap://IP-DO-LAB -b "dc=lab,dc=local"` |
| **Kerberos** | 88 | Tickets e autenticação em domínios | Em um domínio de laboratório: `klist` e `kinit usuario` |
| **SSH** | 22 | Autenticação por senha e por chave pública | `ssh-keygen -t ed25519` • `ssh -v usuario@IP-DO-LAB` |
| **ARP / ICMP** | — | Resolução de endereços e testes de conectividade | `ip neigh` • `ping -c 3 IP` • `traceroute IP` |
| **SNMP** | 161 | Comunidades, versões e exposição de informações | `snmpwalk -v2c -c public IP-DO-LAB` |

---

## 🚪 Portas 80 e 443 em detalhe

O **IP** identifica a máquina; a **porta** identifica qual serviço dentro dela recebe os dados. IP + porta formam um *socket*. A porta vai de **0 a 65535**, e TCP e UDP têm espaços separados (`53/tcp` e `53/udp` são diferentes).

```text
Navegador (cliente)                      Servidor web
192.168.1.10 : 52144   ───────────────►  203.0.113.10 : 443
 └ porta de origem aleatória              └ porta do serviço (HTTPS)
```

| Faixa | Nome | Uso |
|:-----:|------|-----|
| **0–1023** | Bem conhecidas | Serviços padrão (80, 443, 22, 53...). No Linux, só o root abre portas aqui. |
| **1024–49151** | Registradas | Aplicações (3306 MySQL, 5432 PostgreSQL, 8080 HTTP alternativo...). |
| **49152–65535** | Dinâmicas | O cliente usa uma porta de origem aleatória aqui (no Linux, por padrão, 32768–60999). |

| | Porta 80 (HTTP) | Porta 443 (HTTPS) |
|---|:---:|:---:|
| Serviço | Sites e APIs | Sites e APIs |
| Transporte | TCP | TCP (e UDP no HTTP/3) |
| Criptografia | ❌ não | ✅ TLS |
| Cadeado e certificado | ❌ | ✅ |
| Dá para ler a senha na rede? | ⚠️ sim | Não |
| Uso atual | Redirecionar para HTTPS (`301`) | Tráfego real do site |
| Alternativas comuns | 8080, 8000, 3000 | 8443 |
| Filtro do Wireshark | `tcp.port == 80` ou `http` | `tcp.port == 443` ou `tls` |

> 💡 Ao liberar HTTPS no firewall, libere **TCP e UDP na 443**, porque o HTTP/3 usa UDP.

---

## 🚦 Estados de porta e laboratório

| Estado | O que significa | Como aparece |
|--------|-----------------|--------------|
| **Aberta** | Há um serviço escutando e respondendo | `nc` conecta; o `nmap` mostra `open` |
| **Fechada** | A máquina responde, mas nada escuta ali | `Connection refused`; o `nmap` mostra `closed` |
| **Filtrada** | Um firewall descarta o pacote sem responder | `timed out`; o `nmap` mostra `filtered` |

```bash
# Quais portas a minha máquina tem abertas, e qual programa é dono de cada uma
sudo ss -tulnp

# Qual serviço usa cada porta, direto da tabela do sistema
grep -E '^(http|https|ssh|domain|smtp|ftp)\s' /etc/services

# Ver a porta 80 e a 443 em ação
curl -v http://example.com  2>&1 | grep -iE "connected to|< HTTP"
curl -v https://example.com 2>&1 | grep -iE "connected to|SSL connection|< HTTP"

# Testar portas
nc -zv example.com 80 443

# Detectar estado e serviço (SOMENTE em máquina sua ou autorizada)
nmap -sV -p 22,80,443 IP-DO-LAB
```

**🎯 Missão: abra sua própria porta e veja o texto puro**

1. No terminal: `python3 -m http.server 8000`
2. Em outro terminal: `sudo ss -tulnp | grep 8000` (o Python aparece escutando na porta 8000).
3. Abra o Wireshark na interface `lo` com o filtro `tcp.port == 8000`.
4. Rode `curl -v http://localhost:8000` e veja a requisição `GET` e a resposta `200 OK` **legíveis**: é HTTP, sem TLS.
5. Pare o servidor (`Ctrl+C`) e repita o `curl`: o erro agora é `Connection refused`, ou seja, **porta fechada**.

---

## 🧪 Ordem de estudo com laboratório

Cada etapa tem um comando para ver o protocolo funcionando e um filtro do Wireshark para vê-lo no tráfego.

### 1️⃣ Ethernet, MAC, ARP e IP
```bash
ip link show            # interface e MAC
ip addr show            # endereço IP
ip neigh                # tabela ARP (IP → MAC dos vizinhos)
```
🔬 Wireshark: `arp`

### 2️⃣ TCP, UDP e ICMP
```bash
ping -c 3 8.8.8.8                 # ICMP
ss -tuln                          # portas TCP/UDP em escuta
nc -zv exemplo.com 443            # testa uma porta TCP
```
🔬 Wireshark: `icmp` • `tcp.flags.syn == 1` • `udp`

### 3️⃣ DHCP e DNS
```bash
ip route                          # gateway recebido (normalmente via DHCP)
resolvectl status                 # servidores DNS em uso
dig exemplo.com                   # consulta DNS (porta 53)
dig +trace exemplo.com            # raiz → TLD → autoritativo
```
🔬 Wireshark: `bootp` (DHCP, portas 67/68) • `dns`

### 4️⃣ HTTP e HTTPS
```bash
curl -v http://example.com        # porta 80: requisição e resposta completas
curl -IL http://github.com        # cabeçalhos e redirecionamentos
openssl s_client -connect github.com:443   # porta 443: handshake TLS
```
🔬 Wireshark: `http` • `tls.handshake`

### 5️⃣ SSH, FTP/SFTP e SMB
```bash
ssh-keygen -t ed25519             # par de chaves
ssh usuario@IP-DO-LAB             # porta 22: acesso remoto
sftp usuario@IP-DO-LAB            # porta 22: transferência sobre SSH
smbclient -L //IP-DO-LAB -N       # porta 445: lista compartilhamentos do laboratório
```
🔬 Wireshark: `ssh` • `smb2` • `ftp` (compare o texto puro do FTP com o SFTP)

### 6️⃣ VLAN, STP e roteamento (OSPF/BGP)
```bash
sudo ip link add link eth0 name eth0.10 type vlan id 10   # VLAN 10 de laboratório
traceroute -A 8.8.8.8             # cada salto com o número do sistema autônomo (BGP)
```
🔬 Wireshark: `vlan` • `stp` • `ospf`
💡 Para OSPF/BGP de verdade, monte um laboratório com roteadores virtuais (GNS3, Packet Tracer ou FRRouting).

### 7️⃣ TLS, IPsec, RADIUS e Kerberos
```bash
openssl s_client -connect exemplo.com:443 -tls1_3   # versão e cifra negociadas
ip xfrm state                     # associações de segurança IPsec ativas
```
🔬 Wireshark: `tls` • `isakmp` • `radius` • `kerberos`

### 8️⃣ SNMP, Syslog e NTP
```bash
snmpwalk -v2c -c public IP-DO-LAB       # porta 161: SNMP em equipamento de laboratório
logger "teste de syslog"                # gera uma mensagem de log
journalctl -n 5                         # vê a mensagem registrada
timedatectl status                      # sincronização de relógio (NTP, porta 123)
```
🔬 Wireshark: `snmp` • `syslog` • `ntp`

---

## 🛡️ Notas de segurança

- **Telnet, FTP, TFTP, HTTP, Syslog e SNMPv1/v2c** trafegam dados (e muitas vezes senhas) em texto puro. Prefira **SSH, SFTP, HTTPS e SNMPv3**.
- **LLMNR, mDNS e NetBIOS** podem ser abusados para falsificar respostas de nomes na rede local. Em ambientes corporativos costumam ser desativados.
- **SSL** é obsoleto e deve ser substituído por **TLS 1.2 ou 1.3**.
- Teste varreduras (`nmap`) e capturas **apenas em redes e máquinas suas** ou com autorização por escrito.

---

## 📝 Observação

Esta é uma lista de protocolos e tecnologias importantes, **não uma lista literalmente completa** de todos os protocolos existentes. Alguns itens, como Ethernet, Wi-Fi, VLAN e WPA, são padrões ou tecnologias relacionadas à comunicação em rede, e não protocolos de transporte da mesma categoria.

---

<p align="center">
  Feito por <a href="https://github.com/deathcode0x"><b>deathcode0x</b></a> • Estudo de Segurança da Informação 🛡️
</p>
