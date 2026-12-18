# DeathCode DNS Lookup

**Como o DNS funciona, explicado com diagramas e com uma ferramenta que você usa para ver isso na prática.**

Este repositório tem duas partes: um guia de como o DNS e os domínios funcionam, e uma página web (`index.html`) que consulta registros DNS de qualquer domínio usando DNS over HTTPS. É um projeto educacional de cibersegurança.

![Como uma consulta DNS é resolvida](assets/dns-resolucao.svg)

## Sumário

1. [Teste agora: laboratório de 5 minutos](#teste-agora-laboratório-de-5-minutos)
2. [O que é DNS](#o-que-é-dns)
3. [Hierarquia do DNS](#hierarquia-do-dns)
4. [Como uma consulta é resolvida](#como-uma-consulta-é-resolvida)
5. [Como um domínio funciona](#como-um-domínio-funciona)
6. [Tipos de registro](#tipos-de-registro)
7. [Códigos de resposta](#códigos-de-resposta)
8. [DNS e segurança](#dns-e-segurança)
9. [Sobre este projeto](#sobre-este-projeto)
10. [Estrutura do repositório](#estrutura-do-repositório)
11. [Referências](#referências)
12. [Autor](#autor)

---

## Teste agora: laboratório de 5 minutos

Abra um terminal e rode os comandos abaixo. Depois leia as seções seguintes e compare com o que você viu.

**Linux e macOS (`dig`)**

```bash
# 1. IP de um site (registro A)
dig example.com A +short

# 2. O caminho completo: raiz -> TLD -> servidor autoritativo
dig +trace example.com

# 3. Servidores de e-mail de um domínio (registro MX)
dig gmail.com MX +short

# 4. Registros de texto: SPF, verificações de domínio
dig example.com TXT +short

# 5. Política DMARC (note o "_dmarc" na frente do nome)
dig _dmarc.google.com TXT +short

# 6. Quem manda na zona (NS) e dados administrativos (SOA)
dig example.com NS +short
dig example.com SOA +short

# 7. Domínio que não existe: veja "status: NXDOMAIN"
dig naoexiste-xyz123.com A

# 8. Cache e TTL: rode duas vezes seguidas e compare a coluna TTL
dig @8.8.8.8 example.com A
```

**Windows (PowerShell)**

```powershell
nslookup example.com
nslookup -type=MX gmail.com
Resolve-DnsName example.com -Type TXT
```

**O que observar**

- No `dig +trace`, cada bloco de resposta é um passo do diagrama: primeiro os servidores raiz (`.`), depois os servidores do `com.`, depois os do `example.com.` e, por fim, o registro A.
- No comando 7, o cabeçalho mostra `status: NXDOMAIN`. É o mesmo código que a página deste projeto mostra como "o domínio não existe".
- No comando 8, o TTL normalmente diminui a cada consulta, porque você está lendo do cache do resolvedor.

---

## O que é DNS

O **DNS (Domain Name System)** é o sistema que traduz nomes que as pessoas lembram (`github.com`) em dados que as máquinas usam: endereços IP, servidores de e-mail, textos de verificação e outros. Sem ele, você digitaria o IP de cada site.

É um banco de dados **distribuído e hierárquico**. Nenhum servidor sabe tudo: cada um conhece uma parte e sabe indicar quem cuida da parte seguinte. Por isso ele aguenta a escala da internet.

- Porta padrão: **53**, em UDP (consultas comuns) e TCP (respostas grandes e transferências de zona).
- Versões com criptografia: **DNS over TLS** (porta 853) e **DNS over HTTPS** (porta 443).

---

## Hierarquia do DNS

![Hierarquia do DNS](assets/dns-hierarquia.svg)

- **Raiz (`.`):** o topo da árvore. Sabe quem cuida de cada TLD. São 13 identidades de servidores raiz (A a M), com centenas de instâncias espalhadas pelo mundo.
- **TLD (domínio de topo):** `.com`, `.org`, `.br`... Sabe quem cuida de cada domínio registrado abaixo dele.
- **Domínio:** `exemplo.com`. É a zona de quem registrou o nome, servida pelos servidores autoritativos que o dono escolheu.
- **Host ou subdomínio:** `www.exemplo.com`, `mail.exemplo.com`. Definidos pelo dono dentro da zona.

Todo nome completo termina com um ponto que representa a raiz: `www.exemplo.com.` (é o chamado FQDN).

---

## Como uma consulta é resolvida

Quando você digita `www.exemplo.com` no navegador:

1. **Caches locais.** O navegador e o sistema operacional verificam se já têm a resposta guardada.
2. **Seu computador pergunta ao resolvedor recursivo** (o do provedor ou um público, como `8.8.8.8`). Essa é uma consulta *recursiva*: "me entregue a resposta pronta".
3. **O resolvedor pergunta aos servidores raiz.** A raiz não sabe o IP, mas indica os servidores do `.com`.
4. **O resolvedor pergunta aos servidores do `.com`.** Eles não sabem o IP, mas indicam os servidores autoritativos de `exemplo.com`.
5. **O resolvedor pergunta ao servidor autoritativo.** Esse sim tem o registro e responde com o IP e o TTL.
6. **O resolvedor devolve a resposta ao seu computador** e a guarda em cache.

Os passos 3 a 5 são consultas *iterativas*: cada servidor responde com uma indicação ("fale com aquele ali") até chegar a quem tem a resposta.

**TTL (Time To Live)** é o tempo, em segundos, que um registro pode ficar em cache. TTL alto reduz o tráfego, mas faz mudanças demorarem a valer. TTL baixo faz mudanças valerem rápido, mas gera mais consultas.

---

## Como um domínio funciona

Um domínio é um nome registrado que aponta para os servidores que respondem por ele.

**Quem faz o quê**

- **Registry:** mantém a base de dados de um TLD. Exemplos: a Verisign para `.com` e o Registro.br para `.br`.
- **Registrar:** a empresa onde você registra e paga pelo domínio. Ela comunica o registry.
- **Você (titular):** escolhe quais servidores DNS respondem pelo seu domínio e configura os registros.

**O caminho do registro até funcionar**

1. Você registra `exemplo.com` em um registrar.
2. Você informa os servidores de nomes (registros **NS**), os do próprio registrar ou de um provedor de DNS.
3. O registry publica esses NS na zona do TLD. Isso é a **delegação**: "quem manda em `exemplo.com` são esses servidores".
4. Nos servidores autoritativos, você cria a **zona** com os registros do domínio.

Quando o servidor de nomes fica dentro do próprio domínio (`ns1.exemplo.com`), o registry guarda também o IP dele. Esse registro é o **glue record**, necessário para evitar um ciclo ("para achar o NS, preciso do NS").

**Exemplo de zona (domínio fictício)**

```dns
exemplo.com.   3600 IN SOA   ns1.exemplo.com. admin.exemplo.com. 2026121601 7200 3600 1209600 3600
exemplo.com.   3600 IN NS    ns1.exemplo.com.
exemplo.com.   3600 IN A     203.0.113.10
www            3600 IN CNAME exemplo.com.
exemplo.com.   3600 IN MX    10 mail.exemplo.com.
exemplo.com.   3600 IN TXT   "v=spf1 mx -all"
```

**Sobre "propagação do DNS"**

Quando você muda um registro, nada é "enviado" pela internet. O que acontece é que os caches espalhados pelo mundo guardam a resposta antiga até o TTL acabar. A mudança passa a valer em cada lugar quando o cache de lá expira.

---

## Tipos de registro

| Tipo | Para que serve | Exemplo |
|------|----------------|---------|
| **A** | Nome para endereço IPv4 | `exemplo.com → 203.0.113.10` |
| **AAAA** | Nome para endereço IPv6 | `exemplo.com → 2001:db8::10` |
| **CNAME** | Apelido: aponta um nome para outro nome | `www → exemplo.com` |
| **MX** | Servidores de e-mail, com prioridade (menor número = maior prioridade) | `10 mail.exemplo.com` |
| **NS** | Servidores de nomes autoritativos da zona | `ns1.exemplo.com` |
| **TXT** | Texto livre: SPF, DKIM, DMARC, verificação de propriedade | `"v=spf1 mx -all"` |
| **SOA** | Dados administrativos da zona: servidor primário, e-mail do responsável, serial, tempos de refresh/retry/expire e o TTL negativo | `ns1.exemplo.com admin.exemplo.com ...` |
| **CAA** | Quais autoridades certificadoras podem emitir certificados para o domínio | `0 issue "letsencrypt.org"` |
| **SRV** | Localiza um serviço: prioridade, peso, porta e servidor | `_sip._tcp → 10 60 5060 sip.exemplo.com` |
| **PTR** | Consulta reversa: IP para nome | `10.113.0.203.in-addr.arpa → exemplo.com` |

---

## Códigos de resposta

| Código | Nome | Significado |
|--------|------|-------------|
| 0 | `NOERROR` | A consulta funcionou. Se a resposta veio vazia, o nome existe, mas não tem registro daquele tipo (conhecido como NODATA). |
| 2 | `SERVFAIL` | O servidor falhou ao resolver (problema no servidor autoritativo, DNSSEC inválido, timeout). |
| 3 | `NXDOMAIN` | O nome não existe. |
| 5 | `REFUSED` | O servidor recusou responder (política, recursão não permitida). |

Atenção: **NXDOMAIN** (o nome não existe) e **NODATA** (existe, mas sem esse tipo de registro) são situações diferentes, e esta ferramenta mostra cada uma do seu jeito.

---

## DNS e segurança

O DNS foi criado nos anos 1980, sem foco em segurança, e é alvo e ferramenta de vários ataques. Quem trabalha com segurança precisa conhecer os principais:

| Risco | Como funciona | Defesa |
|-------|---------------|--------|
| **Cache poisoning / spoofing** | O atacante faz o resolvedor aceitar uma resposta falsa (caso clássico: a falha descoberta por Dan Kaminsky em 2008). Os usuários são levados a um IP malicioso. | DNSSEC, aleatorização de porta de origem e do ID da consulta |
| **DNS hijacking** | Alteração dos servidores de nomes ou dos registros por meio de conta do registrar invadida, roteador comprometido ou malware. | Autenticação em dois fatores no registrar, registry lock, monitoramento de mudanças |
| **Subdomain takeover** | Um CNAME aponta para um serviço externo que foi removido, e o atacante cria esse serviço e assume o subdomínio. | Auditar a zona e remover CNAMEs órfãos |
| **DNS tunneling** | Dados escondidos em consultas (subdomínios longos, TXT) para exfiltrar informações ou controlar malware. | Monitorar volume e aleatoriedade dos nomes consultados |
| **Amplificação DDoS** | Consultas pequenas com IP de origem forjado geram respostas grandes (como `ANY`) contra a vítima. | Rate limiting, não manter resolvedor recursivo aberto |
| **Transferência de zona aberta (AXFR)** | Qualquer pessoa consegue baixar a zona inteira e ver todos os hosts. | Permitir AXFR só para os servidores secundários |
| **Vazamento de privacidade** | Consultas em texto puro mostram os sites que você acessa. | DNS over HTTPS ou DNS over TLS |

> Use essas técnicas apenas em domínios seus ou com autorização expressa. Fazer varredura ou testes em infraestrutura alheia pode ser crime.

**DNSSEC:** adiciona assinaturas digitais às respostas (registros `DNSKEY`, `RRSIG` e `DS`). Ele garante a **autenticidade e a integridade** da resposta, mas não a confidencialidade.

**Autenticação de e-mail com TXT:** três registros no DNS ajudam a combater falsificação de remetente.

- **SPF:** lista os servidores autorizados a enviar e-mail pelo domínio.
- **DKIM:** publica a chave pública para validar a assinatura das mensagens.
- **DMARC:** define o que fazer quando SPF e DKIM falham e para onde enviar os relatórios.

Você pode ver o DMARC de um domínio com `dig _dmarc.dominio.com TXT +short`.

---

## Sobre este projeto

![Como o DeathCode DNS Lookup consulta o DNS](assets/doh-fluxo.svg)

O `index.html` é uma página estática (HTML, CSS e JavaScript puro, sem dependências) que consulta o DNS usando **DNS over HTTPS** pela API JSON do `dns.google/resolve`. Ela roda no navegador, então pode ser hospedada em qualquer lugar, inclusive no GitHub Pages.

**Funcionalidades**

- Consulta de A, AAAA, MX, NS, TXT, CNAME, SOA, CAA e SRV, em paralelo.
- Resposta separada em `ANSWER`, `AUTHORITY` e `ADDITIONAL`.
- Aceita URL completa, e-mail, porta e nomes com acento: o campo é normalizado para o domínio.
- Aceita nomes com `_`, necessário para `_dmarc`, `_domainkey` e SRV.
- Trata `NXDOMAIN`, falhas parciais e timeout de 8 segundos.
- Remove registros duplicados e ordena por tipo.
- Botão para copiar o resultado em JSON.

**Segurança no código:** os registros DNS vêm de terceiros (um TXT pode conter qualquer texto, inclusive HTML ou JavaScript). Por isso toda a saída é montada com `textContent`, nunca com `innerHTML`, o que evita XSS.

**Como rodar localmente**

```bash
git clone https://github.com/deathcode0x/dns-lookup.git
cd dns-lookup
python3 -m http.server 8000
# abra http://localhost:8000
```

Também funciona abrindo o `index.html` direto no navegador.

**Publicar no GitHub Pages**

1. Envie os arquivos para um repositório.
2. Vá em **Settings > Pages**.
3. Em **Source**, escolha **Deploy from a branch**, a branch `main` e a pasta `/ (root)`.
4. Aguarde alguns minutos: o site fica em `https://deathcode0x.github.io/<nome-do-repositorio>/`.

**Comparação com `dns_get_record()` do PHP**

O projeto nasceu do estudo da função [`dns_get_record()`](https://www.php.net/manual/en/function.dns-get-record.php) do PHP, que faz consulta DNS no servidor.

| | PHP `dns_get_record()` | Esta página (DoH) |
|---|------------------------|-------------------|
| Onde roda | No servidor | No navegador |
| Quem resolve | O resolvedor configurado no servidor | O resolvedor público `dns.google` |
| Campos do registro | `host`, `type`, `ttl`, `ip`, `target`, `txt`... | `name`, `type`, `TTL`, `data` |
| Hospedagem | Precisa de PHP | Qualquer uma, inclusive estática |
| Erros | Só retorna `false` | Retorna o `Status` DNS (NXDOMAIN, SERVFAIL...) |

**Ideias para evoluir**

- Mostrar a flag `AD` (validação DNSSEC) que o `dns.google` retorna.
- Comparar respostas de resolvedores diferentes (Google e Cloudflare) para o mesmo nome.
- Consulta reversa (PTR) a partir de um IP.
- Checagem automática de SPF, DKIM e DMARC de um domínio.

---

## Estrutura do repositório

```text
.
├── index.html            # a ferramenta de consulta DNS
├── README.md             # este guia
└── assets/
    ├── dns-resolucao.svg # fluxo de uma consulta DNS
    ├── dns-hierarquia.svg# árvore do DNS
    └── doh-fluxo.svg     # como a ferramenta consulta o DNS
```

---

## Referências

- [RFC 1034: Domain Names, Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 1035: Domain Names, Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035)
- [RFC 2308: Negative Caching of DNS Queries](https://www.rfc-editor.org/rfc/rfc2308)
- [RFC 4033: DNS Security Introduction and Requirements (DNSSEC)](https://www.rfc-editor.org/rfc/rfc4033)
- [RFC 7208: Sender Policy Framework (SPF)](https://www.rfc-editor.org/rfc/rfc7208)
- [RFC 7489: DMARC](https://www.rfc-editor.org/rfc/rfc7489)
- [RFC 8484: DNS Queries over HTTPS (DoH)](https://www.rfc-editor.org/rfc/rfc8484)
- [RFC 8659: DNS Certification Authority Authorization (CAA)](https://www.rfc-editor.org/rfc/rfc8659)
- [Google Public DNS: API JSON sobre HTTPS](https://developers.google.com/speed/public-dns/docs/doh/json)
- [PHP: dns_get_record](https://www.php.net/manual/en/function.dns-get-record.php)

---

## Autor

Feito por **Pedro Artur Carvalho**, estudante de Segurança da Informação no Senac.
GitHub: [@deathcode0x](https://github.com/deathcode0x)

Projeto educacional. Use a ferramenta apenas para consultar informações públicas de DNS.
