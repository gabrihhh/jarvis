# Fluxo de Desenvolvimento com IA — Índice

Doc-índice do fluxo de desenvolvimento que o jarvis instala como slash commands. Serve de **contexto
para o Claude**: dá o mapa do fluxo e aponta **onde** achar cada detalhe, sem precisar carregar tudo.

- **Detalhe executável de cada fase:** `slash/<nome>.md` (copiadas para `~/.claude/commands/` por `jarvis --setup`).
- **Estado de cada plano (dono da verdade):** `plans/plan-N/index.json`.
- **Config do ambiente (por monorepo):** `<MONOREPO>/.claude/estrutura.md` (criado pelo `/setup`).
- **Board visual do fluxo:** `jarvis --kanban` (uma coluna por fase, um card por `plan-N`).

---

## Fonte da verdade — `plans/plan-N/index.json`

**Tudo é atualizado no `index.json`.** É um JSON válido (sem comentários), lido por máquina (inclusive
pelo kanban). Cada fase faz **read-modify-write**: lê o objeto inteiro, altera só os seus campos e
regrava — **nunca** apaga dado de outra fase. O fluxo não toca no Jira.

- **Guard:** cada fase só roda se a anterior estiver com `phases.<fase>.done === true`.
- `/resolve-reviewer` não mexe em `phases` — só adiciona em `reviewRounds`.
- `/done` grava `status: "done"` + `closedAt`.

---

## Ordem das fases

Fluxo linear (cada fase checa a anterior no `index.json`) + `/done` + 1 avulsa + 1 utilitário + 1 interno.

| # | Fase (skill) | O que faz | Lê | Produz |
|---|---|---|---|---|
| 1 | `/setup` | Verifica o `gh`, identifica o monorepo, classifica pastas em API/front | — | `.claude/estrutura.md` |
| 2 | `/scope` | Sincroniza o worktree-base (main/qa) ao remote, mapeia front→API, tira todas as dúvidas, cria + revisa a spec (com cenários de teste) | `.claude/estrutura.md` | `spec.md`, `index.json` (criado) |
| 3 | `/blueprint` | Gera o plano técnico de implementação (+ testes a criar) | `spec.md`, repos | `plano-implementacao.md` |
| 4 | `/execute` | Cria o workspace (worktree + deps por repo), implementa código **e** testes, `/code-review` interno (se existir), abre PR (linguagem leiga), acompanha o CI | `index.json`, `plano-implementacao.md` | PR(s), workspace, `branch` (`<tipo>/<base>/plan-N`) |
| — | `/done` | Encerra o plano | `index.json` | `status:done`/`closedAt` |
| avulso | `/resolve-reviewer` | Resolve feedback do reviewer na PR, garante CI verde, devolve para review | PR, `index.json` | commit/push |
| util | `/worktree` | Lista e remove com segurança os workspaces por plano | `.worktrees/plan-N` | — |
| interno | `/code-review` | Revisa uma PR com agentes em paralelo e comenta | PR | — |

---

## `index.json` — forma canônica

```json
{
  "title": "<título>",
  "type": "<fix|feat>",
  "base": "<main|qa>",
  "repos": ["<repos envolvidos>"],
  "branch": null,
  "pr": null,
  "stack": { "unit": "<stack unit>", "e2e": "<stack e2e>" },
  "scenarios": { "e2e": ["<cenário e2e>"], "unit": ["<cenário unit>"] },
  "phases": {
    "scope":        { "done": false, "startedAt": null, "finishedAt": null },
    "blueprint":    { "done": false, "startedAt": null, "finishedAt": null },
    "execute":      { "done": false, "startedAt": null, "finishedAt": null }
  },
  "reviewRounds": [],
  "artifacts": { "spec": "spec.md", "blueprint": null },
  "workspace": { "root": null, "worktrees": [] },
  "status": null,
  "closedAt": null
}
```

- Chaves de `phases` são **fixas** — cada fase só altera `done`/`startedAt`/`finishedAt` da sua.
- `branch`: definida pelo `/execute` como `<tipo>/<base>/plan-N`.

---

## Artefatos por plano (`plans/plan-N/`)

| Arquivo | Criado por | Conteúdo |
|---|---|---|
| `index.json` | `/scope` | estado estruturado (dono da verdade) |
| `spec.md` | `/scope` | especificação aprovada + revisada |
| `plano-implementacao.md` | `/blueprint` | plano técnico + testes a criar |

---

## Regras transversais

- **Isolamento por `git worktree`:** `/scope` lê de um **worktree-base** do alvo
  (`.worktrees/base/<qa|main>`, sempre alinhado ao remote, nunca toca a cópia primária);
  `/execute` trabalha num **workspace por plano** (`.worktrees/plan-N`, um worktree por repo) —
  permite vários planos em paralelo sem colisão.
- **No sync, a verdade é o remote.**
- **Multi-repo:** todos os repos usam o **mesma branch/título** de commit e PR.
- **Segredos:** nunca ecoar `.env` no transcript; redigir antes de gravar/postar.
- **Travou (erro, ambiguidade, comando indisponível)?** Pare e pergunte.
