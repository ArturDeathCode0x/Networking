# Estudo de Rede Local (LAN) — NAT e Endereçamento IP

**Autor:** DeathCode  
**Área de estudo:** Redes de Computadores / Infraestrutura de Redes  
**Tema:** Rede local, endereçamento IPv4, roteador e NAT

## 1. Objetivo

Este estudo representa uma pequena rede local (LAN) com três dispositivos conectados a um roteador. O objetivo é compreender como os dispositivos utilizam endereços IP privados para se comunicar na rede interna e como o roteador permite o acesso à Internet por meio de NAT.

## 2. Topologia estudada

A rede do diagrama contém:

- Um roteador que conecta a rede local à Internet.
- Uma interface LAN do roteador com o endereço `192.168.10.1`.
- Uma interface WAN do roteador com o endereço ilustrativo `203.0.113.10`.
- Três dispositivos na rede interna.

### Endereçamento apresentado no diagrama

| Equipamento | Interface | Endereço IP |
|---|---|---|
| Roteador | LAN | `192.168.10.1` |
| Roteador | WAN | `203.0.113.10` |
| Computador | LAN | `192.168.10.12` |
| Notebook | LAN | `192.168.10.10` |
| Dispositivo móvel | LAN | `192.168.10.11` |

**Observação:** a máscara de sub-rede não aparece no desenho. Para montar um laboratório com esses endereços, pode-se adotar `255.255.255.0` (`/24`), desde que essa seja a configuração definida no exercício.

## 3. O que é uma rede local (LAN)?

LAN significa *Local Area Network*, ou rede local. É uma rede que conecta dispositivos em uma área limitada, como uma residência, laboratório, escritório ou escola.

Na topologia estudada, os três dispositivos pertencem à mesma rede interna e utilizam o roteador como caminho de saída para outras redes.

## 4. IP privado e IP público

### IP privado

Os endereços `192.168.10.10`, `192.168.10.11`, `192.168.10.12` e `192.168.10.1` pertencem à faixa privada `192.168.0.0/16`.

Endereços privados são utilizados em redes internas e não são roteados diretamente pela Internet pública.

### IP público

O desenho utiliza `203.0.113.10` como endereço da interface WAN e como exemplo do endereço visto externamente.

**Importante:** `203.0.113.0/24` é uma faixa reservada para documentação e exemplos (TEST-NET-3). Portanto, `203.0.113.10` é um endereço ilustrativo, não um IP público para uso real na Internet.

## 5. Como funciona o NAT

NAT significa *Network Address Translation* (tradução de endereços de rede).

No cenário representado:

1. Um dispositivo da LAN inicia uma comunicação com um serviço na Internet.
2. O tráfego chega ao roteador, que atua como gateway da rede local.
3. O roteador realiza a tradução do endereço de origem privado para o endereço utilizado na interface WAN.
4. A resposta da Internet retorna ao roteador.
5. O roteador consulta o estado/mapeamento da tradução e encaminha a resposta ao dispositivo interno correspondente.

Em redes domésticas, é comum utilizar NAPT/PAT: além do endereço IP, o roteador usa números de porta para diferenciar as conexões de vários dispositivos que compartilham o mesmo endereço externo.

Assim, os três dispositivos podem acessar a Internet usando a mesma saída WAN, embora cada um mantenha seu próprio IP privado dentro da LAN.

## 6. Papel do roteador

O roteador conecta redes diferentes. Neste exemplo, ele possui duas interfaces com funções distintas:

- **LAN (`192.168.10.1`):** comunica-se com os dispositivos da rede interna e normalmente funciona como gateway padrão deles.
- **WAN (`203.0.113.10`, ilustrativo):** representa a conexão voltada para a rede externa/Internet.

O roteador também pode oferecer DHCP, DNS encaminhado, firewall e Wi-Fi, dependendo do equipamento e da configuração. Esses serviços adicionais não estão detalhados no diagrama.

## 7. Fluxo simplificado de acesso à Internet

Exemplo: o notebook `192.168.10.10` acessa um site.

```text
Notebook (192.168.10.10)
          |
          v
Roteador / Gateway (192.168.10.1)
          |
          | NAT/PAT
          v
Interface WAN (IP externo ilustrativo)
          |
          v
       Internet
          |
          v
     Servidor do site
```

A resposta retorna pelo roteador, que encaminha os dados à conexão interna correta.

## 8. Conceitos revisados

- LAN (*Local Area Network*).
- IPv4.
- Endereços IP privados e públicos.
- Gateway padrão.
- Interfaces LAN e WAN.
- Roteamento entre redes.
- NAT e PAT.
- Compartilhamento de uma conexão externa por vários dispositivos.

## 9. Pontos para praticar em laboratório

- Configurar endereços IP nos três dispositivos.
- Definir a máscara de sub-rede e o gateway padrão.
- Verificar a conectividade entre os dispositivos da LAN.
- Testar a comunicação com o gateway.
- Observar a tabela de tradução NAT do roteador, quando disponível.
- Comparar o endereço IP privado de um dispositivo com o endereço de saída observado externamente.

Comandos úteis em Linux:

```bash
ip addr
ip route
ping 192.168.10.1
```

Os comandos servem para consultar interfaces, rotas e testar a conectividade com o gateway. Execute os testes apenas na rede/laboratório sob sua administração ou autorização.

## 10. Conclusão

O diagrama demonstra uma arquitetura básica de rede local em que três dispositivos utilizam endereços privados e compartilham a conexão externa por meio de um roteador com NAT.

Compreender LAN, WAN, endereçamento IPv4, gateway e NAT é uma base importante para avançar nos estudos de redes, administração de sistemas e segurança da informação.

---

## Referência visual

O arquivo `topologia-nat.png` contém o diagrama utilizado como base para este README.
