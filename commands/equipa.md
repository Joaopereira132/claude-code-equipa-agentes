---
description: Envia um pedido à equipa de agentes (tech-lead → arquiteto → developer → tester → revisor-senior, e devops se for preciso)
argument-hint: <o que queres que a equipa faça>
---

O João fez este pedido à equipa:

> $ARGUMENTS

Coordena a equipa de agentes por esta ordem, passando a cada um o resultado do anterior:

1. **tech-lead** — analisa o pedido e o projeto, e devolve o plano com subtarefas, o agente de cada uma e o critério de "feito".
   Se o tech-lead disser que é uma dúvida teórica (não é código), responde diretamente e pára aqui.
2. **arquiteto** — só se o plano incluir desenho (modelo de dados, fluxo, API, estrutura nova).
3. **developer** — implementa as subtarefas de código.
4. **devops** — só se o plano incluir Docker, CI/CD, configuração ou deploy.
5. **tester** — escreve e corre os testes e verifica os critérios de "feito".
   Se o tester reportar ❌, volta ao **developer** com os bugs e repete o tester (no máximo 2 voltas).
6. **revisor-senior** — revisão final.
   Se o veredicto for ❌, volta ao developer com os problemas críticos (no máximo 1 volta) e pede nova revisão.

No fim, entrega ao João, em português europeu:

```
## Resumo
<o que foi feito, em 2–3 frases>

## Ficheiros alterados
- <ficheiro> — o quê e porquê

## Testes
<resultado real do tester>

## Revisão
<veredicto do revisor-senior + sugestões que ficaram por fazer>

## Como explicar isto numa reunião/entrevista
<a explicação do revisor-senior>
```

Não faças commits nem push sem o João pedir.
