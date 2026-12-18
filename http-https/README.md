<h1 align="center">🌐 HTTP e HTTPS — Como a web conversa</h1>

<p align="center">
  <em>Requisições, respostas, cabeçalhos, cookies e TLS vistos na prática</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Web-Requests-1E88E5?style=for-the-badge" alt="Web Requests">
  <img src="https://img.shields.io/badge/HTTP-HTTPS-43A047?style=for-the-badge" alt="HTTP e HTTPS">
  <img src="https://img.shields.io/badge/Seguran%C3%A7a-Web-E53935?style=for-the-badge" alt="Segurança Web">
</p>

> 📚 Resumo do que aprendi no módulo **Web Requests** do **Hack The Box Academy**, reescrito com meus próprios diagramas e exemplos, e com laboratórios que rodo localmente.

---

## 📑 Índice

1. [Estrutura de uma URL](#-estrutura-de-uma-url)
2. [Fluxo completo: DNS → HTTP → HTTPS](#-fluxo-completo-dns--http--https)
3. [Requisição e resposta HTTP](#-requisição-e-resposta-http)
4. [Métodos e códigos de status](#-métodos-e-códigos-de-status)
5. [Cabeçalhos e cookies que importam](#-cabeçalhos-e-cookies-que-importam)
6. [DevTools: Network e `fetch`](#-devtools-network-e-fetch)
7. [Mão na massa com `curl`](#-mão-na-massa-com-curl)
8. [Segurança: HTTP vs HTTPS](#-segurança-http-vs-https)

---

## 🔗 Estrutura de uma URL

<p align="center">
  <img src="img/url-estrutura.svg" alt="Partes de uma URL: esquema, usuário, host, porta, caminho, query string e fragmento" width="800">
</p>

| Parte | Exemplo | Função |
|-------|---------|--------|
| **Esquema** | `http` / `https` | Protocolo usado para acessar o recurso |
| **Usuário** | `admin:senha` | Credenciais na URL (legado e inseguro) |
| **Host** | `exemplo.com` | Domínio ou IP do servidor |
| **Porta** | `80` | `80` = HTTP e `443` = HTTPS (omitida quando é a padrão) |
| **Caminho** | `/dashboard.php` | Recurso pedido no servidor |
| **Query string** | `?login=true` | Parâmetros enviados ao servidor (`chave=valor`, separados por `&`) |
| **Fragmento** | `#status` | Trecho da página. **Fica só no navegador, não é enviado ao servidor** |

---

## 🔁 Fluxo completo: DNS → HTTP → HTTPS

<p align="center">
  <img src="img/fluxo-http-https.svg" alt="Fluxo: consulta DNS, requisição HTTP, redirecionamento 301, handshake TLS e tráfego HTTPS" width="800">
</p>

1. **DNS:** o navegador pergunta qual é o IP do domínio e recebe a resposta.
2. **HTTP (porta 80):** o navegador faz `GET /` em texto puro.
3. **Redirecionamento:** o servidor responde `301 Moved Permanently` apontando para `https://`.
4. **Handshake TLS (porta 443):** `Client Hello` → `Server Hello` + certificado → troca de chaves → `Finished`.
5. **HTTPS:** a partir daí, todo o HTTP trafega **criptografado** dentro do túnel TLS.

---

## 📨 Requisição e resposta HTTP

<p align="center">
  <img src="img/requisicao-resposta.svg" alt="Anatomia de uma requisição e de uma resposta HTTP" width="800">
</p>

**Requisição**, em três partes:
- **Linha inicial:** `MÉTODO /caminho HTTP/versão`
- **Cabeçalhos:** pares `Nome: valor` (Host, User-Agent, Accept, Cookie...)
- **Corpo (opcional):** dados enviados, como em um `POST` de login

**Resposta**, em três partes:
- **Linha de status:** `HTTP/versão CÓDIGO Texto`
- **Cabeçalhos:** Server, Set-Cookie, Content-Type, Content-Length...
- **Corpo:** o conteúdo (HTML, JSON, imagem...)

---

## 🧭 Métodos e códigos de status

### Métodos HTTP

| Método | Uso típico |
|--------|-----------|
| `GET` | Buscar um recurso (parâmetros vão na URL) |
| `POST` | Enviar dados no corpo (login, formulários) |
| `PUT` | Criar ou substituir um recurso |
| `PATCH` | Alterar parte de um recurso |
| `DELETE` | Remover um recurso |
| `HEAD` | Pedir só os cabeçalhos, sem o corpo |
| `OPTIONS` | Ver quais métodos o servidor aceita |

### Códigos de status

| Faixa | Significado | Exemplos |
|:-----:|-------------|----------|
| **1xx** | Informativo | `100 Continue` |
| **2xx** | Sucesso | `200 OK`, `201 Created` |
| **3xx** | Redirecionamento | `301 Moved Permanently`, `302 Found` |
| **4xx** | Erro do cliente | `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found` |
| **5xx** | Erro do servidor | `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable` |

---

## 🍪 Cabeçalhos e cookies que importam

| Cabeçalho | Direção | Para que serve |
|-----------|:-------:|----------------|
| `Host` | req | Qual site está sendo pedido no servidor |
| `User-Agent` | req | Identifica navegador e sistema |
| `Cookie` | req | Envia os cookies guardados (ex.: sessão) |
| `Authorization` | req | Credenciais (`Basic`, `Bearer`...) |
| `Content-Type` | req/res | Formato do corpo (`text/html`, `application/json`) |
| `Set-Cookie` | res | O servidor manda o navegador guardar um cookie |
| `Server` | res | Software do servidor (pode vazar versão) |
| `Location` | res | Destino de um redirecionamento |

### Flags de segurança do `Set-Cookie`

| Flag | O que faz |
|------|-----------|
| `HttpOnly` | JavaScript não lê o cookie (mitiga roubo de sessão via XSS) |
| `Secure` | O cookie só viaja em HTTPS |
| `SameSite` | Limita o envio entre sites (mitiga CSRF) |

### Cabeçalhos de resposta que reforçam a segurança

`Strict-Transport-Security` (HSTS) • `Content-Security-Policy` • `X-Content-Type-Options` • `X-Frame-Options`

---

## 🛠️ DevTools: Network e `fetch`

No Firefox/Chrome, aperte **F12** → aba **Network**. Clique em uma requisição para ver cabeçalhos, cookies, corpo e tempos. Com o botão direito, **Copy → Copy as fetch** (ou *Copy as cURL*) gera o código para repetir a requisição.

Exemplo no **Console**, contra o meu OWASP Juice Shop local:

```javascript
const r = await fetch("http://localhost:3000/rest/products/search?q=apple", {
  method: "GET",
  headers: { "Accept": "application/json" },
  credentials: "include"
});
console.log(r.status, r.headers.get("content-type"));
console.log(await r.json());
```

---

## 🧪 Mão na massa com `curl`

```bash
# Requisição completa, com cabeçalhos de ida (>) e de volta (<)
curl -v http://example.com

# Só os cabeçalhos da resposta (método HEAD)
curl -I https://example.com

# Seguir redirecionamentos (301/302)
curl -IL http://github.com

# Mudar o método e mandar dados no corpo (POST com JSON)
curl -i -X POST http://localhost:3000/rest/user/login \
  -H "Content-Type: application/json" \
  -d '{"email":"teste@teste.com","password":"errada"}'

# Enviar um cookie e um cabeçalho personalizado
curl -i http://localhost:3000/ -H "Cookie: nome=valor" -H "X-Teste: 123"
```

### 🔑 Basic Auth **não é** criptografia

```bash
echo -n 'admin:admin' | base64          # YWRtaW46YWRtaW4=
echo 'YWRtaW46YWRtaW4=' | base64 -d     # admin:admin
curl -v -u admin:admin http://localhost/   # veja o cabeçalho Authorization: Basic ...
```

O `Authorization: Basic ...` é só **Base64**, e qualquer pessoa no caminho decodifica em um segundo. Sem HTTPS, a senha vaza.

### 🔬 Ver a diferença no Wireshark (somente no meu laboratório)

1. Capture a interface do laboratório e filtre por `http`: a requisição aparece **legível**, com cookie e senha.
2. Repita com um site HTTPS: o filtro `tls` mostra o **Client Hello**, o **Server Hello** e depois só `Application Data` ilegível.

---

## 🛡️ Segurança: HTTP vs HTTPS

| | HTTP | HTTPS |
|---|------|-------|
| Porta | 80 | 443 |
| Tráfego | Texto puro | Criptografado (TLS) |
| Identidade do servidor | Não verificada | Verificada por certificado |
| Integridade | Pode ser alterado no caminho | Protegida contra alteração |
| Risco | Sniffing, MITM, roubo de cookie e senha | Muito menor (ainda existem falhas de configuração) |

**Boas práticas:**
- Redirecionar todo HTTP para HTTPS e habilitar **HSTS**.
- Cookies de sessão com `Secure`, `HttpOnly` e `SameSite`.
- Nunca colocar credenciais ou tokens na URL (vão para histórico e logs).
- Manter TLS atualizado e certificados válidos.

> ⚠️ Teste ataques e capturas **apenas em laboratório próprio** (máquinas virtuais suas, Juice Shop local) ou com autorização por escrito.

---

<p align="center">
  Feito por <a href="https://github.com/deathcode0x"><b>deathcode0x</b></a> • Estudo de Segurança da Informação 🛡️
</p>
