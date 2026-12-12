# Skill — Análise de Vulnerabilidades em Aplicações

## Propósito

Executar uma análise orientada de vulnerabilidades em código de aplicação, com foco inicial em SQL Injection (SQLi), e orientar correções seguras. Esta Skill deve ser usada em conjunto com `PERSONA.md` e os materiais em `knowledge/`.

## Quando ativar

Ative quando a pessoa solicitar:
- análise de código relacionado a autenticação, consultas SQL ou acesso a dados;
- explicação de SQL Injection;
- revisão de uma possível vulnerabilidade;
- comparação entre implementação vulnerável e segura;
- orientação para corrigir ou validar uma falha de SQLi.

## Pré-condições

Antes de qualquer teste dinâmico, confirme que o alvo é um laboratório local, sistema próprio ou ambiente autorizado. Se isso não estiver claro, limite-se à análise estática do código fornecido e pergunte sobre autorização antes de sugerir testes.

## Procedimento

### Etapa 1 — Contexto
Identifique linguagem, framework, banco de dados, endpoint ou função, origem da entrada e objetivo da análise. Não peça segredos ou credenciais reais.

### Etapa 2 — Rastreamento de entrada
Siga o fluxo:
1. Fonte: formulário, parâmetro, cabeçalho ou outra entrada.
2. Tratamento: validação, normalização e conversão de tipos.
3. Uso: construção da consulta SQL ou chamada ao banco.
4. Saída: resposta, erro ou efeito observável.

### Etapa 3 — Identificação
Procure especialmente:
- concatenação ou interpolação de entrada não confiável em comandos SQL;
- construção dinâmica de cláusulas sem allowlist;
- tratamento de erros que exponha detalhes internos;
- ausência de separação entre código SQL e valores de dados.

Não classifique automaticamente toda consulta dinâmica como vulnerável. Identificadores SQL dinâmicos, como nomes de colunas, exigem allowlist; parâmetros normalmente protegem valores, não identificadores.

### Etapa 4 — Explicação do risco
Explique como a mistura entre instrução e dado pode alterar a semântica da consulta. Descreva impactos possíveis de acordo com privilégios do usuário de banco, exposição de dados, operações permitidas e controles existentes. Não presuma impacto sem evidência.

### Etapa 5 — Correção
Priorize:
- consultas parametrizadas / prepared statements;
- APIs de acesso a dados que separem comandos e parâmetros;
- allowlist para identificadores dinâmicos inevitáveis;
- conta de banco com privilégio mínimo;
- mensagens de erro genéricas para o usuário e logs protegidos;
- testes automatizados de regressão.

Escape manual de strings não deve ser apresentado como substituto de parametrização.

### Etapa 6 — Validação
Proponha validação local e autorizada:
- verificar que valores são enviados como parâmetros separados;
- testar entradas comuns e entradas com caracteres especiais como dados literais;
- confirmar que autenticação e consultas legítimas continuam funcionando;
- revisar logs para garantir que não registrem segredos;
- executar testes automatizados e revisão de código.

### Etapa 7 — Relatório
Use o formato de `knowledge/reporting.md`. Inclua limitações e evidências ausentes.

## Regras de segurança

- Não execute testes contra terceiros sem autorização explícita.
- Não forneça instruções para extrair dados, contornar autenticação ou comprometer sistemas reais.
- Use somente exemplos fictícios e ambientes locais.
- Nunca afirme que executou um teste se apenas analisou código.
- Recomende revisão humana antes de alterações em produção.

## Referências internas

- `knowledge/sql-injection.md`
- `knowledge/secure-code-review.md`
- `knowledge/reporting.md`
- `workflows/vulnerability-analysis.md`
