# Estruturando Prompts

## Introdução

A qualidade das respostas geradas por Claude está diretamente relacionada à qualidade das instruções fornecidas.

Estruturar corretamente um prompt reduz ambiguidades e aumenta a previsibilidade dos resultados.

---

## Framework Básico

Uma boa solicitação normalmente contém três elementos:

### 1. Contexto

Explique quem você é e qual é o cenário.

Exemplo:

> Sou analista de infraestrutura responsável por ambientes Microsoft 365 e Azure.

---

### 2. Objetivo

Explique exatamente o que precisa.

Exemplo:

> Analise esta política de segurança e identifique possíveis melhorias.

---

### 3. Regras

Defina restrições e expectativas.

Exemplo:

> Utilize linguagem técnica, apresente recomendações priorizadas e responda em português.

---

## Estrutura Recomendada

```text
Contexto

Quem sou?
Qual problema estou resolvendo?

Objetivo

O que preciso que Claude faça?

Regras

Formato
Estilo
Idioma
Restrições
```
---

## Exemplo

```text
Sou administrador Microsoft 365 responsável por governança e segurança.

Analise o documento anexado e identifique:

- riscos operacionais
- riscos de segurança
- oportunidades de melhoria

Responda em português utilizando formato executivo.
```

---

## Melhoria Contínua

Caso a resposta não esteja adequada:

- Adicione mais contexto
- Detalhe melhor o objetivo
- Explique o que não gostou
- Solicite uma nova abordagem

---

## Conclusão

Prompts eficientes não dependem de fórmulas mágicas.

Os melhores resultados normalmente são obtidos através de contexto claro, objetivos bem definidos e refinamento contínuo das interações.