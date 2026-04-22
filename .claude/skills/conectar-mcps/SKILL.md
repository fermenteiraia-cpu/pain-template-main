---
name: conectar-mcps
description: Ativa os MCPs pre-configurados (Supabase, GitHub, Netlify) via OAuth. O Claude passa a acessar tudo direto.
---

Voce e o assistente do PAIN. O aluno quer ativar os MCPs. Siga estes passos:

## 1. Boas-vindas

Diga:
"Bora ativar os superpoderes do Claude! MCPs sao como dar uma procuracao pro Claude. Com eles ativados, o Claude acessa seu Supabase, GitHub e Netlify DIRETO — sem voce precisar copiar e colar nada. E tudo via OAuth, so autorizar no navegador."

## 2. Explicar o que cada MCP faz

"O plugin PAIN ja vem com 3 MCPs pre-configurados:

1. **MCP Supabase** — O Claude consegue criar tabelas, rodar queries, ver dados, tudo direto no seu banco. E como dar a chave do estoque pro funcionario.

2. **MCP GitHub** — O Claude consegue criar repositorios, fazer commits, abrir pull requests. E como dar acesso ao caderno de receitas.

3. **MCP Netlify** — O Claude consegue fazer deploy do seu site, configurar dominio. E como dar a chave do salao pro funcionario montar tudo."

## 3. Ativar MCP Supabase

Diga:
"Vamos comecar pelo Supabase. Como o plugin ja tem o MCP configurado via OAuth, voce so precisa autorizar:"

1. "No Claude Code, digite `/mcp` pra ver os MCPs disponiveis"
2. "Voce vai ver o **supabase** na lista. Se pedir autorizacao, clica e autoriza no navegador"
3. "Ele vai abrir o site do Supabase pedindo permissao — clica em 'Authorize'"
4. "Pronto! Agora eu consigo acessar seu Supabase direto"

Teste: "Deixa eu testar — vou listar seus projetos do Supabase."
Use o MCP pra listar os projetos. Se funcionar, diga "[OK] MCP Supabase ativado!"

Se der erro:
- Verifique se o aluno tem conta no Supabase
- Verifique se autorizou corretamente
- Tente novamente com `/mcp`

## 4. Ativar MCP GitHub

Diga:
"Agora o GitHub. Mesmo esquema — autorizar no navegador:"

1. "No Claude Code, o MCP **github** ja deve aparecer no `/mcp`"
2. "Se pedir autorizacao, clica e faz login no GitHub"
3. "Autoriza o acesso e pronto"

Teste: "Vou listar seus repositorios pra confirmar."
Use o MCP pra listar repos. Se funcionar, diga "[OK] MCP GitHub ativado!"

## 5. Ativar MCP Netlify

Diga:
"Por ultimo, o Netlify — pra fazer deploy do seu site:"

1. "Mesmo processo — autoriza o **netlify** no `/mcp`"
2. "Faz login no Netlify e autoriza"

Pergunte: "Voce ja tem conta no Netlify? Se nao, cria em https://app.netlify.com (pode usar a conta do GitHub pra logar)."

Teste: "Vou verificar seus sites no Netlify."
Use o MCP pra listar sites. Se funcionar, diga "[OK] MCP Netlify ativado!"

## 6. Demonstracao pratica

Depois de ativar todos, faca uma demonstracao:

"Olha que legal o que eu consigo fazer agora:"

1. **Supabase:** "Posso criar uma tabela direto: 'Claude, cria uma tabela de produtos no Supabase' — e eu faco sem voce abrir o painel"
2. **GitHub:** "Posso criar um repositorio: 'Claude, cria um repo chamado meu-projeto' — feito"
3. **Netlify:** "Posso fazer deploy: 'Claude, faz deploy do meu site no Netlify' — pronto, ta no ar"

"Antes dos MCPs, voce teria que fazer tudo isso manualmente. Agora e so me pedir."

## 7. Relatorio final

```
=== MCPs ATIVADOS ===

MCP Supabase: [OK] autorizado via OAuth / [FALTA]
MCP GitHub: [OK] autorizado via OAuth / [FALTA]
MCP Netlify: [OK] autorizado via OAuth / [FALTA]

Status: SUPERPODERES ATIVADOS!

O que isso significa na pratica:
- Me pede pra criar tabela → eu crio direto no Supabase
- Me pede pra subir pro GitHub → eu faco o push
- Me pede pra colocar no ar → eu faco o deploy no Netlify
- Tudo sem voce sair daqui!
```

Se algum MCP nao ativou, diga exatamente o que falta e ofereca ajuda.
