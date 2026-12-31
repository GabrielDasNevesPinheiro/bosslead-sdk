# BossLead SDKs

**[English version](#english)**

## Português (Brasil)

SDKs e clientes oficiais para integrar aplicações à [BossLead](https://bosslead.tech).

A BossLead disponibiliza uma API REST para consulta de perfis públicos do LinkedIn, processamento de lotes e busca de funcionários/decisores de empresas.

> **Status:** estrutura inicial / em desenvolvimento. Os pacotes e comandos de instalação só devem ser anunciados depois que cada SDK for publicado em seu respectivo registry.

### Objetivos

Oferecer uma experiência consistente entre linguagens, com:

- Autenticação Bearer por API key.
- Cliente HTTP configurável.
- Suporte aos endpoints da API.
- Chaves de idempotência.
- Timeouts configuráveis.
- Erros tipados e mensagens úteis.
- Tipagem dos parâmetros e respostas quando a linguagem permitir.
- Proteção da API key contra exposição acidental em logs.

### SDKs planejados

| Linguagem | Pacote proposto | Status |
|---|---|---|
| Python | `bosslead` | Em desenvolvimento |
| Node.js / TypeScript | `@bosslead/sdk` | Em desenvolvimento |
| Ruby | `bosslead` | Planejado |
| PHP | `bosslead/sdk` | Planejado |

Os nomes são propostas e podem mudar conforme a disponibilidade nos registries.

### API suportada

| Método | Endpoint | Descrição |
|---|---|---|
| `POST` | `/v1/profiles` | Consulta síncrona de perfil |
| `POST` | `/v1/profiles/batch` | Cria lote de até 100 perfis |
| `POST` | `/v1/company/employees` | Cria job de funcionários/decisores |
| `GET` | `/v1/jobs/{id}` | Consulta job |
| `GET` | `/v1/jobs` | Lista jobs |
| `GET` | `/v1/batches` | Lista lotes |
| `GET` | `/v1/me` | Consulta conta, saldo e limites |
| `GET` | `/v1/ledger` | Consulta extrato |

### Configuração

Os SDKs deverão aceitar, no mínimo:

- `api_key`: chave de API.
- `base_url`: URL-base configurável.
- `timeout`: timeout HTTP.
- `default_headers`: headers adicionais opcionais.

Exemplo de variáveis de ambiente:

```bash
BOSSLEAD_API_KEY="bl_live_SUA_CHAVE"
BOSSLEAD_BASE_URL="https://SUA_URL_BASE"
```

Confirme a URL-base no Swagger da BossLead antes de integrar.

### Exemplo conceitual

A interface final será documentada após a implementação e publicação. O exemplo abaixo ilustra a experiência desejada; **não é uma API de pacote publicada**:

```python
from bosslead import BossLead

client = BossLead(
    api_key="bl_live_SUA_CHAVE",
    base_url="https://SUA_URL_BASE",
)

profile = client.profiles.get(
    "https://www.linkedin.com/in/exemplo",
    idempotency_key="perfil-001",
)

print(profile)
```

### Comportamento esperado

- `POST /v1/profiles` retorna o resultado na própria resposta quando concluído.
- `POST /v1/profiles/batch` e `POST /v1/company/employees` retornam `202 Accepted` com um `job_id`.
- O SDK deverá facilitar a consulta do job por `GET /v1/jobs/{id}`.
- Helpers de polling futuros deverão permitir configurar timeout, intervalo e condição de encerramento; não devem fazer polling infinito por padrão.
- O SDK deverá preservar status HTTP, código, mensagem e headers relevantes, como `Retry-After` e `X-RateLimit-*`.

### Segurança

- Nunca versione API keys.
- Não registre o header `Authorization`.
- Prefira variáveis de ambiente ou um gerenciador de segredos.
- Não envie a chave para browsers ou aplicativos móveis distribuídos.
- Não inclua respostas reais de clientes em issues, testes ou fixtures.
- Trate os dados retornados de acordo com a finalidade e a base legal aplicável.

### Desenvolvimento

Cada implementação deverá ter testes unitários com HTTP mockado, testes de contrato, lint, tipagem quando aplicável, exemplos executáveis, versionamento semântico e CI.

### Documentação

- Site: https://bosslead.tech
- API: https://bosslead.tech/api
- Swagger: botão **Abrir Swagger** na página da API.
- Exemplos: [bosslead-api-examples](https://github.com/SEU-USUARIO/bosslead-api-examples)

### Contribuindo

Abra uma issue antes de mudanças maiores. Não inclua credenciais ou dados reais, adicione testes e mantenha compatibilidade com o contrato publicado da API.

### Licença

A licença será definida antes da primeira publicação. Até lá, não presuma permissão para redistribuir o código ou publicar versões modificadas como oficiais.

---

## English

# BossLead SDKs

SDKs e clientes oficiais para integrar aplicações à [BossLead](https://bosslead.tech).

A BossLead disponibiliza uma API REST para consulta de perfis públicos do LinkedIn, processamento de lotes e busca de funcionários/decisores de empresas.

> **Status do projeto:** estrutura inicial / em desenvolvimento. Os pacotes e comandos de instalação só devem ser anunciados depois que cada SDK for publicado em seu respectivo registry. Até lá, consulte os exemplos HTTP abaixo ou o repositório [bosslead-api-examples](https://github.com/SEU-USUARIO/bosslead-api-examples).

## Objetivos

Oferecer uma experiência consistente entre linguagens, com:

- Autenticação Bearer por API key.
- Cliente HTTP configurável.
- Suporte aos endpoints da API.
- Chaves de idempotência.
- Timeouts configuráveis.
- Erros tipados e mensagens úteis.
- Tipagem dos parâmetros e respostas quando a linguagem permitir.
- Nenhuma exposição acidental da API key em logs.

## SDKs planejados

| Linguagem | Pacote planejado | Status |
|---|---|---|
| Python | `bosslead` | Em desenvolvimento |
| Node.js / TypeScript | `@bosslead/sdk` | Em desenvolvimento |
| Ruby | `bosslead` | Planejado |
| PHP | `bosslead/sdk` | Planejado |

Os nomes acima são propostas de publicação e podem mudar conforme a disponibilidade nos registries.

## API suportada

| Método | Endpoint | Descrição |
|---|---|---|
| `POST` | `/v1/profiles` | Consulta síncrona de perfil |
| `POST` | `/v1/profiles/batch` | Cria lote de até 100 perfis |
| `POST` | `/v1/company/employees` | Cria job de funcionários/decisores |
| `GET` | `/v1/jobs/{id}` | Consulta job |
| `GET` | `/v1/jobs` | Lista jobs |
| `GET` | `/v1/batches` | Lista lotes |
| `GET` | `/v1/me` | Consulta conta, saldo e limites |
| `GET` | `/v1/ledger` | Consulta extrato |

## Configuração

Os SDKs deverão aceitar, no mínimo:

- `api_key`: chave de API.
- `base_url`: URL-base da API, configurável.
- `timeout`: timeout HTTP.
- `default_headers`: headers adicionais opcionais.

Exemplo de configuração por variáveis de ambiente:

```bash
BOSSLEAD_API_KEY="bl_live_SUA_CHAVE"
BOSSLEAD_BASE_URL="https://SUA_URL_BASE"
```

A URL-base deve ser confirmada no Swagger da BossLead. Não fixe um host em integrações de terceiros sem validar o endereço oficial vigente.

## Exemplo conceitual de uso

A interface final de cada SDK será documentada após sua implementação e publicação. O exemplo abaixo ilustra a experiência desejada; **não é uma API de pacote publicada**:

```python
from bosslead import BossLead

client = BossLead(
    api_key="bl_live_SUA_CHAVE",
    base_url="https://SUA_URL_BASE",
)

profile = client.profiles.get(
    "https://www.linkedin.com/in/exemplo",
    idempotency_key="perfil-001",
)

print(profile)
```

## Comportamento esperado

### Perfil único

`POST /v1/profiles` retorna o resultado na própria resposta quando a consulta é concluída.

### Operações assíncronas

`POST /v1/profiles/batch` e `POST /v1/company/employees` retornam `202 Accepted` com um `job_id`. O SDK deverá facilitar a consulta do job por `GET /v1/jobs/{id}`.

Um helper de polling poderá ser oferecido futuramente, mas deverá permitir configurar timeout, intervalo e condição de encerramento. Não deve fazer polling infinito por padrão.

### Idempotência

O SDK deverá permitir informar `Idempotency-Key` por operação. A chave deve ser estável durante retries da mesma operação lógica e diferente para uma nova operação.

### Erros

O SDK deverá distinguir erros HTTP e códigos de negócio, preservando status, código, mensagem e headers relevantes, como `Retry-After` e `X-RateLimit-*`.

## Segurança

- Nunca versione API keys.
- Não registre o header `Authorization`.
- Prefira variáveis de ambiente ou um gerenciador de segredos.
- Não envie a chave para browsers ou aplicativos móveis distribuídos.
- Não inclua respostas reais de clientes em issues, testes ou fixtures.
- Trate os dados retornados de acordo com a finalidade e a base legal aplicável.

## Desenvolvimento

Cada implementação deverá ter:

- Testes unitários com HTTP mockado.
- Testes de contrato baseados na documentação oficial.
- Lint e formatação automatizados.
- Tipagem quando aplicável.
- Exemplos mínimos executáveis.
- Versionamento semântico.
- CI para testes em versões suportadas da linguagem.

## Documentação oficial

- Site: https://bosslead.tech
- API: https://bosslead.tech/api
- Swagger: botão **Abrir Swagger** na página da API.
- Exemplos HTTP: [bosslead-api-examples](https://github.com/SEU-USUARIO/bosslead-api-examples)

## Contribuindo

Antes de abrir um PR:

1. Abra uma issue descrevendo o problema ou a melhoria.
2. Não inclua credenciais ou dados reais.
3. Adicione testes para novos comportamentos.
4. Atualize a documentação e os exemplos.
5. Mantenha compatibilidade com o contrato publicado da API.

## Licença

A licença será definida antes da primeira publicação. Até lá, não presuma permissão para redistribuir o código ou publicar versões modificadas como oficiais.
