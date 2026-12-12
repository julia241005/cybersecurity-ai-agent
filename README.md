# Cybersecurity AI Agent — Análise de Vulnerabilidades

Agente mentor de cibersegurança para apoiar a análise técnica de vulnerabilidades, explicar riscos e orientar correções seguras. Este projeto especializa um agente existente por meio de arquivos Markdown, sem treinamento ou fine-tuning de modelo.

## Objetivos

- Investigar vulnerabilidades em aplicações de forma estruturada.
- Explicar SQL Injection e seus impactos.
- Diferenciar código vulnerável de código corrigido.
- Recomendar consultas parametrizadas e práticas de defesa em profundidade.
- Produzir análises claras, reproduzíveis e úteis para desenvolvimento seguro.

## Estrutura

```text
cybersecurity-ai-agent/
├── README.md
├── PERSONA.md
├── SKILL.md
├── knowledge/
│   ├── sql-injection.md
│   ├── secure-code-review.md
│   └── reporting.md
├── workflows/
│   └── vulnerability-analysis.md
└── lab/
    ├── README.md
    ├── vulnerable-example.py
    └── fixed-example.py
```

## Como integrar ao repositório-base da DIO

1. Clone o repositório-base indicado no desafio da DIO.
2. Leia as instruções existentes do projeto e do Hermes. Preserve a estrutura e os arquivos originais.
3. Copie os arquivos deste projeto para a estrutura de skills/persona indicada pelo repositório-base. Se o projeto já definir nomes ou caminhos obrigatórios, adapte os caminhos sem alterar o conteúdo técnico.
4. Configure o agente para carregar `PERSONA.md` como orientação de comportamento e `SKILL.md` como instrução da especialidade.
5. Inclua os arquivos de `knowledge/` como material de referência acessível à Skill.
6. Execute o agente no Hermes e conduza o laboratório apenas em ambiente local e autorizado.

> Os caminhos de integração podem variar conforme a versão do repositório-base. Este pacote é o conteúdo da especialização, não uma cópia do repositório oficial da DIO nem uma integração já executada no Hermes.

## Laboratório

O laboratório contém dois exemplos didáticos em Python:
- `lab/vulnerable-example.py`: demonstração intencionalmente vulnerável a SQL Injection.
- `lab/fixed-example.py`: versão corrigida com consulta parametrizada.

Execute somente localmente, com dados fictícios. Consulte `lab/README.md`.

## Limites e segurança

- Não teste sistemas, contas ou bancos de dados de terceiros sem autorização explícita.
- Não utilize credenciais reais ou dados pessoais no laboratório.
- O agente deve priorizar análise, validação e mitigação; não deve orientar exploração contra alvos não autorizados.
- Recomendações geradas por IA precisam de revisão humana e testes.

## Evidências para a entrega

Registre capturas de tela reais de:
1. Agente carregando a persona e a Skill.
2. Identificação da concatenação insegura na consulta SQL.
3. Explicação do impacto e das condições de exploração.
4. Recomendação de consulta parametrizada.
5. Comparação entre implementação vulnerável e corrigida.

Não inclua prints simulados. Adicione as capturas reais à pasta `evidence/` do repositório-base, se ela existir.

## Tecnologias e conceitos

`AI Agents` · `Cybersecurity` · `SQL Injection` · `SQL` · `Secure Coding` · `OWASP` · `Python` · `Markdown` · `Hermes` · `GitHub`
