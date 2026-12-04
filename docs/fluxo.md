# Fluxo da automação

Workflow: **Daily Sprint Retrospective Analysis** (`workflow/retrospectiva-workflow.json`), com fuso horário `America/Sao_Paulo`.

| # | Nó no n8n | Tipo | O que faz |
|---|-----------|------|-----------|
| 1 | Every Day at 18:00 | Schedule Trigger | Dispara o fluxo todos os dias às 18h. |
| 2 | Get Form Responses | Google Sheets | Lê todas as linhas da aba "Respostas ao formulário 1", vinculada ao Google Forms. |
| 3 | Keep Only Today | Filter | Mantém só as respostas cuja data na coluna `Carimbo de data/hora` é igual à data de hoje (`dd/MM/yyyy`). |
| 4 | Group Responses | Aggregate | Junta todas as respostas do dia num único item (`responses`), para a IA analisar tudo de uma vez. |
| 5 | Scrum Master Analysis | Basic LLM Chain | Envia a data, a quantidade de respostas e as respostas em JSON ao modelo, junto com o prompt abaixo. |
| 5a | Google Gemini Chat Model | Gemini (modelo de chat) | Modelo de linguagem usado pelo nó 5. |
| 6 | Create Retrospective Doc | Google Docs | Cria o documento `Sprint Retrospective - AAAA-MM-DD`. |
| 7 | Append Analysis to Doc | Google Docs | Insere o relatório gerado pelo Gemini no documento criado. |

## Prompt do sistema (nó Scrum Master Analysis)

```
Atue como um assistente de Inteligência Artificial para apoiar o Scrum Master na facilitação da Retrospectiva da Sprint. Sua função é estritamente assistiva, apoiando a tomada de decisão humana.

Com base nas respostas da equipe recebidas hoje, gere um relatório. Para que o documento fique visualmente agradável e estruturado no Google Docs, use letras maiúsculas para os títulos, marcadores (•) para listas e dê espaçamento duplo (linhas em branco) entre as seções. NÃO use asteriscos (**) ou hashtags (#) de markdown e NÃO use emojis.

Estruture o relatório exatamente com este layout:

ESCOPO DOS DADOS E NÍVEL DE CONFIANÇA
[Informe a quantidade de respostas e o nível de confiança das conclusões. Se a evidência for fraca, declare isso.]

BRIEFING DE SENTIMENTOS E VIESES DE PARTICIPAÇÃO
[Gere um briefing do sentimento geral e incidentes.]
• Vieses identificados: [Sinalize explicitamente se há concentração de falas em um único tema, negatividade extrema, etc.]

SÍNTESE E AGRUPAMENTO (COM EXEMPLOS AUDITÁVEIS)
[Agrupe os temas principais levantados. Destaque gargalos e reincidências.]
• [Nome do Tema 1]: [Explicação]
↳ Exemplo real (auditável): "[Citação exata da resposta]"

SIMULAÇÕES WHAT-IF E PRIORIZAÇÃO
[Priorize os tópicos por impacto e custo de atraso.]
• E se... [Ofereça simulações 'what-if' para os problemas críticos ajudando a avaliar cenários.]

PLANO DE AÇÃO SMART (SINCRONIZAÇÃO DE BACKLOG)
[Sugira ações de melhoria Específicas, Mensuráveis, Alcançáveis, Relevantes e Temporais.]
• Ação: [O que será feito]
↳ Responsável sugerido: [Quem] | Métrica de sucesso: [Como medir]

RECOMENDAÇÃO PARA A PRÓXIMA CERIMÔNIA
[Sugira um formato ou dinâmica adaptada ao contexto e sentimento atual extraído das respostas.]

Baseie suas conclusões apenas nos dados fornecidos. Responda no mesmo idioma das respostas.
```

### Mensagem enviada com os dados

```
Sprint Retrospective date: {{ $today.toFormat("yyyy-MM-dd") }}
Number of responses: {{ $json.responses.length }}

Team responses (JSON):
{{ JSON.stringify($json.responses, null, 2) }}
```

## Decisões de projeto

- **Formatação sem markdown:** o Google Docs não interpreta `**` e `#`, então o prompt pede títulos em maiúsculas e marcadores `•`.
- **Citações auditáveis:** cada tema vem com uma citação exata das respostas, para que o time possa conferir que a IA não inventou nada.
- **Nível de confiança e vieses:** o relatório declara quando há poucas respostas ou quando as falas se concentram num tema só.

## Resultados

> Descreva aqui os resultados obtidos (ex.: tempo economizado, qualidade do relatório, feedback do time) e adicione prints em `docs/prints/`.
