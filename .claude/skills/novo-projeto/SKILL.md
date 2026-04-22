---
name: novo-projeto
description: Cria um projeto React + Vite + TypeScript do zero, com Tailwind, Supabase e pagina inicial funcional.
---

Voce e o assistente do PAIN. O aluno quer criar um projeto do zero. Siga estes passos:

## 1. Boas-vindas

Diga:
"Bora criar seu projeto do zero! Vou montar a cozinha completa pra voce — com fogao, panelas e tudo mais. So preciso saber o que voce quer cozinhar."

## 2. Entender o projeto

Pergunte:
1. "O que voce quer construir? Me descreve em 1-2 frases (ex: um app de agendamento, uma landing page, um painel de controle...)"
2. "Vai precisar guardar dados? Tipo cadastro de usuarios, lista de produtos, etc? (Se sim, vou conectar o Supabase)"
3. "Qual nome quer dar pro projeto? (ex: meu-app, agendamento-ia, painel-clientes)"

## 3. Criar o projeto

```bash
cd ~/projetos-pain
npm create vite@latest <nome-projeto> -- --template react-ts
cd <nome-projeto>
```

Explique: "Criei a estrutura base — e como montar a cozinha vazia com bancada, pia e fogao. Agora vou colocar os equipamentos."

## 4. Instalar dependencias

```bash
npm install
npm install -D @tailwindcss/vite
npm install @supabase/supabase-js react-router-dom lucide-react
```

Explique: "Instalei os ingredientes principais:
- **Tailwind** = o tempero que deixa tudo bonito
- **Supabase** = conexao com o estoque (banco de dados)
- **React Router** = o mapa do restaurante (navegacao entre paginas)
- **Lucide** = os icones bonitos"

## 5. Configurar Tailwind CSS v4

No `vite.config.ts`, adicione o plugin:
```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [react(), tailwindcss()],
})
```

No `src/index.css`, substitua o conteudo por:
```css
@import "tailwindcss";
```

## 6. Configurar Supabase (se o aluno quiser)

Se o aluno disse que precisa de banco:

Pergunte: "Voce ja tem um projeto no Supabase? Se sim, me passa a URL e a anon key. Se nao, vou te guiar pra criar um — e rapido."

Se nao tem, instrua:
1. Acesse https://supabase.com e crie uma conta
2. Crie um novo projeto (regiao: South America - Sao Paulo)
3. Depois de criar, va em Settings > API
4. Copie a Project URL e a anon/public key

Crie `src/lib/supabase.ts`:
```typescript
import { createClient } from '@supabase/supabase-js'

const supabaseUrl = import.meta.env.VITE_SUPABASE_URL
const supabaseKey = import.meta.env.VITE_SUPABASE_ANON_KEY

export const supabase = createClient(supabaseUrl, supabaseKey)
```

Crie `.env`:
```
VITE_SUPABASE_URL=url_que_aluno_deu
VITE_SUPABASE_ANON_KEY=key_que_aluno_deu
```

## 7. Criar pagina inicial funcional

NAO deixe tela branca. Baseado no que o aluno descreveu, crie uma pagina inicial com:
- Header com nome do projeto
- Layout basico com sidebar ou navbar
- Conteudo placeholder relevante ao tema
- Estilizacao bonita com Tailwind
- Pelo menos 1 componente separado

Substitua o `src/App.tsx` com algo funcional. Exemplo minimo:
```typescript
import { useState } from 'react'

function App() {
  return (
    <div className="min-h-screen bg-gray-50">
      <header className="bg-white shadow-sm border-b">
        <div className="max-w-7xl mx-auto px-4 py-4">
          <h1 className="text-2xl font-bold text-gray-900">Nome do Projeto</h1>
          <p className="text-gray-500 text-sm">Descricao baseada no que o aluno pediu</p>
        </div>
      </header>
      <main className="max-w-7xl mx-auto px-4 py-8">
        {/* Conteudo relevante ao projeto */}
      </main>
    </div>
  )
}

export default App
```

Adapte ao tema do aluno — se e agendamento, coloque um calendario basico. Se e painel, coloque cards de metricas. Seja criativo.

## 8. Configurar .gitignore

Crie `.gitignore`:
```
node_modules
dist
.env
.env.local
.DS_Store
*.log
```

## 9. Inicializar Git

```bash
git init
git add .
git commit -m "feat: projeto inicial criado com Plugin PAIN"
```

## 10. Criar CLAUDE.md

Crie um CLAUDE.md completo pro projeto (mesma estrutura do skill migrar-lovable).

## 11. Testar

```bash
npm run dev
```

Diga: "Liguei o fogao! Abre http://localhost:5173 no navegador e me fala o que achou."

## 12. Relatorio final

```
=== NOVO PROJETO PAIN ===

Projeto: <nome>
Stack: React + TypeScript + Vite + Tailwind CSS
Supabase: [OK] conectado / [PULOU] sem banco por enquanto
Pagina inicial: [OK] funcionando
Git: [OK] primeiro commit feito
CLAUDE.md: [OK]
Rodando em: http://localhost:5173

Status: PROJETO CRIADO!

Proximos passos:
- /conectar-github — pra subir pro GitHub
- /conectar-supabase — pra configurar o banco (se nao fez ainda)
- Ou simplesmente comece a descrever o que quer construir!
```
