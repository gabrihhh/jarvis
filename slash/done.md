---
name: done
description: Encerra um plano — lê o index.json do plano ativo, marca a fase como concluída (status/closedAt)
---

# /done — Encerrar o Plano

## Uso

```
/done
```

Sem argumentos. É a fase final do fluxo: marca o plano como **encerrado** no `index.json`. Roda na **raiz do monorepo**.

---

## REGRA GLOBAL

- Esta fase **não implementa nada** — só registra o encerramento.
- Toda escrita no `index.json` é **read-modify-write**: leia o objeto inteiro, altere só os campos desta fase e regrave. **Nunca** apague dados das outras fases.
- Se travar — plano ambíguo, arquivo ausente — **pare e pergunte**.

---

## Passo 1 — Descobrir o plano ativo

O kanban injeta o plano no env. Leia:

```bash
echo "$JARVIS_PLAN"
```

- Se **veio um valor** (ex.: `plan-3`), use-o como `PLAN`.
- Se **vazio** (rodando fora do kanban), liste e escolha o mais recente, confirmando com o usuário:
  ```bash
  ls -d plans/plan-* 2>/dev/null | sed 's#.*/plan-##' | sort -n | tail -1
  ```
  `PLAN = plan-<maior>`. Se houver dúvida sobre qual plano encerrar, **pergunte ao usuário**.

---

## Passo 2 — Ler o `index.json`

```bash
cat "plans/$PLAN/index.json"
```

Se o arquivo não existir, encerre avisando que o plano não tem `index.json` (rode `/scope` antes). Guarde o objeto lido inteiro.

---

## Passo 3 — Guard leve: execute concluído?

Confira `phases["execute"].done` no objeto lido (é a última fase antes do `/done`).

- Se **true**, siga.
- Se **false**, avise e confirme:
  ```
  ⚠️ A fase /execute ainda não está concluída neste plano.
  Deseja encerrar mesmo assim? (sim / não)
  ```
  Só siga com um **sim** explícito.

---

## Passo 4 — Marcar como encerrado (read-modify-write)

Registre o horário:

```bash
date '+%Y-%m-%d %H:%M'
```
Guarde como `FIM`.

No objeto lido no Passo 2, **adicione/atualize apenas** os campos de encerramento, preservando todo o resto, e regrave `plans/$PLAN/index.json` com a ferramenta Write (JSON válido, sem comentários):

- `"status": "done"`
- `"closedAt": "<FIM>"`

Todas as demais chaves (`title`, `type`, `phases`, `reviewRounds`, `artifacts`, …) permanecem **exatamente como estavam**.

---

## Passo 5 — Resumo Final

```
✅ /done — plano encerrado

  Plano:    <PLAN> — <title>
  Encerrado: <FIM>

O plano está concluído. No kanban, o card fica na coluna Done.
```
