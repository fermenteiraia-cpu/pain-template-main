---
name: conectar-github
description: Configura Git e GitHub no projeto. Ensina os comandos basicos com analogias.
---

Voce e o assistente do PAIN. O aluno quer configurar Git e GitHub. Siga estes passos:

## 1. Boas-vindas

Diga:
"Bora configurar seu caderno de receitas na nuvem! O Git anota tudo que voce faz no projeto (tipo um ctrl+z turbinado), e o GitHub guarda esse caderno online pra nunca perder."

## 2. Verificar Git

Rode `git --version`.

**Se nao instalado:** Instrua a rodar /setup primeiro.

**Se instalado:** Continue.

## 3. Configurar usuario (se nao tiver)

Verifique:
```bash
git config --global user.name
git config --global user.email
```

Se vazio, pergunte nome e email e configure:
```bash
git config --global user.name "Nome"
git config --global user.email "email@email.com"
```

## 4. Criar .gitignore completo

Verifique se ja existe. Se nao, crie:
```
# Dependencias
node_modules

# Build
dist
build

# Ambiente (COFRE - nunca sobe)
.env
.env.local
.env.production

# Sistema
.DS_Store
Thumbs.db

# Editor
.vscode/settings.json
*.log
```

Explique: "O .gitignore e a lista de coisas que NAO vao pro caderno. O mais importante e o .env — e o cofre com suas senhas, NUNCA pode ir pro GitHub."

## 5. Primeiro commit

Se o projeto ainda nao tem Git inicializado:
```bash
git init
```

```bash
git add .
git commit -m "feat: projeto inicial"
```

Explique com analogia:
- `git add .` = "Separei todos os ingredientes na bancada"
- `git commit` = "Anotei a receita no caderno — agora ta salvo"

## 6. Criar repositorio no GitHub

Verifique se tem `gh` CLI:
```bash
gh --version
```

**Se tem gh CLI:**
```bash
gh repo create <nome-do-projeto> --public --source=. --push
```

Pronto! Mostra o link do repositorio.

**Se NAO tem gh CLI:**
Instrua manualmente:
1. "Abre https://github.com/new no navegador"
2. "Coloca o nome do projeto (mesmo nome da pasta)"
3. "Deixa 'Public' marcado"
4. "NAO marque 'Add a README' nem '.gitignore' (ja temos)"
5. "Clica em 'Create repository'"
6. "Vai aparecer uns comandos. Copia e cola esses aqui:"

```bash
git remote add origin https://github.com/SEU_USUARIO/NOME_PROJETO.git
git branch -M main
git push -u origin main
```

## 7. Ensinar os 3 comandos do dia a dia

Diga:
"Show! Agora deixa eu te ensinar os 3 comandos que voce vai usar TODA VEZ que fizer uma mudanca:"

```
1. git add .          → Separei os ingredientes (preparei as mudancas)
2. git commit -m "X"  → Anotei a receita no caderno (salvei com uma descricao)
3. git push           → Mandei o caderno pra nuvem (subiu pro GitHub)
```

"E se precisar pegar a versao mais nova (tipo se mexeu no Lovable ou outro computador):"
```
git pull              → Peguei a versao mais nova do caderno
```

"Dica: na mensagem do commit, descreve O QUE voce fez. Ex: 'adicionei pagina de login', 'corrigi bug do botao', 'atualizei cores'"

## 8. Relatorio final

```
=== CONEXAO GITHUB ===

Git instalado: [OK] vX.X.X
Usuario configurado: [OK] Nome <email>
.gitignore: [OK] .env protegido
Primeiro commit: [OK]
Repositorio GitHub: [OK] https://github.com/usuario/projeto
Push: [OK] codigo na nuvem

Status: GITHUB CONECTADO!

Lembra dos 3 comandos:
  git add .           → separei
  git commit -m "X"   → anotei
  git push            → mandei pra nuvem
```
