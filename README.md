# skill-reuniao-de-resultado

Skill do Claude Code que **constrói o sistema completo de Reunião de Resultado** (a "Reunião Secreta" das empresárias que escalam) pra qualquer negócio — diagnóstico, estrutura, condução, implementação e primeira reunião — em pacote pronto pra usar.

Empresária para de ter reunião que não decide nada. Time entra na sala sabendo o que apresentar, sai da sala com plano de ação por escrito, e na semana seguinte os números mudaram.

Criada por [Tata Gonçalves](https://mentoriaimperioia.com) — parte do ecossistema Mentoria Império IA.

---

## O que ela faz

Quando você invoca `/reuniao-de-resultado` no Claude Code, ela:

1. **Detecta o modo de uso** — pergunta se você já tem reunião rodando hoje (Modo Transcrição) ou se está partindo do zero (Modo Do Zero).
2. **Modo Transcrição** — você cola a transcrição de uma reunião real, e a skill diagnostica os 7 sintomas, mapeia contra os 7 erros do bloco 5, e entrega plano de transformação personalizado.
3. **Modo Do Zero** — entrevista curta de 5 perguntas (negócio, time, dor, indicadores, frequência) e monta o sistema do zero.
4. **Lê os 6 blocos do método** — diagnóstico, estrutura, core, condução, implementação, primeira reunião — antes de gerar cada entregável.
5. **Personaliza 14 templates do vault** + 1 dashboard HTML interativo com os dados do briefing/diagnóstico.
6. **Humaniza textos sensíveis** — comunicado pro grupo e roteiro da primeira reunião passam por `/voz-humana-br` antes de entregar (obrigatório).
7. **Salva no Obsidian Vault** — pasta `03 - Projetos/Reuniao-Resultado-{NEGOCIO}/` com 14 arquivos `.md` + `dashboard.html`.

## Os 6 blocos do método

| Bloco | O que cobre |
|-------|-------------|
| 1 — Diagnóstico | 7 sintomas de reunião quebrada, mentalidade da grande empresa, o que parar de fazer |
| 2 — Estrutura | 5 motores universais, agenda sagrada, checklist 6 passos |
| 3 — Core | Ata, 3 visualizações, regra de ouro, FCA/UFCA, 5 porquês, plano de ação |
| 4 — Condução | Feedback sem destruir, cobrança não-tóxica, desculpa repetida, EFEITO BRIO |
| 5 — Implementação | Daily × mensal, 7 erros que arruínam, engajamento, ritual sem o dono |
| 6 — Primeira reunião | Comunicado pro grupo, roteiro frase por frase, compromisso público |

## Entregáveis (15 arquivos sempre)

```
~/Documents/Obsidian Vault/03 - Projetos/Reuniao-Resultado-{NEGOCIO}/
├── 00-Overview.md
├── 01-Diagnostico-7-Sintomas.md
├── 02-Os-2-3-Indicadores.md
├── 03-Agenda-Sagrada.md
├── 04-Checklist-6-Passos.md
├── 05-Template-Ata.md
├── 06-FCA-5-Porques.md
├── 07-Plano-Acao-Meta-Risco.md
├── 08-Feedback-Sem-Destruir.md
├── 09-Cobrar-Sem-Ser-Toxico.md
├── 10-Efeito-Brio.md
├── 11-7-Erros-Que-Arruinam.md
├── 12-Comunicado-Grupo-Hoje.md
├── 13-Roteiro-Primeira-Reuniao.md
└── dashboard.html
```

## Modos pós-construção

Depois que o pacote tá pronto, dá pra voltar pedindo:

- **"Auditar minha reunião de ontem"** — roda o diagnóstico em transcrição nova
- **"Refazer ata"** — atualiza só o template de ata
- **"Plano de ação pra meta X em risco"** — gera só o plano (bloco 3)
- **"Roteiro pra próxima reunião"** — gera só o roteiro

## Como instalar

No terminal:

```bash
cd ~/.claude/skills/
git clone https://github.com/tatagoncalvesof/skill-reuniao-de-resultado.git reuniao-de-resultado
```

Pronto. Reinicie o Claude Code e a skill `/reuniao-de-resultado` aparece disponível.

> **Nota:** o `git clone` renomeia pra `reuniao-de-resultado` (sem prefixo `skill-`) pra bater com o `name` declarado no `SKILL.md`.

## Como usar

Dentro do Claude Code, basta pedir:

- `/reuniao-de-resultado` — invocação direta
- "monta a reunião de resultado pro meu negócio"
- "minhas reuniões não decidem nada, me ajuda"
- "ninguém apresenta números na reunião"
- "estruturar reunião do time"

A skill detecta o modo (transcrição ou do zero) e conduz o resto.

## Integrações com outras skills

A `/reuniao-de-resultado` foi desenhada pra orquestrar com outras skills do ecossistema Imperatriz quando faz sentido:

- **`/transcript-fixer`** — sugerida automaticamente no Modo Transcrição se a transcrição vier crua de STT (Whisper, Otter, etc).
- **`/voz-humana-br`** — obrigatória nos textos sensíveis (comunicado pro grupo, roteiro da primeira reunião). Não entrega texto sem humanizar.
- **`/mecanismo-unico`** — sugerida no Modo Do Zero se a empresária travar na pergunta dos indicadores ("não sei quais números olhar"). Mecanismo único clareia o que diferencia o negócio e por consequência os indicadores que importam.

## Estrutura do repo

```
skill-reuniao-de-resultado/
├── SKILL.md                          ← contrato da skill (Claude Code lê aqui)
├── references/                       ← os 6 blocos do método
│   ├── bloco-1-diagnostico.md
│   ├── bloco-2-estrutura.md
│   ├── bloco-3-core.md
│   ├── bloco-4-conducao.md
│   ├── bloco-5-implementacao.md
│   └── bloco-6-primeira-reuniao.md
├── assets/
│   ├── dashboard-template.html       ← dashboard interativo
│   └── vault-templates/              ← os 14 templates do vault
│       ├── 00-Overview.md
│       ├── 01-Diagnostico-7-Sintomas.md
│       └── ... (12 outros)
├── README.md
└── LICENSE
```

## Filosofia

1. **Reunião não é informe.** Reunião é arena de decisão — entrou apresentando número, sai com responsável + prazo + ação.
2. **Sintoma não é causa.** Os 7 sintomas (bloco 1) levam até o problema real. FCA/UFCA + 5 porquês fazem o resto.
3. **Indicador certo > muitos indicadores.** 2-3 que importam vencem 27 que ninguém olha.
4. **Texto humanizado vence template padrão.** Comunicado pro grupo e roteiro têm que soar como você falando — não como manual de RH.
5. **Empresária sai pronta pra rodar.** Pacote tem dashboard, ata, checklist, comunicado, roteiro. Semana que vem dá pra fazer a primeira reunião.

## Licença

MIT — use, modifique, distribua. Crédito é bem-vindo, não é obrigatório.

---

Feito por Tata Gonçalves — [mentoriaimperioia.com](https://mentoriaimperioia.com)
