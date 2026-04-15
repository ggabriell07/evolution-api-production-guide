# evolution-api-production-guide

Guia completo de deploy e operação da Evolution API v2 em produção — VPS Ubuntu com Easypanel, configuração de instância WhatsApp, troubleshooting e manutenção.

Documentação escrita a partir de uso real em produção. Cobre os problemas que a documentação oficial não cobre.

**Versão de referência:** Evolution API v2.3.7

---

## Stack de referência

```
VPS Ubuntu 22.04 (Hostinger)
Easypanel (gerenciamento de containers)
Docker (via Easypanel)
Evolution API v2.3.7
```

---

## 1. Deploy via Easypanel

### Criar o app

1. No Easypanel, crie um novo **App** do tipo **Docker Image**
2. Image: `atendai/evolution-api:v2.3.7`
3. Nome sugerido: `evolution-api`

### Variáveis de ambiente obrigatórias

```env
# Autenticação
AUTHENTICATION_TYPE=apikey
AUTHENTICATION_API_KEY=SUA_CHAVE_AQUI
AUTHENTICATION_EXPOSE_IN_FETCH_INSTANCES=true

# Servidor
SERVER_TYPE=http
SERVER_PORT=8080
SERVER_URL=https://seu-dominio.com

# CORS
CORS_ORIGIN=*
CORS_METHODS=GET,POST,PUT,DELETE
CORS_CREDENTIALS=true

# Armazenamento de instâncias
STORE_MESSAGES=true
STORE_MESSAGE_UP=true
STORE_CONTACTS=true
STORE_CHATS=true

# Banco de dados (opcional — SQLite por padrão)
DATABASE_ENABLED=false

# Redis (opcional — melhora performance em multi-instância)
REDIS_ENABLED=false

# Webhook global (opcional)
WEBHOOK_GLOBAL_ENABLED=false
WEBHOOK_GLOBAL_URL=
WEBHOOK_GLOBAL_WEBHOOK_BY_EVENTS=false

# Logs
LOG_LEVEL=ERROR,WARN,DEBUG,INFO,LOG,VERBOSE,DARK,WEBHOOKS
LOG_COLOR=true
LOG_BAILEYS=error
```

### Porta e domínio

No Easypanel, configure:
- **Port:** 8080
- **Domain:** seu subdomínio (ex: `evolution.seudominio.com.br`)
- **HTTPS:** ativado (Easypanel provisiona SSL automaticamente via Let's Encrypt)

### Volume persistente

Configure um volume para não perder as instâncias ao reiniciar o container:

```
/evolution/instances  →  /home/evolution/instances
```

Sem isso, toda vez que o container reiniciar você perde o QR code e precisa reconectar.

---

## 2. Criar e conectar uma instância

### Criar instância via API

```bash
curl -X POST "https://evolution.seudominio.com.br/instance/create" \
  -H "apikey: SUA_CHAVE_AQUI" \
  -H "Content-Type: application/json" \
  -d '{
    "instanceName": "meu-bot",
    "qrcode": true,
    "integration": "WHATSAPP-BAILEYS"
  }'
```

Resposta esperada:
```json
{
  "instance": {
    "instanceName": "meu-bot",
    "status": "created"
  },
  "hash": {
    "apikey": "CHAVE_DA_INSTANCIA"
  },
  "qrcode": {
    "code": "...",
    "base64": "data:image/png;base64,..."
  }
}
```

### Escanear o QR code

Abra a imagem base64 no browser ou use um visualizador:

```javascript
// Cole no console do browser para visualizar
const img = document.createElement('img');
img.src = 'data:image/png;base64,COLE_AQUI';
document.body.appendChild(img);
```

Escaneie com o WhatsApp em **Dispositivos conectados → Conectar dispositivo**.

### Verificar status da conexão

```bash
curl "https://evolution.seudominio.com.br/instance/connectionState/meu-bot" \
  -H "apikey: SUA_CHAVE_AQUI"
```

Resposta quando conectado:
```json
{
  "instance": {
    "instanceName": "meu-bot",
    "state": "open"
  }
}
```

Estados possíveis: `open` (conectado) · `close` (desconectado) · `connecting` (aguardando QR)

---

## 3. Configurar webhook

O webhook recebe todas as mensagens e eventos da instância em tempo real.

```bash
curl -X POST "https://evolution.seudominio.com.br/webhook/set/meu-bot" \
  -H "apikey: SUA_CHAVE_AQUI" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://seu-n8n.com/webhook/whatsapp",
    "webhook_by_events": false,
    "webhook_base64": false,
    "events": [
      "MESSAGES_UPSERT",
      "CONNECTION_UPDATE"
    ]
  }'
```

### Eventos relevantes

| Evento | Quando dispara |
|---|---|
| `MESSAGES_UPSERT` | Nova mensagem recebida |
| `MESSAGES_UPDATE` | Mensagem lida, entregue ou deletada |
| `CONNECTION_UPDATE` | Mudança no estado da conexão |
| `QRCODE_UPDATED` | Novo QR code gerado |
| `CONTACTS_UPSERT` | Novo contato |

Para bots, `MESSAGES_UPSERT` é o único evento necessário na maioria dos casos.

### Estrutura do payload no webhook

```json
{
  "event": "MESSAGES_UPSERT",
  "instance": "meu-bot",
  "data": {
    "key": {
      "remoteJid": "5548999999999@s.whatsapp.net",
      "fromMe": false,
      "id": "ABCDEF123456"
    },
    "pushName": "Nome do Contato",
    "message": {
      "conversation": "texto da mensagem"
    },
    "messageType": "conversation",
    "messageTimestamp": 1700000000,
    "instanceId": "...",
    "source": "android"
  }
}
```

### Filtros obrigatórios no n8n

Antes de processar, sempre filtre:

```javascript
const data = $input.first().json.data;

// Ignora mensagens enviadas pelo próprio bot
if (data.key?.fromMe === true) return [];

// Ignora grupos (remoteJid de grupos termina em @g.us)
if (data.key?.remoteJid?.endsWith('@g.us')) return [];

// Ignora eventos que não são mensagens novas
if ($input.first().json.event !== 'MESSAGES_UPSERT') return [];

return [$input.first()];
```

---

## 4. Enviar mensagens

### Texto simples

```bash
curl -X POST "https://evolution.seudominio.com.br/message/sendText/meu-bot" \
  -H "apikey: SUA_CHAVE_AQUI" \
  -H "Content-Type: application/json" \
  -d '{
    "number": "5548999999999",
    "text": "Olá! Mensagem do bot."
  }'
```

### No n8n — nó HTTP Request

```
Method: POST
URL: https://evolution.seudominio.com.br/message/sendText/meu-bot
Headers:
  apikey: SUA_CHAVE_AQUI
  Content-Type: application/json
Body:
  {
    "number": "{{ $json.phone }}",
    "text": "{{ $json.reply }}"
  }
```

### Extrair o número do remoteJid

O `remoteJid` vem no formato `5548999999999@s.whatsapp.net`. Para usar no envio:

```javascript
const remoteJid = data.key.remoteJid;
const phone = remoteJid.replace('@s.whatsapp.net', '').replace('@g.us', '');
```

---

## 5. Tipos de mensagem e como extrair o texto

Cada tipo de mensagem tem uma estrutura diferente no payload:

```javascript
const msg = data.message;

// Texto normal
const textFromConversation = msg?.conversation;

// Texto de resposta (reply)
const textFromExtended = msg?.extendedTextMessage?.text;

// Legenda de imagem
const textFromImage = msg?.imageMessage?.caption;

// Legenda de vídeo
const textFromVideo = msg?.videoMessage?.caption;

// Detectar o tipo
const messageType = data.messageType;
// valores: conversation | extendedTextMessage | audioMessage |
//          imageMessage | videoMessage | documentMessage |
//          stickerMessage | reactionMessage | contactMessage | locationMessage

// Extração universal de texto
function extractText(data) {
  const msg = data.message;
  return msg?.conversation
    || msg?.extendedTextMessage?.text
    || msg?.imageMessage?.caption
    || msg?.videoMessage?.caption
    || '';
}
```

---

## 6. Problemas comuns e soluções

### Instância desconecta sozinha

**Causa mais comum:** o número foi usado em outro dispositivo ou o WhatsApp detectou uso automatizado.

**Solução:**
- Use um número dedicado para o bot (chip novo ou linha virtual)
- Não use o mesmo número em outros dispositivos simultaneamente
- Configure reconexão automática monitorando o evento `CONNECTION_UPDATE`

**Workflow de reconexão no n8n:**

```javascript
// No webhook de CONNECTION_UPDATE
const state = $input.first().json.data?.instance?.state;

if (state === 'close') {
  // Dispara alerta (email, Telegram, etc.)
  // Opcional: tenta reconectar via API
}
```

### QR code expira antes de escanear

O QR code tem validade de ~20 segundos. Para gerar um novo:

```bash
curl -X GET "https://evolution.seudominio.com.br/instance/connect/meu-bot" \
  -H "apikey: SUA_CHAVE_AQUI"
```

### Webhook não recebe mensagens

Checklist:
1. Verifique se o webhook está configurado: `GET /webhook/find/meu-bot`
2. Verifique se a URL do webhook está acessível publicamente (não pode ser localhost)
3. Verifique se o evento `MESSAGES_UPSERT` está na lista de eventos
4. Verifique os logs do container no Easypanel

### Erro 401 nas requisições

A `apikey` do header deve ser a chave global (`AUTHENTICATION_API_KEY`), não a chave da instância. Alguns endpoints aceitam a chave da instância, mas o mais seguro é sempre usar a global.

### Container reinicia e perde instâncias

Volume não configurado. Configure o mapeamento de volume conforme seção 1 antes de criar instâncias.

### Mensagens com delay alto

O Baileys mantém uma conexão WebSocket permanente. Delays acima de 3s geralmente indicam:
- VPS com poucos recursos (mínimo recomendado: 1 vCPU, 1GB RAM para uso moderado)
- Problema de rede entre VPS e servidores do WhatsApp
- Container com CPU throttling (verifique os limites no Easypanel)

---

## 7. Monitoramento mínimo

Script bash para verificar status e alertar via Telegram se desconectar:

```bash
#!/bin/bash
# Salve como /home/ubuntu/check-evolution.sh
# Adicione ao cron: */5 * * * * /home/ubuntu/check-evolution.sh

EVOLUTION_URL="https://evolution.seudominio.com.br"
API_KEY="SUA_CHAVE_AQUI"
INSTANCE="meu-bot"
TELEGRAM_TOKEN="SEU_TOKEN"
TELEGRAM_CHAT_ID="SEU_CHAT_ID"

STATE=$(curl -s \
  -H "apikey: $API_KEY" \
  "$EVOLUTION_URL/instance/connectionState/$INSTANCE" \
  | grep -o '"state":"[^"]*"' | cut -d'"' -f4)

if [ "$STATE" != "open" ]; then
  curl -s -X POST "https://api.telegram.org/bot$TELEGRAM_TOKEN/sendMessage" \
    -d "chat_id=$TELEGRAM_CHAT_ID" \
    -d "text=⚠️ Evolution API: instância $INSTANCE está $STATE"
fi
```

---

## 8. Endpoints de referência rápida

| Ação | Método | Endpoint |
|---|---|---|
| Criar instância | POST | `/instance/create` |
| Listar instâncias | GET | `/instance/fetchInstances` |
| Status da conexão | GET | `/instance/connectionState/{instance}` |
| Novo QR code | GET | `/instance/connect/{instance}` |
| Deletar instância | DELETE | `/instance/delete/{instance}` |
| Configurar webhook | POST | `/webhook/set/{instance}` |
| Ver webhook | GET | `/webhook/find/{instance}` |
| Enviar texto | POST | `/message/sendText/{instance}` |
| Enviar imagem | POST | `/message/sendMedia/{instance}` |
| Buscar contatos | GET | `/chat/findContacts/{instance}` |

---

## Referências

- [Evolution API — Repositório oficial](https://github.com/EvolutionAPI/evolution-api)
- [Evolution API — Documentação](https://doc.evolution-api.com)
- [Baileys — Biblioteca WhatsApp](https://github.com/WhiskeySockets/Baileys)
- [Easypanel Docs](https://easypanel.io/docs)
