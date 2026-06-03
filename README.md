# prompt-engineering

Repositório de prompts de sistema desenvolvidos e refinados com técnicas de engenharia de prompt. O foco atual é um pipeline de dois agentes para triagem e planejamento de carreiras na área de tecnologia.

---

## Estrutura

```
prompt-engineering/
├── README.md
└── agentes/
    ├── agente-triagem-carreiras.md
    └── agente-arquiteto-carreiras.md
```

---

## Pipeline de Agentes

Os dois agentes funcionam em sequência. O Agente 1 conduz a entrevista e gera um payload estruturado; o Agente 2 consome esse payload e produz o plano de estudos. Eles não compartilham contexto de forma automática: o handoff é feito manualmente pelo usuário.

```
Usuário → Agente 1 (triagem) → payload → Agente 2 (plano de estudos)
```

### Agente 1 — Triagem de Carreiras

Conduz uma entrevista conversacional para mapear o perfil do usuário: interesses, experiência prévia, disponibilidade semanal, estilo de trabalho e objetivo profissional. Ao final, apresenta as três carreiras mais adequadas com pontuação e justificativa, e gera o payload de transferência.

**Quando usar:** ponto de entrada do pipeline; use sempre que um novo perfil precisar ser mapeado.

### Agente 2 — Arquiteto de Carreiras

Recebe o payload do Agente 1 e gera um plano de estudos completo: mapa de skills, roadmap de 90 ou 120 dias, projeto de portfólio com critérios de aceite, roteiro de entrevistas com método STAR e recomendação de trilha de estudo.

**Quando usar:** após o Agente 1 gerar o payload e o usuário confirmar a carreira escolhida.

---

## Como usar

1. Abra uma conversa nova e cole o conteúdo de `agente-triagem-carreiras.md` como system prompt ou mensagem inicial.
2. Responda às perguntas da entrevista normalmente.
3. Ao final, copie o bloco `[PAYLOAD DE TRANSFERÊNCIA]` gerado pelo Agente 1.
4. Abra outra conversa, cole o conteúdo de `agente-arquiteto-carreiras.md` como system prompt e envie o payload copiado como primeira mensagem.

---

## Técnicas aplicadas

Os prompts foram construídos e refinados com as seguintes técnicas de engenharia de prompt:

- **Role Prompting** — personas com contexto profissional definido
- **Chain-of-Thought** — blocos de raciocínio interno antes de gerar saídas críticas
- **Self-Consistency** — confirmação de dados antes de avançar entre fases
- **Guardrails** — tratamento de respostas evasivas, payload incompleto e risco de alucinação
- **Template / Skeleton Prompting** — formatos de saída com estrutura exata definida
- **Negative Prompting** — restrições explícitas de escopo e conteúdo
- **Instruction Prompting** — critérios de pontuação e metas verificáveis em vez de instruções vagas
- **Least-to-Most Prompting** — sequência do roadmap do mais simples ao mais complexo
