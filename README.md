# Equipa de agentes para o Claude Code

Uma "equipa de desenvolvimento" dentro do Claude Code. Tu falas com o **tech-lead**, ele divide o trabalho e distribui-o pelos outros agentes.

```
Tu ──► /equipa "pedido"
          │
          ▼
      tech-lead  (plano + quem faz o quê)
          │
          ├──► arquiteto       (modelo de dados, fluxo, API)
          ├──► developer       (código)
          ├──► devops          (Docker, CI/CD)   ← só se for preciso
          ├──► tester          (testes; se falhar volta ao developer)
          └──► revisor-senior  (revisão final + explicação para ti)
          │
          ▼
      Resumo final para ti
```

| Agente | O que faz | Pode editar ficheiros? |
|---|---|---|
| tech-lead | Percebe o pedido, divide em subtarefas, decide quem faz | Não |
| arquiteto | Desenho: modelo de dados (PK/FK), fluxo, API, decisões | Só `docs/` |
| developer | Implementa o código completo, explica onde e porquê | Sim |
| tester | Escreve e corre testes, reporta bugs | Sim (só testes) |
| revisor-senior | Revê segurança e qualidade, explica para entrevistas | Não |
| devops | Docker, Compose, CI/CD, `.env.example` | Sim |

---

## Passo 1 — Instalar o Claude Code (uma vez)
Precisas do Node.js 18 ou superior. No terminal:
```bash
npm install -g @anthropic-ai/claude-code
```
Depois, dentro da pasta de um projeto, corre `claude` e faz login com a tua conta.

## Passo 2 — Copiar os agentes (escolhe UMA opção)

**Opção A — disponível em todos os teus projetos (recomendado)**

Windows (PowerShell):
```powershell
mkdir "$HOME\.claude\agents" -Force
mkdir "$HOME\.claude\commands" -Force
Copy-Item .\agents\*.md "$HOME\.claude\agents\"
Copy-Item .\commands\*.md "$HOME\.claude\commands\"
```

Linux / macOS:
```bash
mkdir -p ~/.claude/agents ~/.claude/commands
cp agents/*.md ~/.claude/agents/
cp commands/*.md ~/.claude/commands/
```

**Opção B — só num projeto**

Copia as pastas `agents` e `commands` para dentro de `.claude/` na raiz desse projeto
(fica `.claude/agents/...` e `.claude/commands/...`).

## Passo 3 — Confirmar
Abre o Claude Code num projeto e escreve:
```
/agents
```
Tens de ver os 6 agentes na lista.

## Passo 4 — Usar

**A equipa toda (pipeline completo):**
```
/equipa Adiciona ao Osmose um endpoint que devolve a média das leituras de um sensor nas últimas 24 horas
```

**Um agente só:**
```
Usa o agente revisor-senior para rever o ficheiro src/services/authService.js
Usa o agente arquiteto para desenhar o modelo de dados de uma app de reservas de salas
Usa o agente devops para criar um pipeline de GitHub Actions que corre os testes
```

---

## Dicas
- **Poupar o limite de uso:** para tarefas pequenas chama só o agente que precisas, em vez do `/equipa` completo.
- **Modelo:** todos usam `model: inherit` (o mesmo modelo da sessão). Para gastar menos, muda para `model: sonnet` ou `haiku` nos agentes mais simples (por exemplo, o tester).
- **Segurança:** os agentes não fazem commit nem push sem tu pedires.
- **Aprender:** pede sempre ao revisor-senior a secção "Como explicar isto numa entrevista". É ótimo para preparar entrevistas técnicas.
