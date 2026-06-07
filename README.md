<img width="1600" style="height:auto; border-radius: 12px;" alt="banner" src="images/banner.png" />

# Lab 04 — Transparência em Sistemas Distribuídos

> Os sete tipos de transparência do modelo RM-ODP (ISO/IEC 10746) traduzidos em código Python executável: cada tarefa contrasta uma implementação **sem** o padrão (acoplada, frágil, vazando detalhes de infraestrutura para o cliente) com uma versão **com** o padrão, que esconde essa complexidade sem alterar uma linha do código que a consome.

---

## 🛠️ Stack Principal

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Redis Cloud](https://img.shields.io/badge/Redis_Cloud-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![WebSockets](https://img.shields.io/badge/WebSockets-async%2Fawait-4B8BBE?style=for-the-badge&logo=websocket&logoColor=white)
![asyncio](https://img.shields.io/badge/asyncio-Event_Loop-3776AB?style=for-the-badge&logo=python&logoColor=white)
![multiprocessing](https://img.shields.io/badge/multiprocessing-GIL--free-FFD43B?style=for-the-badge&logo=python&logoColor=black)
![python-dotenv](https://img.shields.io/badge/python--dotenv-.env-ECD53F?style=for-the-badge&logo=python&logoColor=black)

---

## 📑 Sumário

- [Sobre o projeto](#-sobre-o-projeto)
- [Estrutura do repositório](#-estrutura-do-repositório)
- [Tarefas e tipos de transparência](#-tarefas-e-tipos-de-transparência)
- [Pré-requisito: Redis Cloud](#-pré-requisito-redis-cloud)
- [Variáveis de ambiente](#-variáveis-de-ambiente)
- [Instalação e execução](#-instalação-e-execução)
- [Reflexão](#-reflexão)
- [Critérios de avaliação](#-critérios-de-avaliação)
- [Referências](#-referências)

---

## 📖 Sobre o projeto

Este repositório reúne as entregas do **Lab 04** da disciplina **Laboratório de Desenvolvimento de Aplicações Móveis e Distribuídas** (Engenharia de Software — PUC Minas, professor Cristiano de Macedo Neto).

A norma **ISO/IEC 10746 (RM-ODP)** define **transparência** como a propriedade de um sistema distribuído de esconder do programador a separação entre seus componentes — do ponto de vista do código cliente, o sistema deve se comportar como se fosse centralizado. O laboratório traduz cada um dos **sete tipos de transparência** em um par de scripts Python "antes e depois":

- um script **`sem_*`**, que expõe a infraestrutura distribuída diretamente no código cliente — IP fixo, lógica de transporte acoplada, race conditions reproduzíveis;
- um script **`com_*`**, que aplica um padrão de projeto (Strategy, Service Locator, máquina de estados, lock distribuído, Circuit Breaker...) para esconder essa complexidade do chamador.

As Tarefas 1 a 6 são obrigatórias; a Tarefa 7 (Circuit Breaker) é bônus. As execuções observadas, a correção aplicada na Tarefa 6 e as respostas ao bloco de reflexão estão documentadas em [`reflexao.md`](./reflexao.md); o roteiro completo do laboratório está em [`transparencia_sd.md`](./transparencia_sd.md).

---

## 🗂️ Estrutura do repositório

```
lab04/
├── .env                            # credenciais do Redis Cloud (não versionado)
├── teste_conexao_redis.py          # valida a conexão com o Redis Cloud antes das tarefas
├── t1_acesso/
│   ├── sem_acesso.py               # origem da config decidida com if/elif no cliente
│   ├── com_acesso.py               # Strategy + factory (ConfigRepository)
│   └── config.json
├── t2_localizacao/
│   ├── sem_localizacao.py          # IP fixo — qualquer mudança exige redeploy
│   └── com_localizacao.py          # ServiceLocator + variáveis de ambiente
├── t3_migracao/
│   ├── instancia_a.py              # salva a sessão no Redis e encerra
│   └── instancia_b.py              # processo independente que recupera a sessão
├── t4_relocacao/
│   └── relocacao_websocket.py      # cliente WebSocket com máquina de estados + buffer
├── t5_replicacao/
│   └── replicacao_transparente.py  # pool de réplicas com balanceamento e failover
├── t6_concorrencia/
│   ├── sem_concorrencia.py         # race condition reproduzível com multiprocessing
│   └── com_concorrencia.py         # lock distribuído via Redis SET NX EX
├── t7_falha/
│   └── transparencia_falha.py      # Circuit Breaker (bônus)
├── reflexao.md                     # execuções observadas, correções e bloco de reflexão
└── transparencia_sd.md             # roteiro completo do laboratório
```

---

## 🧩 Tarefas e tipos de transparência

---

#### 🗝️ T1 — Transparência de Acesso `t1_acesso`

> *"O cliente pede `repo.get("database")` e recebe a configuração — sem nunca saber se ela veio de um arquivo local ou de uma chamada HTTP."*

Aplica **Strategy + Factory**: `ConfigRepository` define o contrato `get(key)`, enquanto `LocalConfig` e `RemoteConfig` são estratégias concretas que encapsulam cada mecanismo de acesso. A factory `get_repo_from_env()` decide qual backend instanciar a partir da variável `CONFIG_BACKEND`, mantendo essa decisão fora do código cliente — trocar de backend vira configuração, não alteração de código.

**Arquivos:** `sem_acesso.py` (origem decidida via `if/elif` acoplado ao cliente) · `com_acesso.py` (`ConfigRepository` / `LocalConfig` / `RemoteConfig` / `get_repo_from_env`) · `config.json`

---

#### 🧭 T2 — Transparência de Localização `t2_localizacao`

> *"`buscar_usuario(1)` funciona da mesma forma esteja o `user-service` em `localhost` ou em outro datacenter."*

O `ServiceLocator` resolve **nomes lógicos de serviço** (`user-service`, `product-service`) para URLs concretas a partir de um `SERVICE_REGISTRY` lido das variáveis de ambiente `USER_SERVICE_URL` / `PRODUCT_SERVICE_URL`. Em produção, esse dicionário seria substituído por Consul, etcd ou o DNS interno do Kubernetes — sem que a interface do locator mudasse.

**Arquivos:** `sem_localizacao.py` (IP fixo `192.168.10.42` — qualquer mudança de servidor exige redeploy) · `com_localizacao.py` (`ServiceLocator.resolve()` + registry configurável)

---

#### 📦 T3 — Transparência de Migração `t3_migracao`

> *"A Instância A salva a sessão no Redis e encerra; a Instância B sobe como processo independente, lê a mesma chave e continua de onde parou — sem nenhuma comunicação direta entre as duas."*

Demonstra o princípio **stateless application + stateful store**: o estado (`session:user_42`) vive no Redis Cloud, não na memória do processo, então qualquer réplica que conheça a chave consegue assumir o trabalho de onde a anterior parou.

**Arquivos:** `instancia_a.py` (`save_session` via `setex`, processo encerra logo em seguida) · `instancia_b.py` (`get_session` recupera o estado em um processo totalmente novo)

---

#### 🔌 T4 — Transparência de Relocação `t4_relocacao`

> *"O código de negócio continua chamando `.send()` normalmente — toda a complexidade de reconexão e reenvio de mensagens é resolvida internamente pelo cliente."*

Exercício de leitura e análise de código (sem execução). O `TransparentWSClient` modela a relocação como uma **máquina de estados explícita** (`CONNECTED → MIGRATING → RECONNECTING → CONNECTED`) e usa um `_message_buffer` para reter, em ordem, as mensagens enviadas durante a transição — reenviando-as assim que a nova conexão é estabelecida. A discussão cobre a diferença entre migração (processo encerrado antes da troca) e relocação (conexão ativa durante a troca), além dos limites de garantia do reenvio (*at-least-once* vs. *exactly-once*).

**Arquivo:** `relocacao_websocket.py`

---

#### 🪞 T5 — Transparência de Replicação `t5_replicacao`

> *"O cliente chama `pool.query(sql)` sem saber se a leitura caiu numa réplica saudável, numa réplica fora do ar ou precisou recorrer ao master."*

`ReplicaPool` faz **balanceamento aleatório de leituras** entre réplicas saudáveis e **failover automático** para o master quando uma réplica falha; escritas (`write=True`) sempre vão direto para o master. A versão atual corrige um bug de recursão do fallback original — o `except` chamava `connect(self.master_dsn)` diretamente em vez de invocar `query()` de novo, evitando um `RecursionError` em cascatas de falha.

**Arquivo:** `replicacao_transparente.py`

---

#### 🔒 T6 — Transparência de Concorrência `t6_concorrencia`

> *"Dois processos tentam debitar a mesma conta ao mesmo tempo — só um lock distribuído correto garante que o saldo final saia certo."*

Compara uma transferência **sem** controle de concorrência — race condition reproduzida de forma confiável com `multiprocessing` (cada processo tem seu próprio interpretador e seu próprio GIL, ao contrário de `threading`) — com uma versão que usa `distributed_lock`, um lock distribuído via **Redis `SET NX EX`**: atômico entre processos e máquinas distintas, com `retry` + `timeout` enquanto o recurso está ocupado e `TTL` para evitar deadlock caso o processo trave dentro da seção crítica.

**Arquivos:** `sem_concorrencia.py` (saldo final incorreto — perda por race condition) · `com_concorrencia.py` (`distributed_lock` + saldo final correto: R$500)

---

#### 🛡️ T7 — Transparência de Falha e seus limites `t7_falha` (bônus)

> *"Esconder uma chamada de rede atrás de uma função que parece local não elimina a latência nem a possibilidade de falha — só transfere o problema para quem não sabe que ele existe."*

Implementa um **Circuit Breaker** (`CLOSED → OPEN → HALF_OPEN`) que falha rápido quando um serviço externo está instável, evitando sobrecarregar um sistema já degradado, e discute por que `async/await`, `Optional` e timeouts explícitos são formas corretas de **quebrar a transparência conscientemente** — referência direta à 2ª falácia da computação distribuída de Peter Deutsch ("a latência é zero").

**Arquivo:** `transparencia_falha.py`

---

## 🔑 Pré-requisito: Redis Cloud

As Tarefas 3 e 6 dependem de um Redis **externo e compartilhado entre processos distintos** — usado tanto como *store* de sessão (migração) quanto como árbitro do lock distribuído (concorrência). O laboratório usa o **Redis Cloud**, plano gratuito Essentials (30 MB, sem cartão de crédito):

1. Crie a conta em [redis.io/try-free](https://redis.io/try-free/) e provisione um banco gratuito — região recomendada `South America (São Paulo) — sa-east-1`.
2. Copie host, porta e senha para o arquivo `.env` (ver seção abaixo).
3. Rode `python teste_conexao_redis.py` para validar a conexão antes de seguir para as tarefas.

> ⚠️ O plano gratuito **não oferece suporte a TLS** — por isso `get_redis()` é sempre chamado com `ssl=False`. Sem isso, a conexão falha com `[SSL: WRONG_VERSION_NUMBER]`.

---

## 🔐 Variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto com as credenciais do Redis Cloud. **Nunca o versione** — ele já está listado no `.gitignore`.

```dotenv
REDIS_HOST=seu-host.redis-cloud.com
REDIS_PORT=12345
REDIS_PASSWORD=sua_senha_redis
```

---

## 🚀 Instalação e execução

### Pré-requisitos

- Python 3.11+
- Conta gratuita no Redis Cloud (ver seção acima)

### Passo a passo

```bash
# 1. Clone o repositório
git clone https://github.com/marcosffp/lab04.git
cd lab04

# 2. Crie e ative um ambiente virtual
python -m venv venv
source venv/bin/activate        # Linux/macOS
# venv\Scripts\activate.bat     # Windows

# 3. Instale as dependências
pip install requests redis websockets python-dotenv

# 4. Configure o .env com host/porta/senha do Redis Cloud (ver seção acima)

# 5. Valide a conexão com o Redis
python teste_conexao_redis.py
```

### Executando cada tarefa

```bash
# T1 — Acesso: compare os dois cenários
python t1_acesso/sem_acesso.py
python t1_acesso/com_acesso.py

# T2 — Localização
python t2_localizacao/sem_localizacao.py
python t2_localizacao/com_localizacao.py

# T3 — Migração: rode A primeiro até encerrar, depois B (processos/terminais separados)
python t3_migracao/instancia_a.py
python t3_migracao/instancia_b.py

# T4 — Relocação é um exercício de leitura e análise de código (sem execução)

# T5 — Replicação
python t5_replicacao/replicacao_transparente.py

# T6 — Concorrência: compare o saldo final dos dois cenários
python t6_concorrencia/sem_concorrencia.py
python t6_concorrencia/com_concorrencia.py

# T7 — Falha (bônus)
python t7_falha/transparencia_falha.py
```

---

## 📝 Reflexão

As execuções observadas, a correção do lock distribuído na Tarefa 6 (de "aborta na primeira tentativa" para "aguarda com retry + timeout") e as respostas às cinco questões do bloco de reflexão — síntese sobre os 7 tipos de transparência, trade-offs de esconder a distribuição, conexão com o Lab 02, GIL vs. `multiprocessing` e o desafio técnico do provisionamento do Redis Cloud — estão documentadas em [`reflexao.md`](./reflexao.md).

---

## ✅ Critérios de avaliação

| Critério | Detalhamento | Peso |
|---|---|---|
| **Código executável** | Tarefas 1, 2, 3, 5 e 6 rodando sem erros, organizadas conforme a estrutura do repositório | 50% |
| **Reflexão** | 5 respostas em `reflexao.md`, mínimo 4 linhas cada, com ao menos 1 conceito técnico por resposta | 30% |
| **Organização** | Estrutura de arquivos correta, `.env` no `.gitignore`, sem credenciais hardcoded no código | 10% |
| **Tarefa 7 (bônus)** | Circuit Breaker executável + respostas das questões da Parte B em `reflexao.md` | +10% |

---

## 📚 Referências

- TANENBAUM, Andrew S.; VAN STEEN, Maarten. *Distributed Systems: Principles and Paradigms*. 3. ed. Pearson, 2017. Seções 1.3 e 8.5.
- ISO/IEC 10746-1. *Information Technology — Open Distributed Processing — Reference Model: Overview*. 1998.
- NYGARD, Michael T. *Release It! Design and Deploy Production-Ready Software*. 2. ed. Pragmatic Bookshelf, 2018. Cap. 5 (Circuit Breaker).
- DEUTSCH, Peter. *The Eight Fallacies of Distributed Computing*. Sun Microsystems, 1994. Disponível em: <https://nighthacks.com/jag/res/Fallacies.html>.
- MARTIN, Robert C. *Arquitetura Limpa: o guia do artesão para estrutura e design de software*. Alta Books, 2019. Caps. 17 e 18 (Boundaries).
- PYTHON SOFTWARE FOUNDATION. *multiprocessing — Process-based parallelism*. Disponível em: <https://docs.python.org/3/library/multiprocessing.html>

---

<div align="center">
  <img width="70%" alt="pucminas" src="images/banner-institucional.svg"/>
</div>
<p align="center">Fonte do banner: <a href="https://github.com/joaopauloaramuni">João Paulo Carneiro Aramuni</a></p>
