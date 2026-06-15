# n8n Psychosocial Risk AI

Workflow de automação para análise de risco psicossocial utilizando **n8n** + **OpenAI GPT-4**, desenvolvido como melhoria para um sistema real de avaliação de saúde ocupacional.

---

## Visão Geral

Este workflow recebe respostas de avaliações psicossociais e utiliza IA para classificar o nível de risco, gerar um resumo clínico e emitir recomendações de intervenção — de forma automatizada e padronizada.

---

## Output Real

```
Nível de Risco: Alto
Confiança: 0.9
Resumo: O funcionário relata sobrecarga constante...
Recomendação: Implementar estratégias de gestão de estresse...
```

---

## Como Funciona

1. **Trigger** — Recebe os dados da avaliação psicossocial (via webhook ou formulário)
2. **Pré-processamento** — Normaliza e estrutura as respostas do colaborador
3. **Análise com IA** — Envia para o modelo GPT-4 com prompt especializado em saúde ocupacional
4. **Classificação** — Retorna nível de risco (`Baixo` / `Médio` / `Alto`), score de confiança e justificativa
5. **Recomendação** — Gera orientações de intervenção personalizadas
6. **Notificação** — Envia resultado para o sistema ou responsável via integração

---

## Tecnologias

| Ferramenta | Uso |
|---|---|
| n8n | Orquestração do workflow |
| OpenAI GPT-4 | Análise e classificação de risco |
| Webhook | Trigger de entrada |
| HTTP Request | Integração com sistema externo |

---

## Screenshot do Workflow

<!-- adicionar screenshot do workflow -->

---

## Contexto Profissional

Desenvolvido como melhoria para o sistema real de avaliação psicossocial da **Poimenika Serviços Ltda**, em conformidade com a **NR-1 (Gerenciamento de Riscos Ocupacionais)**.

O sistema de origem é construído com:
- **React + TypeScript** — interface de aplicação dos formulários
- **Supabase** — armazenamento das respostas e histórico de avaliações

Este workflow automatiza a etapa de análise que antes era feita manualmente, reduzindo o tempo de triagem e padronizando os critérios de classificação de risco.

---

## Estrutura do Repositório

```
n8n-psychosocial-risk-ai/
├── README.md          # Este arquivo
└── workflow/          # (a adicionar) Export JSON do workflow n8n
```

---

## Próximos Passos

- [ ] Exportar e adicionar o JSON do workflow n8n
- [ ] Adicionar screenshot do fluxo visual
- [ ] Documentar o prompt utilizado com o GPT-4
- [ ] Exemplos de input/output completos
