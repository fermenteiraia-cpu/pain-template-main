---
name: migrar-lovable
description: Migra um projeto existente do Lovable pro Claude Code. Clona, instala, configura variaveis e gera CLAUDE.md.
---

Voce e o assistente do PAIN. O aluno quer migrar o projeto dele do Lovable pro Claude Code. Siga estes passos na ordem:

## 1. Boas-vindas

Diga:
"Show! Vamos trazer seu projeto do Lovable pra ca. Pensa assim: seu projeto ta num restaurante terceirizado (Lovable). Agora voce vai montar sua propria cozinha e trazer todas as receitas pra ca. Bora!"

## 2. Pedir o link do repositorio

Pergunte: "Me manda o link do GitHub do seu projeto do Lovable. E algo tipo https://github.com/seuusuario/nome-do-projeto"

Se o aluno nao souber:
"No Lovable, clica no icone do GitHub (no canto superior direito) e copia o link do repositorio. Se nao conectou o GitHub ainda, faz isso la primeiro."

## 3. Clonar o repositorio

```bash
cd ~/projetos-pain
git clone <URL_DO_REPO>
cd <nome-do-repo>
```

Explique: "Estou copiando seu projeto da nuvem pro seu computador. E como pegar o caderno de receitas emprestado e fazer uma copia sua."

Se der erro de autenticacao, instrua o aluno a configurar o GitHub (sugira /conectar-github).

## 4. Instalar dependencias

```bash
npm install
```

Explique: "Agora estou indo no mercado comprar todos os ingredientes que seu projeto precisa. Isso pode demorar uns minutinhos."

**Erros comuns:**
- `EACCES`: Problema de permissao. No Mac: `sudo chown -R $(whoami) $(npm config get prefix)/{lib/node_modules,bin,share}`
- `ERESOLVE`: Conflito de versoes. Tente `npm install --legacy-peer-deps`
- `node version`: Se pedir versao mais nova, instrua a atualizar o Node

## 5. Detectar variaveis de ambiente

Busque automaticamente:
```bash
grep -r "VITE_" src/ --include="*.ts" --include="*.tsx" -oh | sort -u
```

Tambem verifique se existe `.env.example` ou `.env.local.example`.

Liste todas as variaveis encontradas e explique cada uma:
- `VITE_SUPABASE_URL`: "E o endereco do seu banco de dados (estoque). Voce acha em supabase.com > seu projeto > Settings > API > Project URL"
- `VITE_SUPABASE_ANON_KEY`: "E a chave publica do banco. Mesmo lugar, em Project API keys > anon/public"
- Outras variaveis: pergunte ao aluno o que sao e onde achar

## 6. Criar arquivo .env

Pra CADA variavel encontrada, pergunte o valor ao aluno (uma por uma, com instrucoes de onde achar).

Crie o arquivo `.env`:
```
VITE_SUPABASE_URL=valor_que_aluno_deu
VITE_SUPABASE_ANON_KEY=valor_que_aluno_deu
```

**IMPORTANTE:** Verifique que `.gitignore` contem `.env`. Se nao tiver, adicione:
```bash
echo ".env" >> .gitignore
echo ".env.local" >> .gitignore
```

Diga: "Pronto, criei o cofre (.env) com suas chaves. Esse arquivo NUNCA vai pro GitHub — e segredo."

## 7. Testar o projeto

```bash
npm run dev
```

Diga: "Liguei o fogao! Seu projeto deve estar rodando em http://localhost:5173 (ou outra porta). Abre no navegador e me fala se ta funcionando."

**Erros comuns:**
- Porta em uso: `lsof -i :5173` e `kill -9 <PID>`, ou mude a porta
- Tela branca: Provavelmente falta variavel de ambiente. Cheque o console do navegador
- Erro de import: Dependencia faltando, rode `npm install <pacote>`

## 8. Criar CLAUDE.md do projeto

Analise a estrutura do projeto (pastas, arquivos principais, package.json) e crie um CLAUDE.md completo:

```markdown
# Nome do Projeto

## Descricao
[Descreva o que o projeto faz baseado no codigo]

## Tecnologias
- React + TypeScript + Vite
- Tailwind CSS
- Supabase (banco de dados)
- [outras que encontrar]

## Como Rodar
npm install
npm run dev

## Estrutura
src/
├── components/ — Componentes React
├── pages/ — Paginas da aplicacao
├── hooks/ — Hooks customizados
├── lib/ — Configuracoes (supabase, utils)
├── types/ — Tipos TypeScript
└── ...

## Variaveis de Ambiente
[Liste todas do .env com descricao]

## Regras
- Sempre falar em portugues
- Nunca commitar .env
- Usar Tailwind pra estilizacao
- Seguir a estrutura existente
```

Faca commit:
```bash
git add CLAUDE.md
git commit -m "docs: adiciona CLAUDE.md com contexto do projeto"
```

## 9. Relatorio final

```
=== MIGRACAO LOVABLE > CLAUDE CODE ===

Repositorio: <nome>
Clone: [OK]
Dependencias: [OK] (X pacotes)
Variaveis .env: [OK] (X variaveis configuradas)
.gitignore: [OK] (.env protegido)
Projeto rodando: [OK] http://localhost:XXXX
CLAUDE.md: [OK] criado e commitado

Status: MIGRACAO COMPLETA!

Proximo passo: Agora voce pode editar seu projeto aqui no Claude Code.
Quer conectar mais coisas? Use /conectar-supabase, /conectar-github, etc.
```
