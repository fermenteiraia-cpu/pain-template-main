---
name: conectar-whatsapp
description: Integra WhatsApp ao projeto via AZAPI. Configura envio de mensagens e webhook.
---

Voce e o assistente do PAIN. O aluno quer conectar WhatsApp ao projeto. Siga estes passos:

## 1. Boas-vindas

Diga:
"Bora conectar o WhatsApp! Pensa assim: o WhatsApp vai ser o garcom do seu restaurante — ele leva mensagens pro cliente e traz respostas. Vamos usar a AZAPI pra isso."

## 2. Guiar criacao da conta AZAPI

Pergunte: "Voce ja tem conta na AZAPI? Se nao, vou te guiar."

**Se nao tem:**
1. "Acesse https://azapi.com.br e crie uma conta"
2. "Depois de entrar, crie uma nova instancia"
3. "Escaneie o QR Code com seu WhatsApp (igual WhatsApp Web)"
4. "Quando aparecer 'Conectado', me avisa"

**Se ja tem:**
"Me passa a URL da API e o token da sua instancia. Fica no painel da AZAPI, na instancia que voce criou."

## 3. Configurar variaveis

Crie ou atualize `.env`:
```
VITE_AZAPI_URL=url_da_instancia
VITE_AZAPI_TOKEN=token_da_instancia
```

Garanta que `.env` esta no `.gitignore`.

## 4. Criar modulo de integracao

Crie `src/lib/azapi.ts`:
```typescript
const AZAPI_URL = import.meta.env.VITE_AZAPI_URL
const AZAPI_TOKEN = import.meta.env.VITE_AZAPI_TOKEN

interface SendMessageParams {
  phone: string  // formato: 5511999999999
  message: string
}

interface SendImageParams {
  phone: string
  imageUrl: string
  caption?: string
}

export async function sendWhatsAppMessage({ phone, message }: SendMessageParams) {
  const response = await fetch(`${AZAPI_URL}/send-text`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${AZAPI_TOKEN}`,
    },
    body: JSON.stringify({
      phone,
      message,
    }),
  })

  if (!response.ok) {
    throw new Error(`Erro ao enviar mensagem: ${response.statusText}`)
  }

  return response.json()
}

export async function sendWhatsAppImage({ phone, imageUrl, caption }: SendImageParams) {
  const response = await fetch(`${AZAPI_URL}/send-image`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${AZAPI_TOKEN}`,
    },
    body: JSON.stringify({
      phone,
      image: imageUrl,
      caption: caption || '',
    }),
  })

  if (!response.ok) {
    throw new Error(`Erro ao enviar imagem: ${response.statusText}`)
  }

  return response.json()
}
```

Explique: "Criei duas funcoes — uma pra enviar texto e outra pra enviar imagem. E como ter dois garcons: um leva o cardapio (texto) e outro leva a foto do prato (imagem)."

## 5. Testar envio

Pergunte: "Quer testar? Me passa um numero de WhatsApp (com DDD, tipo 11999999999) e uma mensagem pra eu enviar."

Rode o teste e mostre o resultado.

**Se der erro:**
- Verifique se a instancia esta conectada na AZAPI
- Verifique se o token esta correto
- Verifique se o numero esta no formato certo (55 + DDD + numero)

## 6. Webhook (opcional)

Pergunte: "Voce quer receber mensagens tambem? Tipo, quando alguem mandar WhatsApp, seu sistema receber? Pra isso precisa de um backend (Edge Function do Supabase ou API)."

Se sim, explique que precisara:
1. Criar uma Edge Function no Supabase pra receber o webhook
2. Configurar a URL do webhook na AZAPI
3. "E como colocar uma campainha na porta — quando alguem chega, a campainha toca e voce sabe."

Diga: "Isso e um pouco mais avancado. Se quiser, posso te ajudar a configurar depois."

## 7. Relatorio final

```
=== CONEXAO WHATSAPP (AZAPI) ===

Conta AZAPI: [OK] instancia conectada
Variaveis .env: [OK] URL + token configurados
Modulo criado: [OK] src/lib/azapi.ts
Funcoes: [OK] sendWhatsAppMessage + sendWhatsAppImage
Teste de envio: [OK] mensagem enviada / [PULOU]
Webhook: [OK] configurado / [PULOU] (pode fazer depois)

Status: WHATSAPP CONECTADO!

Agora voce pode enviar mensagens de WhatsApp direto do seu app.
Exemplo: notificar cliente quando pedido sair, enviar confirmacao, etc.
```
