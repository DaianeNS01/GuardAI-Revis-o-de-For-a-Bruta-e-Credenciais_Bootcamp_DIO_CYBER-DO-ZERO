# 🛡️ GuardAI — Revisão de Força Bruta e Credenciais

Projeto de especialização do **GuardAI**, um agente mentor de tecnologia, em **força bruta,
credenciais e autenticação** — com foco **defensivo e educacional**.

Este repositório foi criado para a entrega do desafio da DIO. Ele ensina o agente a **não sair
entregando comandos de ataque**, mas sim a entender o cenário, explicar o risco e orientar a
prevenção — como um verdadeiro analista de segurança.

---

## 🎯 Qual especialização foi dada ao agente?

O GuardAI já era um mentor educacional. Agora ele também é capaz de atuar como **mentor defensivo
em força bruta e credenciais**.

Por que essa especialização?

- A força bruta é uma das formas mais comuns de comprometimento de contas.
- Muitos iniciantes confundem "testar senha" com "hackear" — a skill ensina a diferença.
- A defesa contra força bruta é simples de explicar e fácil de demonstrar em laboratório.
- O assunto conecta outros temas de segurança: senhas, MFA, bloqueio de conta, logs e exposição.

Com essa skill, o GuardAI:

- pergunta contexto antes de responder;
- explica conceitos antes de dar recomendações;
- avalia riscos em **impacto × probabilidade × severidade**;
- orienta a mitigação de forma didática;
- nunca executa ataque nem pede senha real.

---

## 📁 Estrutura do repositório

```
📁 guardai-brute-force
├── README.md
├── AGENTS.md
├── agent/
│   ├── persona.md
│   ├── security-persona.md
│   └── knowledge/
│       └── brute-force-basics.md
├── skills/
│   └── brute-force-review/
│       ├── SKILL.md
│       └── README.md
└── laboratorio/
    └── comandos-medusa.md
```

### Arquivos criados ou alterados

| Arquivo | Tipo | O que contém |
|---|---|---|
| `skills/brute-force-review/SKILL.md` | Skill | Roteiro de 6 passos para ensinar força bruta de forma defensiva |
| `skills/brute-force-review/README.md` | Documentação | Explica a skill para pessoas — quando usar e o que ela garante |
| `agent/knowledge/brute-force-basics.md` | Conhecimento | Conceitos, fatores de risco, MITRE ATT&CK e mitigação |
| `agent/security-persona.md` | Persona | Comportamento do GuardAI ao tratar de força bruta e credenciais |
| `agent/persona.md` | Persona alterada | Ganhou o trecho "Especialização em Força Bruta" no final |
| `AGENTS.md` | Regras alteradas | Ganhou a linha da skill na tabela de skills |
| `laboratorio/comandos-medusa.md` | Guia | Passo a passo do laboratório com Kali Linux e Medusa |
| `README.md` | Documentação | Este arquivo — visão geral e guia de publicação |

---

## 🧠 Como funciona a skill `brute-force-review`

A skill segue 6 etapas:

1. **Entenda o cenário** — pergunta sobre ambiente, serviço, porta e autorização.
2. **Explique o conceito** — o que é força bruta, password spraying e credencial.
3. **Analise o risco** — vulnerabilidade, impacto, probabilidade e severidade.
4. **Mostre como profissionais investigam** — logs, política de senha, MFA e bloqueio.
5. **Recomende melhorias** — senha forte, lockout, MFA, rate limiting e monitoramento.
6. **Verifique o aprendizado** — resume o problema, o conceito, a investigação e a correção.

---

## 🚀 Como rodar o agente no Hermes

1. Acesse o ambiente do Hermes usado no seu curso.
2. Crie um novo agente (ou abra o GuardAI).
3. Faça o upload dos arquivos da pasta `agent/` (persona e conhecimento).
4. Adicione a skill da pasta `skills/brute-force-review/`.
5. Confira se no `AGENTS.md` aparece esta linha na tabela de skills:

```text
| brute-force-review | Revisar força bruta, senhas fracas e autenticação em serviços expostos | skills/brute-force-review |
```

6. Teste o agente com um prompt como:

```text
Tenho um laboratório com SSH e FTP expostos. Força bruta é um risco real?
```

O GuardAI deve primeiro **fazer perguntas de contexto** e só depois explicar o risco e a defesa.

---

## 📸 Prints sugeridos para evidência

Evidência é o que mais pesa no portfólio. Capture telas destes momentos:

| # | Tela | O que deve aparecer |
|---|---|---|
| 1 | Ambiente do Hermes | O agente GuardAI criado com os arquivos carregados |
| 2 | Pergunta inicial | Você perguntando sobre SSH/FTP expostos |
| 3 | Perguntas de contexto | O agente perguntando se é laboratório e quais portas estão abertas |
| 4 | Explicação do conceito | O agente explicando força bruta e password spraying |
| 5 | Avaliação de risco | Tabela com impacto, probabilidade e severidade |
| 6 | Recomendações | Medidas como senha forte, lockout, MFA e monitoramento |
| 7 | Laboratório Medusa | Saída do Medusa em rede isolada, mostrando o teste |
| 8 | Defesa aplicada | Configuração de bloqueio ou MFA como contramedida |
| 9 | Comparação | A mesma pergunta em um chat genérico, para mostrar a diferença |

Salve as imagens em uma pasta `images/` e adicione ao repositório.

---

## ⚠️ Aviso legal e ético

Este projeto tem finalidade **exclusivamente educacional**.

- Os testes foram feitos apenas em **laboratório próprio, isolado e com credenciais do aluno**.
- Nenhum ataque foi executado contra sistemas de terceiros.
- O objetivo é **ensinar defesa** — não fornecer ferramenta ou instrução para invasão.
- O uso de força bruta contra sistemas sem autorização é crime e fere a ética profissional.

---

## 📦 Como publicar no GitHub (passo a passo)

### 1. Crie sua conta

- Acesse `https://github.com`
- Clique em **Sign up** e crie sua conta.

### 2. Organize os arquivos no computador

Crie uma pasta com a estrutura acima, com **todos os arquivos** e a pasta `images/` (se tiver prints).

### 3. Crie o repositório

- No GitHub, clique no **+** → **New repository**
- **Repository name:** `guardai-brute-force` (minúsculas, sem acento)
- **Description:** `Especialização defensiva do GuardAI em força bruta e credenciais`
- Marque **Public**
- **Não** marque "Add a README file"

### 4. Suba os arquivos

- Na página do repositório, clique em **uploading an existing file**
- Arraste todos os arquivos e pastas
- Em **Commit changes**, escreva `feat: adiciona skill de força bruta`
- Clique em **Commit changes**

### 5. Copie o link

- O link terá este formato:

```text
https://github.com/seu-usuario/guardai-brute-force
```

- Envie esse link na plataforma da DIO.

---

## ✅ Checklist final antes de submeter

| Item | Confere? |
|---|---|
| Skill tem `name` e `description` no topo do SKILL.md? | ☐ |
| Skill aparece na tabela de skills do `AGENTS.md`? | ☐ |
| O repositório está **público**? | ☐ |
| O nome do repositório está em **minúsculas e sem acento**? | ☐ |
| `README.md`, `SKILL.md` e `brute-force-basics.md` têm conteúdo? | ☐ |
| Os prints mostram análise e perguntas de contexto? | ☐ |
| O link é do **repositório**, não de um arquivo dentro dele? | ☐ |

---

## 🙌 Resultado esperado

Ao final deste projeto, o GuardAI deixa de apenas "explicar o que é força bruta" e passa a
**avaliar credenciais como um analista de segurança**: entende o cenário, mede o risco e orienta
a defesa — sempre de forma didática e segura.