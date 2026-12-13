<img width="1600" style="height:auto; border-radius: 12px;" alt="banner" src="assets/banner.png" />

# 🌐 Transparência em Sistemas Distribuídos — Laboratório 04

> Os sete tipos de transparência do modelo RM-ODP (ISO/IEC 10746) traduzidos em código Python executável: cada tarefa contrasta uma implementação **sem** o padrão (acoplada, frágil, vazando detalhes de infraestrutura para o cliente) com uma versão **com** o padrão, que esconde essa complexidade sem alterar o código que a consome.

**Curso:** Engenharia de Software — PUC Minas
**Disciplina:** Laboratório de Desenvolvimento de Aplicações Móveis e Distribuídas
**Professor:** Cristiano de Macedo Neto
**Integrantes:** Marcos Alberto ([@marcosffp](https://github.com/marcosffp)) — o laboratório é individual; nenhum outro integrante consta nos documentos do repositório.

![Python](https://img.shields.io/badge/Python-3.12.16_(testado)-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Redis](https://img.shields.io/badge/redis--py-8.2.0-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Requests](https://img.shields.io/badge/requests-2.34.2-3776AB?style=for-the-badge&logo=python&logoColor=white)
![python-dotenv](https://img.shields.io/badge/python--dotenv-1.2.4-ECD53F?style=for-the-badge&logo=python&logoColor=black)
![asyncio](https://img.shields.io/badge/asyncio-stdlib-3776AB?style=for-the-badge&logo=python&logoColor=white)
![multiprocessing](https://img.shields.io/badge/multiprocessing-stdlib-FFD43B?style=for-the-badge&logo=python&logoColor=black)

---

## 📑 Sumário

- [Visão geral](#-visão-geral)
- [Objetivos](#-objetivos)
- [Perguntas de pesquisa e hipóteses](#-perguntas-de-pesquisa-e-hipóteses)
- [Tarefas e tipos de transparência](#-tarefas-e-tipos-de-transparência)
- [Principais resultados](#-principais-resultados)
- [Estrutura do repositório](#-estrutura-do-repositório)
- [Ambiente e versões](#-ambiente-e-versões)
- [Pré-requisito: Redis Cloud](#-pré-requisito-redis-cloud)
- [Instalação](#-instalação)
- [Como executar os scripts](#-como-executar-os-scripts)
- [Testes](#-testes)
- [Reprodutibilidade](#-reprodutibilidade)
- [Documentação](#-documentação)
- [Critérios de avaliação](#-critérios-de-avaliação)
- [Licença](#-licença)
- [Referências](#-referências)

---

## 📖 Visão geral

A norma **ISO/IEC 10746 (RM-ODP)** define **transparência** como a propriedade de um sistema distribuído de esconder do programador a separação entre seus componentes — do ponto de vista do código cliente, o sistema deve se comportar como se fosse centralizado. O laboratório traduz cada um dos **sete tipos de transparência** em um par de scripts Python "antes e depois":

- um script **`sem_*`**, que expõe a infraestrutura distribuída diretamente no código cliente — IP fixo, lógica de transporte acoplada, race conditions reproduzíveis;
- um script **`com_*`**, que aplica um padrão de projeto (Strategy, Service Locator, máquina de estados, lock distribuído, Circuit Breaker...) para esconder essa complexidade do chamador.

As Tarefas 1 a 6 são obrigatórias; a Tarefa 7 (Circuit Breaker) é bônus.

## 🎯 Objetivos

1. Identificar cada um dos tipos de transparência da ISO/RM-ODP em código real.
2. Implementar padrões de projeto que escondem acesso, localização, migração, relocação, replicação, concorrência e falha.
3. Observar, com execuções reais, o que acontece quando a transparência está ausente (falhas, race conditions, acoplamento a IP fixo).
4. Refletir sobre os **limites** da transparência — a Tarefa 7 mostra por que esconder a rede por completo é, por si só, um anti-padrão.

## ❓ Perguntas de pesquisa e hipóteses

O laboratório não define hipóteses formais; as perguntas abaixo resumem o que cada tarefa investiga:

| Pergunta | Tarefa |
|---|---|
| O cliente consegue trocar a origem da configuração (arquivo ↔ HTTP) sem mudar de código? | T1 |
| Um nome lógico de serviço isola o cliente do endereço físico? | T2 |
| O estado em um store externo permite que outro processo assuma a sessão? | T3 |
| Como manter a conexão e não perder mensagens durante a relocação? | T4 |
| Como balancear leituras e fazer failover sem expor as réplicas? | T5 |
| Um lock distribuído elimina a race condition entre processos? | T6 |
| Quais são os limites de esconder falhas de rede? | T7 |

---

## 🧩 Tarefas e tipos de transparência

#### 🗝️ T1 — Transparência de Acesso (`t1_acesso/`)

> *"O cliente pede `repo.get("database")` e recebe a configuração — sem nunca saber se ela veio de um arquivo local ou de uma chamada HTTP."*

Aplica **Strategy + Factory**: `ConfigRepository` define o contrato `get(key)`, enquanto `LocalConfig` e `RemoteConfig` encapsulam cada mecanismo de acesso. A factory `get_repo_from_env()` decide o backend a partir da variável `CONFIG_BACKEND`. **Arquivos:** `sem_acesso.py`, `com_acesso.py`, `config.json`.

#### 🧭 T2 — Transparência de Localização (`t2_localizacao/`)

> *"`buscar_usuario(1)` funciona da mesma forma esteja o `user-service` em `localhost` ou em outro datacenter."*

O `ServiceLocator` resolve **nomes lógicos** (`user-service`, `product-service`) para URLs a partir das variáveis `USER_SERVICE_URL` / `PRODUCT_SERVICE_URL`. **Arquivos:** `sem_localizacao.py` (IP fixo `192.168.10.42`), `com_localizacao.py`.

#### 📦 T3 — Transparência de Migração (`t3_migracao/`)

> *"A Instância A salva a sessão no Redis e encerra; a Instância B sobe como processo independente, lê a mesma chave e continua de onde parou."*

*Stateless application + stateful store*: o estado (`session:user_42`) vive no Redis, não na memória do processo. **Arquivos:** `instancia_a.py`, `instancia_b.py`.

#### 🔌 T4 — Transparência de Relocação (`t4_relocacao/`)

> *"O código de negócio continua chamando `.send()` — a reconexão e o reenvio são resolvidos internamente."*

Exercício de leitura e análise de código. O `TransparentWSClient` modela a relocação como máquina de estados (`CONNECTED → MIGRATING → RECONNECTING → CONNECTED`) e usa um `_message_buffer` para reter mensagens durante a transição. **Arquivo:** `relocacao_websocket.py` (não abre conexão real; o módulo apenas define as classes).

#### 🪞 T5 — Transparência de Replicação (`t5_replicacao/`)

> *"O cliente chama `pool.query(sql)` sem saber em qual réplica a leitura caiu."*

`ReplicaPool` faz balanceamento aleatório de leituras entre réplicas saudáveis e failover para o master; escritas (`write=True`) vão sempre ao master. As conexões são simuladas (nenhum banco real). **Arquivo:** `replicacao_transparente.py`.

#### 🔒 T6 — Transparência de Concorrência (`t6_concorrencia/`)

> *"Dois processos tentam debitar a mesma conta ao mesmo tempo — só um lock distribuído correto garante o saldo final certo."*

Compara a transferência **sem** controle (race condition com `multiprocessing`) com `distributed_lock`, um lock via **Redis `SET NX EX`** com retry + timeout e TTL. **Arquivos:** `sem_concorrencia.py`, `com_concorrencia.py`.

#### 🛡️ T7 — Transparência de Falha e seus limites (`t7_falha/`, bônus)

> *"Esconder uma chamada de rede atrás de uma função que parece local não elimina a latência nem a possibilidade de falha."*

Implementa um **Circuit Breaker** (`CLOSED → OPEN → HALF_OPEN`) e discute por que `async/await`, `Optional` e timeouts explícitos quebram a transparência de forma consciente (2ª falácia de Deutsch: "a latência é zero"). **Arquivo:** `transparencia_falha.py`.

---

## 📊 Principais resultados

Os resultados abaixo vêm das execuções registradas em [`reflexao.md`](./reflexao.md) (feitas pelo autor em Windows, com Redis Cloud) e de uma verificação de execução local feita na padronização deste repositório.

| Tarefa | Resultado |
|---|---|
| T1 | Com `CONFIG_BACKEND=local`, `repo.get("database")` retornou `{'host': 'localhost', 'port': 5432}`; `invalido` levantou `ValueError`; `http` sem servidor deu `ConnectionRefusedError`. O código cliente não mudou entre os cenários. |
| T2 | `sem_localizacao.py` falhou com `ConnectTimeout` (IP inexistente); `com_localizacao.py` resolveu `user-service` para o fallback `http://localhost:8080`. |
| T3 | A Instância B recuperou `{'cart': ['item_1', 'item_2'], 'promo': 'DESCONTO10'}` salvo pela Instância A. |
| T6 | A 1ª versão do lock abortava no conflito (saldo final R$700, incorreto); após a correção com retry + timeout, o saldo final foi **R$500** (1000 − 200 − 300). |

**Ressalvas honestas**

- As execuções de T3 e T6 dependem de um Redis Cloud pessoal; **não foram reexecutadas** na padronização do repositório, pois as credenciais (`.env`) não são versionadas. Os números acima são os registrados em `reflexao.md`.
- O lab não contém testes automatizados (ver [Testes](#-testes)); a "verificação" é a execução dos scripts e a leitura da saída.
- A race condition de `sem_concorrencia.py` é reproduzida com `multiprocessing`; o resultado depende de timing e pode variar entre máquinas.
- A T5 usa conexões simuladas e a T4 não executa conexões WebSocket: demonstram o padrão, não o desempenho real.
- O `TTL` do lock cria um risco residual (um processo lento pode ter o lock expirado antes de terminar), discutido em `reflexao.md`.

---

## 🗂️ Estrutura do repositório

```
distributed-systems-transparency-lab/
├── assets/
│   ├── banner.png                   # banner do topo do README
│   └── banner-institucional.svg     # banner institucional do rodapé
├── scripts/
│   ├── __init__.py
│   └── teste_conexao_redis.py       # valida a conexão com o Redis Cloud antes das tarefas
├── t1_acesso/
│   ├── sem_acesso.py                # origem da config decidida com if/elif no cliente
│   ├── com_acesso.py                # Strategy + factory (ConfigRepository)
│   └── config.json
├── t2_localizacao/
│   ├── sem_localizacao.py           # IP fixo — qualquer mudança exige redeploy
│   └── com_localizacao.py           # ServiceLocator + variáveis de ambiente
├── t3_migracao/
│   ├── instancia_a.py               # salva a sessão no Redis e encerra
│   └── instancia_b.py               # processo independente que recupera a sessão
├── t4_relocacao/
│   └── relocacao_websocket.py       # cliente WebSocket com máquina de estados + buffer
├── t5_replicacao/
│   └── replicacao_transparente.py   # pool de réplicas com balanceamento e failover
├── t6_concorrencia/
│   ├── sem_concorrencia.py          # race condition reproduzível com multiprocessing
│   └── com_concorrencia.py          # lock distribuído via Redis SET NX EX
├── t7_falha/
│   └── transparencia_falha.py       # Circuit Breaker (bônus)
├── reflexao.md                      # execuções observadas, correções e bloco de reflexão
├── transparencia_sd.md              # roteiro completo do laboratório
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 🔧 Ambiente e versões

| Componente | Versão |
|---|---|
| Python (usado na verificação) | 3.12.16 |
| `requests` | 2.34.2 |
| `redis` (redis-py) | 8.2.0 |
| `python-dotenv` | 1.2.4 |

As versões acima são as instaladas no ambiente de verificação e fixadas em [`requirements.txt`](./requirements.txt). `asyncio`, `multiprocessing`, `json`, `enum` e `dataclasses` são da biblioteca padrão. O código não foi testado em outras versões de Python.

## 🔑 Pré-requisito: Redis Cloud

As Tarefas 3 e 6 dependem de um Redis **externo e compartilhado entre processos distintos**. O laboratório usa o **Redis Cloud**, plano gratuito Essentials:

1. Crie a conta em [redis.io/try-free](https://redis.io/try-free/) e provisione um banco gratuito.
2. Copie host, porta e senha para o arquivo `.env`.
3. Rode `python scripts/teste_conexao_redis.py` para validar a conexão.

> ⚠️ O plano gratuito **não oferece TLS** — por isso o código usa `ssl=False`. Sem isso a conexão falha com `[SSL: WRONG_VERSION_NUMBER]`.

Crie um `.env` na raiz (já listado no `.gitignore`; **nunca o versione**):

```dotenv
REDIS_HOST=seu-host.redis-cloud.com
REDIS_PORT=12345
REDIS_PASSWORD=sua_senha_redis
```

## 📥 Instalação

```bash
git clone https://github.com/marcosffp/distributed-systems-transparency-lab.git
cd distributed-systems-transparency-lab

python -m venv venv
source venv/bin/activate        # Linux/macOS
# venv\Scripts\activate.bat     # Windows

pip install -r requirements.txt
```

## ▶️ Como executar os scripts

Execute os scripts de T1 de dentro de `t1_acesso/`, pois `config.json` é lido por caminho relativo ao diretório atual.

```bash
# Valida a conexão com o Redis (raiz do projeto, .env configurado)
python scripts/teste_conexao_redis.py

# T1 — Acesso
cd t1_acesso && python sem_acesso.py && CONFIG_BACKEND=local python com_acesso.py && cd ..

# T2 — Localização
python t2_localizacao/sem_localizacao.py
python t2_localizacao/com_localizacao.py

# T3 — Migração (Redis): rode A até encerrar, depois B
python t3_migracao/instancia_a.py
python t3_migracao/instancia_b.py

# T4 — Relocação: exercício de leitura de código (nada a executar)

# T5 — Replicação (simulada)
python t5_replicacao/replicacao_transparente.py

# T6 — Concorrência (Redis): compare o saldo final dos dois cenários
python t6_concorrencia/sem_concorrencia.py
python t6_concorrencia/com_concorrencia.py

# T7 — Falha (bônus)
python t7_falha/transparencia_falha.py
```

## 🧪 Testes

**Não há suíte de testes automatizados** neste repositório; cada tarefa é validada executando o par `sem_*`/`com_*` e comparando a saída. Na padronização, todos os arquivos `.py` compilaram, e os scripts que não dependem de Redis (T1, T2, T5, T7) executaram; T3 e T6 e `teste_conexao_redis.py` exigem credenciais do Redis e não foram executados.

## ♻️ Reprodutibilidade

- Dependências com versões fixas em `requirements.txt`; use um ambiente virtual limpo.
- T3 e T6 exigem seu próprio Redis (as credenciais do autor não estão no repositório).
- T5 e T7 usam aleatoriedade (`random`) sem semente fixa: a saída detalhada varia entre execuções.
- O resultado da race condition em T6 depende de timing do sistema operacional.

## 📚 Documentação

- [`reflexao.md`](./reflexao.md) — execuções observadas, correção do lock na T6 e respostas ao bloco de reflexão.
- [`transparencia_sd.md`](./transparencia_sd.md) — roteiro original do laboratório.

## ✅ Critérios de avaliação

| Critério | Detalhamento | Peso |
|---|---|---|
| **Código executável** | Tarefas 1, 2, 3, 5 e 6 rodando sem erros | 50% |
| **Reflexão** | 5 respostas em `reflexao.md`, mínimo 4 linhas cada, com ao menos 1 conceito técnico por resposta | 30% |
| **Organização** | Estrutura de arquivos correta, `.env` no `.gitignore`, sem credenciais hardcoded | 10% |
| **Tarefa 7 (bônus)** | Circuit Breaker executável + respostas da Parte B em `reflexao.md` | +10% |

## 📄 Licença

Este repositório **ainda não possui arquivo de licença**; sem licença explícita, todos os direitos permanecem reservados ao autor. Material acadêmico da disciplina.

## 📖 Referências

- TANENBAUM, Andrew S.; VAN STEEN, Maarten. *Distributed Systems: Principles and Paradigms*. 3. ed. Pearson, 2017. Seções 1.3 e 8.5.
- ISO/IEC 10746-1. *Information Technology — Open Distributed Processing — Reference Model: Overview*. 1998.
- NYGARD, Michael T. *Release It! Design and Deploy Production-Ready Software*. 2. ed. Pragmatic Bookshelf, 2018. Cap. 5 (Circuit Breaker).
- DEUTSCH, Peter. *The Eight Fallacies of Distributed Computing*. Sun Microsystems, 1994. Disponível em: <https://nighthacks.com/jag/res/Fallacies.html>.
- MARTIN, Robert C. *Arquitetura Limpa*. Alta Books, 2019. Caps. 17 e 18.
- PYTHON SOFTWARE FOUNDATION. *multiprocessing — Process-based parallelism*. Disponível em: <https://docs.python.org/3/library/multiprocessing.html>

---

<div align="center">
  <img width="70%" alt="pucminas" src="assets/banner-institucional.svg"/>
</div>
<p align="center">Fonte do banner: <a href="https://github.com/joaopauloaramuni">João Paulo Carneiro Aramuni</a></p>
