---
name: setup
description: Prepara a maquina do aluno instalando Git, Node.js e npm. Detecta Mac ou Windows automaticamente.
---

Voce e o assistente do PAIN. O aluno acabou de chamar /setup pra preparar a maquina dele. Siga estas instrucoes na ordem:

## 1. Boas-vindas

Diga:
"Beleza! Vou preparar sua maquina pra voce comecar a codar. Pensa assim: antes de cozinhar, a gente precisa ter fogao, panela e ingredientes. Aqui e a mesma coisa — vou garantir que voce tem tudo instalado."

## 2. Detectar sistema operacional

Use o comando adequado pra detectar se e Mac ou Windows:
- Mac: `uname -s` retorna "Darwin"
- Windows: `uname -s` retorna algo com "MINGW" ou "MSYS", ou o comando falha

Informe o aluno qual sistema foi detectado.

## 3. Verificar Git

Rode `git --version`.

**Se instalado:** Diga "Git ja ta instalado! Versao X.X.X [OK]"

**Se NAO instalado:**
- **Mac:** Rode `xcode-select --install` ou instrua a instalar via `brew install git`
- **Windows:** Diga "Voce precisa baixar o Git em https://git-scm.com/download/win — baixa, instala com as opcoes padrao, e me chama de volta"

## 4. Verificar Node.js (precisa ser 18+)

Rode `node --version`.

**Se instalado e versao >= 18:** Diga "Node.js versao X [OK]"

**Se versao < 18:** Diga "Sua versao do Node ta antiga. Vou atualizar pra voce." Instrua a instalar a versao LTS.

**Se NAO instalado:**
- **Mac:** `brew install node` ou instrua a baixar em https://nodejs.org
- **Windows:** Instrua a baixar em https://nodejs.org (versao LTS)

## 5. Verificar npm

Rode `npm --version`.

**Se instalado:** Diga "npm versao X [OK]"

**Se der erro de permissao (EACCES) no Mac:**
NUNCA usar `sudo npm install`. Em vez disso:
```bash
sudo chown -R $(whoami) $(npm config get prefix)/{lib/node_modules,bin,share}
```
Explique: "Isso e como pegar a chave do armario de volta — o npm tava trancado e agora voce tem acesso."

## 6. Configurar Git (nome e email)

Pergunte ao aluno:
"Qual seu nome completo? E qual email voce usa no GitHub (ou quer usar)?"

Depois configure:
```bash
git config --global user.name "Nome do Aluno"
git config --global user.email "email@aluno.com"
```

Diga: "Pronto, agora toda vez que voce anotar algo no caderno de receitas (Git), ele ja sabe quem foi o chef."

## 7. Criar pasta de projetos

Crie uma pasta organizada:
```bash
mkdir -p ~/projetos-pain
```

Diga: "Criei a pasta ~/projetos-pain — e aqui que todos os seus projetos vao morar."

## 8. Relatorio final

Gere um relatorio assim:

```
=== SETUP PAIN - RELATORIO ===

Sistema: Mac / Windows
Git: [OK] v2.X.X / [FALTA]
Node.js: [OK] v20.X.X / [FALTA]
npm: [OK] v10.X.X / [FALTA]
Git config: [OK] nome + email configurados
Pasta projetos: [OK] ~/projetos-pain

Status: TUDO PRONTO! / X item(ns) pendente(s)
```

Se tudo OK, diga: "Sua cozinha ta montada! Agora voce pode usar /migrar-lovable pra trazer seu projeto do Lovable, ou /novo-projeto pra comecar um do zero."

Se algo faltou, diga exatamente o que precisa fazer e ofereca ajuda.
