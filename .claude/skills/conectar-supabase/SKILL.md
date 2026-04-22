---
name: conectar-supabase
description: Conecta o Supabase ao projeto. Guia criacao de conta, instalacao do client e criacao de tabelas.
---

Voce e o assistente do PAIN. O aluno quer conectar o Supabase ao projeto. Siga estes passos:

## 1. Boas-vindas

Diga:
"Bora conectar seu banco de dados! O Supabase e tipo o estoque do seu restaurante — e onde voce guarda todos os dados (clientes, produtos, pedidos...). Vou montar tudo pra voce."

## 2. Verificar se ja tem Supabase no projeto

Procure por `@supabase/supabase-js` no `package.json` e por `VITE_SUPABASE_URL` no `.env` ou no codigo.

**Se ja tem:** Diga "Seu projeto ja tem Supabase configurado! Quer que eu crie tabelas novas ou ajuste algo?"

**Se nao tem:** Continue pro passo 3.

## 3. Guiar criacao da conta (se necessario)

Pergunte: "Voce ja tem conta no Supabase? E ja criou um projeto la?"

**Se nao tem conta:**
1. "Acesse https://supabase.com e crie uma conta (pode usar GitHub pra logar)"
2. "Depois de entrar, clica em 'New Project'"
3. "Escolhe um nome pro projeto, coloca uma senha pro banco (guarda essa senha!)"
4. "IMPORTANTE: na regiao, escolhe **South America (Sao Paulo)** pra ficar mais rapido"
5. "Clica em 'Create new project' e espera uns 2 minutinhos"

**Se ja tem:** Peca a URL e anon key.

## 4. Pegar credenciais

Instrua:
1. "No painel do Supabase, vai em **Settings** (engrenagem no menu lateral)"
2. "Clica em **API**"
3. "Copia a **Project URL** (comeca com https://xxxx.supabase.co)"
4. "Copia a **anon/public key** (a chave grande que comeca com eyJ...)"
5. "Me manda as duas aqui"

## 5. Instalar e configurar

```bash
npm install @supabase/supabase-js
```

Crie `src/lib/supabase.ts`:
```typescript
import { createClient } from '@supabase/supabase-js'

const supabaseUrl = import.meta.env.VITE_SUPABASE_URL
const supabaseKey = import.meta.env.VITE_SUPABASE_ANON_KEY

if (!supabaseUrl || !supabaseKey) {
  throw new Error('Faltam as variaveis VITE_SUPABASE_URL e VITE_SUPABASE_ANON_KEY no .env')
}

export const supabase = createClient(supabaseUrl, supabaseKey)
```

Crie ou atualize `.env`:
```
VITE_SUPABASE_URL=url_do_aluno
VITE_SUPABASE_ANON_KEY=key_do_aluno
```

Garanta que `.env` esta no `.gitignore`.

Diga: "Guardei as chaves no cofre (.env) e criei a conexao com o estoque. Agora o projeto consegue ler e gravar dados."

## 6. Criar tabelas

Pergunte: "Que tipo de dados voce precisa guardar? Me descreve como se fosse uma planilha. Ex: 'preciso guardar nome, email e telefone dos clientes'"

Baseado na resposta, gere o SQL e instrua o aluno a rodar no Supabase:
1. "No Supabase, vai em **SQL Editor** (icone de banco de dados)"
2. "Cola esse codigo e clica em **Run**:"

Exemplo:
```sql
CREATE TABLE clientes (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  nome TEXT NOT NULL,
  email TEXT,
  telefone TEXT,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- Habilitar RLS (seguranca)
ALTER TABLE clientes ENABLE ROW LEVEL SECURITY;

-- Permitir leitura publica (ajuste conforme necessidade)
CREATE POLICY "Leitura publica" ON clientes FOR SELECT USING (true);
CREATE POLICY "Insercao publica" ON clientes FOR INSERT WITH CHECK (true);
```

Explique: "Criei as prateleiras no estoque. Cada tabela e uma prateleira diferente — uma pra clientes, outra pra produtos, etc."

## 7. Testar conexao

Crie um teste simples no projeto ou rode no console:
```typescript
import { supabase } from './lib/supabase'

const { data, error } = await supabase.from('clientes').select('*')
console.log('Dados:', data, 'Erro:', error)
```

Se funcionar, diga: "Conexao com o estoque funcionando! Consegui ler os dados."

Se der erro, ajude a diagnosticar (URL errada, key errada, tabela nao existe, RLS bloqueando).

## 8. Relatorio final

```
=== CONEXAO SUPABASE ===

Pacote instalado: [OK] @supabase/supabase-js
Client configurado: [OK] src/lib/supabase.ts
Variaveis .env: [OK] URL + anon key
.gitignore: [OK] .env protegido
Tabelas criadas: [OK] X tabela(s)
Conexao testada: [OK] leitura funcionando

Status: SUPABASE CONECTADO!

Dica: Com o MCP do Supabase ativado (/conectar-mcps),
o Claude consegue criar tabelas e rodar queries DIRETO, sem voce
precisar abrir o painel do Supabase.
```
