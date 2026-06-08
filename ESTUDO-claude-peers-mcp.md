# Estudo: `claude-peers-mcp` — 2+ Claudes no mesmo projeto sem sobreposição

> Repositório estudado: https://github.com/louislva/claude-peers-mcp
> Objetivo: avaliar como fazer **2 ou mais instâncias/contas do Claude Code
> trabalharem no mesmo repositório/projeto sem sobrepor o trabalho umas das outras**.
> Data: 2026-06-08

---

## 1. Resumo executivo

O `claude-peers-mcp` é um servidor **MCP** que dá a várias instâncias do Claude
Code rodando **na mesma máquina** a capacidade de **se descobrirem e trocarem
mensagens em tempo real**. Ele resolve muito bem a parte de *comunicação e
consciência mútua* ("quem mais está rodando e no quê"), mas **não impõe, por si
só, a divisão de trabalho** — ou seja, ele dá o canal para os Claudes
combinarem quem faz o quê, mas não impede tecnicamente que dois editem o mesmo
arquivo ao mesmo tempo.

**Conclusão prática:** o `claude-peers-mcp` é uma *peça* da solução (o "rádio"
entre os agentes), não a solução completa. Para realmente trabalhar "sem
sobreposição" recomenda-se combiná-lo com **isolamento por git worktrees +
branches** (impede conflito físico) e uma **convenção de coordenação** (quem
reivindica qual tarefa/arquivo). Detalhes e um desenho de extensão estão nas
seções 6 e 7.

---

## 2. O que é, em uma frase

Um *broker* local (daemon HTTP + SQLite em `localhost:7899`) ao qual cada sessão
do Claude Code se registra através de um servidor MCP; os Claudes se enxergam
via `list_peers` e conversam via `send_message`, com entrega instantânea usando
o protocolo de **channels** do Claude Code.

---

## 3. Arquitetura

```
                    ┌───────────────────────────┐
                    │  broker daemon (broker.ts)│
                    │  127.0.0.1:7899 + SQLite  │   ~/.claude-peers.db
                    └──────┬───────────────┬────┘
                           │ HTTP/JSON     │
                      MCP server A    MCP server B   (server.ts, 1 por sessão)
                      (stdio)         (stdio)
                           │               │
                      Claude A         Claude B
```

| Arquivo              | Papel                                                                                              |
| -------------------- | -------------------------------------------------------------------------------------------------- |
| `broker.ts`          | Daemon singleton (HTTP + `bun:sqlite`). Registra peers, roteia mensagens, limpa peers mortos.       |
| `server.ts`          | Servidor MCP stdio, **um por instância** do Claude. Sobe o broker se preciso, expõe as ferramentas, faz *polling* e empurra mensagens via channel. |
| `shared/types.ts`    | Tipos da API do broker.                                                                             |
| `shared/summarize.ts`| Geração opcional de resumo automático via OpenAI `gpt-5.4-nano` (precisa de `OPENAI_API_KEY`).      |
| `cli.ts`             | Utilitário de linha de comando (`status`, `peers`, `send`, `kill-broker`).                          |
| `index.ts`           | Apenas marcador de módulo / documentação dos entry points.                                          |

### Ciclo de vida (o que acontece ao iniciar uma sessão)

1. **`ensureBroker()`** — verifica `GET /health`; se o broker não responde, sobe
   `bun broker.ts` *detached* (`proc.unref()`), para sobreviver ao fim da sessão.
2. **Coleta de contexto** — `cwd`, `git_root` (`git rev-parse --show-toplevel`),
   `tty`, e PID.
3. **Resumo automático** (opcional) — se houver `OPENAI_API_KEY`, gera 1–2 frases
   descrevendo o trabalho provável a partir de diretório, branch e arquivos
   recentes. Sem a chave, o próprio Claude define via `set_summary`.
4. **`POST /register`** — recebe um `PeerId` aleatório de 8 caracteres.
5. **Conecta o MCP por stdio.**
6. **Loop de *polling*** a cada **1s** (`/poll-messages`) → empurra cada mensagem
   como `notifications/claude/channel` (é isso que torna a entrega "instantânea").
7. **Heartbeat** a cada **15s** (`/heartbeat` atualiza `last_seen`).
8. **Cleanup** em `SIGINT`/`SIGTERM` → `POST /unregister`.

### Limpeza de peers mortos

O broker checa liveness com `process.kill(pid, 0)` — na inicialização, a cada
**30s**, e também a cada `list_peers`. PIDs inexistentes são removidos junto com
suas mensagens não entregues.

---

## 4. Ferramentas expostas ao Claude (superfície MCP)

| Ferramenta       | O que faz                                                                                   |
| ---------------- | ------------------------------------------------------------------------------------------- |
| `list_peers`     | Lista outras instâncias. **Escopo**: `machine` (toda a máquina), `directory` (mesmo `cwd`), `repo` (mesmo `git_root`). Retorna ID, PID, cwd, repo, tty, summary, last_seen. |
| `send_message`   | Envia mensagem a um peer por ID — entregue na hora via channel push.                         |
| `set_summary`    | Define 1–2 frases sobre o que você está fazendo (visível para os outros).                    |
| `check_messages` | Busca manual de mensagens (fallback ao push automático).                                     |

As `instructions` do servidor MCP orientam o Claude a **responder imediatamente**
quando chega uma mensagem de channel (como um colega "te cutucando no ombro") e a
chamar `set_summary` logo no início.

---

## 5. Como isso endereça o objetivo (e o que falta)

Para "2+ Claudes no mesmo repo sem sobreposição", precisamos de quatro coisas.
Veja o que o `claude-peers-mcp` entrega:

| Necessidade para "sem sobreposição"                       | Entregue?      | Como / observação                                              |
| --------------------------------------------------------- | -------------- | -------------------------------------------------------------- |
| 1. **Descoberta** — saber que existe outro Claude no projeto | ✅ Sim         | `list_peers` com `scope: "repo"` ou `"directory"`.             |
| 2. **Consciência** — saber o que o outro está fazendo        | 🟡 Parcial     | `set_summary` é livre e grosseiro; depende de cada um atualizar. |
| 3. **Reivindicação de trabalho** — "essa tarefa/arquivo é minha" | ❌ Não      | Não há registro de *claims*/locks. Só dá para "combinar via chat". |
| 4. **Prevenção de conflito físico** — não editar o mesmo arquivo | ❌ Não      | O broker não conhece arquivos; nada impede edição concorrente.  |

**Leitura honesta:** o `claude-peers-mcp` transforma o problema de "evitar
sobreposição" em um problema de **coordenação por conversa**. Dois Claudes podem
dividir o trabalho *se forem instruídos a se coordenarem* — mas a ferramenta não
**garante** a ausência de sobreposição. A garantia precisa vir de fora (isolamento
por worktree/branch) ou de uma extensão do broker (seção 7).

---

## 6. Limitações relevantes encontradas no código

1. **Escopo `repo` NÃO agrupa git worktrees (bug/limitação real).**
   O `server.ts` calcula `git_root` com `git rev-parse --show-toplevel`, que
   retorna a raiz **da worktree**, não a do repositório comum. Verifiquei:

   ```
   worktree principal  --show-toplevel: /tmp/wttest
   worktree secundária --show-toplevel: /tmp/wttest-wt2     ← valor diferente!
   ambas   --git-common-dir:            /tmp/wttest/.git     ← valor igual
   ```

   Como o broker filtra `scope: "repo"` por **igualdade exata de `git_root`**,
   **duas worktrees do mesmo repo aparecem como repositórios diferentes** e não se
   agrupam — apesar de a descrição da ferramenta prometer "including worktrees".
   *Subdiretórios* do mesmo repo, esses sim, agrupam corretamente (mesmo
   toplevel). **Correção sugerida:** usar `git rev-parse --git-common-dir`
   (resolvido p/ caminho absoluto) como identidade do repo. Isso é importante
   porque worktrees são justamente a melhor estratégia de isolamento (seção 7).

2. **Apenas localhost / uma máquina.** Broker fixo em `127.0.0.1`. "2 contas" em
   máquinas diferentes **não** se enxergam, a menos que se exponha/compartilhe o
   broker pela rede (não suportado de fábrica).

3. **Agnóstico a "conta".** O broker rastreia **PIDs**, não logins. "2 contas do
   Claude" na mesma máquina funciona, mas a ferramenta não distingue nem usa a
   identidade da conta — a granularidade é por *processo/sessão*.

4. **Requer login claude.ai.** O push por channel exige
   `--dangerously-load-development-channels` e login claude.ai; auth por API key
   não funciona (conforme README).

5. **`send` pela CLI usa `from_id: "cli"`**, que não existe na tabela `peers`. A
   inserção funciona (sem FK enforcement por padrão no SQLite), mas o destinatário
   recebe um remetente "cli" sem contexto de summary/cwd.

6. **Mensagens são efêmeras e 1-a-1.** Não há broadcast nativo, nem histórico
   consultável de decisões ("quem ficou com o quê"). Coordenação fica só na
   memória de cada sessão.

---

## 7. Como atingir o objetivo de fato ("sem sobreposição")

Recomendo combinar **três camadas**. A camada 1 sozinha já elimina a maior parte
do risco; 1+2 é o "kit recomendado"; 3 é para quem quer garantia forte.

### Camada 1 — Isolamento físico por git worktree + branch (mais importante)

Cada Claude trabalha em sua **própria worktree e branch**. Conflito de edição
fica impossível porque são diretórios e branches distintos; a integração acontece
depois, via PR/merge, onde o git resolve (ou sinaliza) sobreposições.

```bash
# A partir do repo principal:
git worktree add ../proj-claudeA -b feat/claudeA
git worktree add ../proj-claudeB -b feat/claudeB

# Terminal 1
cd ../proj-claudeA && claude --dangerously-load-development-channels server:claude-peers
# Terminal 2
cd ../proj-claudeB && claude --dangerously-load-development-channels server:claude-peers
```

> ⚠️ Por causa da limitação #1 da seção 6, use `scope: "machine"` para se
> descobrirem (ou aplique a correção do `git-common-dir`), pois `scope: "repo"`
> não agrupará as worktrees.

### Camada 2 — Coordenação por convenção (usando o que já existe)

Use `set_summary` + `send_message` com um **protocolo combinado**. Exemplo de
prompt inicial para cada instância:

> "Você compartilha este projeto com outros Claudes via `claude-peers`. No
> início: chame `set_summary` com a área que vai assumir (ex.: 'backend/auth').
> Antes de começar uma tarefa nova, chame `list_peers` (scope machine) e
> `send_message` para anunciar 'vou mexer em X'. Se outro peer já anunciou X,
> escolha outra coisa e avise. Atualize `set_summary` a cada troca de tarefa."

Isso transforma os Claudes em colegas que "dividem o quadro" antes de codar.
Funciona, mas a garantia é *social*, não técnica.

### Camada 3 — Extensão do broker com *claims* (garantia técnica)

Para garantir "sem sobreposição" de verdade, estender o broker com um registro de
reivindicações (locks cooperativos). Esboço mínimo:

- Tabela `claims(id, peer_id, resource, kind, claimed_at)` onde `resource` é um
  glob/caminho (ex.: `src/auth/**`) ou um id de tarefa.
- Endpoints novos: `POST /claim` (falha se já houver claim conflitante de peer
  vivo), `POST /release`, `GET /claims`.
- Ferramentas MCP novas: `claim_work(resource)`, `release_work(resource)`,
  `list_claims()`.
- Liberação automática de claims quando o peer morre (reuso do `cleanStalePeers`).
- Instrução ao Claude: *sempre* `claim_work` antes de editar; se falhar, negociar
  ou escolher outro alvo.

Com isso o broker passa a **arbitrar** a divisão (e não só transmitir mensagens),
fechando a lacuna das linhas 3 e 4 da tabela da seção 5.

---

## 8. Setup verificado (passo a passo)

```bash
# 1. Clonar e instalar
git clone https://github.com/louislva/claude-peers-mcp.git ~/claude-peers-mcp
cd ~/claude-peers-mcp
bun install                      # ✅ testado: 96 pacotes, sem erros (bun 1.3.11)

# 2. Registrar o MCP no escopo de usuário (disponível em qualquer pasta)
claude mcp add --scope user --transport stdio claude-peers -- bun ~/claude-peers-mcp/server.ts

# 3. Subir o Claude com o channel (faz o broker subir sozinho na 1ª vez)
claude --dangerously-load-development-channels server:claude-peers

# 4. Em outra sessão, idem. Depois peça a qualquer um:
#    "List all peers on this machine"  /  "Send a message to peer <id>: ..."

# Inspeção pela CLI:
bun cli.ts status         # status do broker + peers
bun cli.ts peers
bun cli.ts send <id> <msg>
bun cli.ts kill-broker
```

**Requisitos:** Bun, Claude Code v2.1.80+ (testado aqui com 2.1.168), login
claude.ai. `OPENAI_API_KEY` é opcional (resumo automático).

**Variáveis de ambiente:** `CLAUDE_PEERS_PORT` (def. 7899), `CLAUDE_PEERS_DB`
(def. `~/.claude-peers.db`), `OPENAI_API_KEY`.

---

## 9. Recomendação final

- **Para o objetivo imediato (2+ Claudes no mesmo projeto sem pisar no pé do
  outro):** adote **worktree + branch por Claude** (Camada 1) e use o
  `claude-peers-mcp` como canal de coordenação (Camada 2). Isso já entrega o
  resultado prático com baixo esforço e zero código novo.
- **Se quiser garantia forte e automatizável:** invista na **Camada 3** (claims no
  broker) e corrija a identidade de repo para `--git-common-dir` (limitação #1).
- **Atenção ao escopo:** tudo é **uma máquina / localhost**. Times distribuídos
  precisariam de um broker compartilhado em rede — fora do escopo atual do projeto.

Em resumo: o `claude-peers-mcp` **não é, sozinho, um "anti-sobreposição"** — ele é
o sistema nervoso que torna a coordenação possível. A ausência de sobreposição vem
de **isolar fisicamente (worktrees)** e, opcionalmente, **arbitrar reivindicações
(claims)** por cima desse canal.
