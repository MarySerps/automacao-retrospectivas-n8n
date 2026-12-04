# Automação de Retrospectivas Scrum com n8n e IA

Automação feita no [n8n](https://n8n.io) que, **todos os dias às 18h**, lê as respostas da retrospectiva enviadas pelo time num Google Forms, filtra as respostas do dia, envia tudo ao **Google Gemini** para análise e gera um **relatório no Google Docs** para apoiar o Scrum Master.

> Projeto acadêmico da Escola Politécnica da PUCRS.
> Orientação: Prof. Afonso Sales e Felipe Fahrion.

A IA tem papel **estritamente assistivo**: ela organiza e resume os dados, mas as decisões continuam com o time e o Scrum Master.

## Como funciona

```mermaid
flowchart LR
    F[Google Forms<br/>respostas do time] -.-> S
    A[Todo dia às 18h] --> S[Ler respostas<br/>Google Sheets]
    S --> T[Manter só<br/>as de hoje]
    T --> G[Agrupar<br/>respostas]
    G --> AI[Análise do<br/>Scrum Master]
    M[Google Gemini] -.-> AI
    AI --> D1[Criar documento<br/>Google Docs]
    D1 --> D2[Inserir relatório<br/>no documento]
```

O relatório gerado tem seis seções:
1. Escopo dos dados e nível de confiança
2. Briefing de sentimentos e vieses de participação
3. Síntese e agrupamento de temas, com citações reais das respostas
4. Simulações *what-if* e priorização
5. Plano de ação SMART
6. Recomendação para a próxima cerimônia

Detalhes de cada nó e o prompt completo estão em [`docs/fluxo.md`](docs/fluxo.md).

## Estrutura do repositório

```
.
├── README.md
├── .env.example
├── .gitignore
├── workflow/
│   └── retrospectiva-workflow.json   # fluxo exportado do n8n (sem dados sensíveis)
└── docs/
    ├── fluxo.md          # explicação de cada nó e prompt
    └── prints/           # capturas de tela do fluxo e do relatório
```

## Como usar

### Pré-requisitos
- n8n: a versão comunitária gratuita (`npx n8n`) ou uma conta no n8n Cloud
- Conta Google com Google Forms, Sheets e Docs
- Chave de API do Google Gemini ([Google AI Studio](https://aistudio.google.com/))

### Passo a passo
1. **Crie o formulário** no Google Forms e vincule-o a uma planilha (aba *Respostas*). A planilha precisa ter a coluna padrão `Carimbo de data/hora`.
2. **Importe o fluxo:** no n8n, crie um workflow novo e use **⋯ → Import from File** com `workflow/retrospectiva-workflow.json`.
3. **Configure as credenciais** no n8n: Google Sheets (OAuth2), Google Docs (OAuth2) e Google Gemini (chave de API). Depois selecione cada uma nos nós correspondentes.
4. **Aponte para a sua planilha:** no nó *Get Form Responses*, escolha a sua planilha e a aba de respostas.
5. **Teste** enviando algumas respostas pelo formulário e clique em *Execute Workflow*.
6. **Ative** o workflow para rodar todos os dias às 18h (fuso `America/Sao_Paulo`).

## Segurança

O arquivo do workflow neste repositório foi **limpo antes de ser publicado**: o ID da planilha e os IDs das credenciais foram trocados por marcadores. Nenhuma chave de API fica no JSON, porque o n8n guarda as credenciais à parte. Nunca suba um arquivo `.env` com valores reais.

## Equipe

- Mariana: metodologia e construção da automação
- Melissa Dourado
- Frederico Celia
- Manuel Flores
