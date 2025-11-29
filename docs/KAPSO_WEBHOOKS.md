# Sistema de Webhooks de Kapso

## Índice
1. [Arquitectura de Webhooks](#arquitectura-de-webhooks)
2. [Tipos de Webhooks](#tipos-de-webhooks)
3. [Eventos Disponibles](#eventos-disponibles)
4. [Configuración](#configuración)
5. [Seguridad](#seguridad)
6. [Features Avanzadas](#features-avanzadas)
7. [Implementación](#implementación)
8. [Testing y Debugging](#testing-y-debugging)

---

## Arquitectura de Webhooks

### Flujo de Webhooks en Kapso

```
WhatsApp → Meta Graph API → Kapso Webhook Receiver
                                    ↓
                            Procesamiento interno:
                            - Normalización de payload
                            - Almacenamiento en DB
                            - Download de media
                            - Enriquecimiento de datos
                                    ↓
                            Webhook Buffer (opcional)
                                    ↓
                            Delivery Manager
                            - Firma HMAC
                            - Retry logic
                            - Idempotency key
                                    ↓
                            Cliente Webhook Endpoint
```

### Ventajas del Sistema de Kapso

1. **Normalización**: Payloads camelCased y consistentes
2. **Enriquecimiento**: Datos adicionales vía `kapso.*` fields
3. **Buffering**: Agrupa eventos de alto volumen
4. **Reintentos**: Sistema inteligente de retry
5. **Idempotencia**: Previene procesamiento duplicado
6. **Ordenamiento**: Garantiza orden de eventos relacionados

---

## Tipos de Webhooks

### 1. Project Webhooks (Account-Level)

**Alcance**: Eventos a nivel de proyecto/cuenta completa

**Configuración**:
- Vía Dashboard: Settings → Webhooks → Project Webhooks
- Vía API: `POST /project/webhooks`

**Ejemplo**:
```typescript
POST https://api.kapso.ai/project/webhooks

{
  "url": "https://myapp.com/webhooks/project",
  "events": [
    "customer.whatsapp.connected",
    "customer.whatsapp.disconnected",
    "phone_number.health.degraded"
  ],
  "active": true
}
```

**Response**:
```json
{
  "id": "wh_proj_abc123",
  "url": "https://myapp.com/webhooks/project",
  "events": [...],
  "secret": "whsec_xyz789...",
  "active": true,
  "createdAt": "2024-01-15T10:00:00Z"
}
```

### 2. WhatsApp Webhooks (Phone Number Level)

**Alcance**: Eventos específicos de un número de WhatsApp

**Configuración**:
- Vía Dashboard: Phone Numbers → Select Number → Webhooks
- Vía API: `POST /whatsapp/{phone_number_id}/webhooks`

**Ejemplo**:
```typescript
POST https://api.kapso.ai/whatsapp/123456789/webhooks

{
  "url": "https://myapp.com/webhooks/whatsapp",
  "events": [
    "messages.received",
    "messages.delivered",
    "messages.read",
    "conversation.started"
  ],
  "active": true,
  "buffering": {
    "enabled": true,
    "maxSize": 50,
    "maxWaitSeconds": 30
  }
}
```

---

## Eventos Disponibles

### Project-Level Events

#### customer.whatsapp.connected
Usuario completó onboarding y conectó WhatsApp

```json
{
  "event": "customer.whatsapp.connected",
  "timestamp": "2024-01-15T10:30:00Z",
  "data": {
    "customerId": "cust_abc123",
    "phoneNumberId": "987654321",
    "displayNumber": "+15551234567",
    "verifiedName": "My Business",
    "qualityRating": "GREEN"
  }
}
```

#### customer.whatsapp.disconnected
Usuario desconectó o credenciales inválidas

```json
{
  "event": "customer.whatsapp.disconnected",
  "timestamp": "2024-01-15T11:00:00Z",
  "data": {
    "customerId": "cust_abc123",
    "phoneNumberId": "987654321",
    "reason": "credentials_revoked"
  }
}
```

#### phone_number.health.degraded
Health check falló o calidad deteriorada

```json
{
  "event": "phone_number.health.degraded",
  "timestamp": "2024-01-15T12:00:00Z",
  "data": {
    "phoneNumberId": "987654321",
    "healthStatus": "degraded",
    "issues": ["messaging_limit_reached"],
    "qualityRating": "YELLOW"
  }
}
```

#### phone_number.quality_rating.changed
Cambió el rating de calidad del número

```json
{
  "event": "phone_number.quality_rating.changed",
  "timestamp": "2024-01-15T13:00:00Z",
  "data": {
    "phoneNumberId": "987654321",
    "previousRating": "GREEN",
    "currentRating": "YELLOW",
    "reason": "user_reports"
  }
}
```

### WhatsApp-Level Events

#### messages.received
Mensaje entrante de usuario

**Payload normalizado** (via `normalizeWebhook`):
```json
{
  "event": "messages.received",
  "timestamp": "2024-01-15T14:00:00Z",
  "phoneNumberId": "987654321",
  "messages": [
    {
      "id": "wamid.HBgNMTU1NTEyMzQ1NjcVAgARGBI...",
      "from": "15559876543",
      "timestamp": "2024-01-15T14:00:00Z",
      "type": "text",
      "text": {
        "body": "Hello, I need help"
      },
      "context": {
        "from": "15551234567",
        "id": "wamid.ABC..."
      },
      "kapso": {
        "direction": "inbound",
        "conversationId": "conv_xyz123"
      }
    }
  ],
  "contacts": [
    {
      "profile": {
        "name": "John Doe"
      },
      "waId": "15559876543"
    }
  ]
}
```

**Tipos de mensajes en webhook**:
```typescript
interface WebhookMessage {
  id: string;
  from: string;
  timestamp: string;
  type: 'text' | 'image' | 'video' | 'audio' | 'document' |
        'location' | 'contacts' | 'interactive' | 'button' |
        'order' | 'system' | 'unknown';

  // Type-specific fields
  text?: { body: string };
  image?: { id: string; mimeType: string; sha256: string };
  video?: { id: string; mimeType: string; sha256: string };
  audio?: { id: string; mimeType: string; sha256: string };
  document?: { id: string; filename: string; mimeType: string };
  location?: { latitude: number; longitude: number; name?: string };
  contacts?: Array<Contact>;
  interactive?: {
    type: 'button_reply' | 'list_reply' | 'nfm_reply';
    buttonReply?: { id: string; title: string };
    listReply?: { id: string; title: string; description?: string };
    nfmReply?: { name: string; body: string };
  };

  // Context (si es reply)
  context?: {
    from: string;
    id: string;
    forwarded?: boolean;
    frequentlyForwarded?: boolean;
  };

  // Kapso enrichments
  kapso?: {
    direction: 'inbound';
    conversationId: string;
    mediaUrl?: string;  // Direct URL for media
    content?: any;      // Original full payload
    flowResponse?: any; // Flow completion data
  };
}
```

#### messages.sent
Echo de mensaje enviado (outbound)

```json
{
  "event": "messages.sent",
  "timestamp": "2024-01-15T14:01:00Z",
  "phoneNumberId": "987654321",
  "messages": [
    {
      "id": "wamid.XYZ...",
      "from": "15551234567",
      "to": "15559876543",
      "timestamp": "2024-01-15T14:01:00Z",
      "type": "text",
      "text": {
        "body": "Hi! How can I help you?"
      },
      "kapso": {
        "direction": "outbound",
        "source": "smb_message_echo",
        "conversationId": "conv_xyz123"
      }
    }
  ]
}
```

#### messages.delivered
Mensaje fue entregado al dispositivo del usuario

```json
{
  "event": "messages.delivered",
  "timestamp": "2024-01-15T14:01:05Z",
  "phoneNumberId": "987654321",
  "statuses": [
    {
      "id": "wamid.XYZ...",
      "status": "delivered",
      "timestamp": "2024-01-15T14:01:05Z",
      "recipientId": "15559876543",
      "conversation": {
        "id": "CONVERSATION_ID",
        "origin": {
          "type": "business_initiated"
        }
      },
      "pricing": {
        "pricingModel": "CBP",
        "category": "business_initiated"
      }
    }
  ]
}
```

#### messages.read
Usuario leyó el mensaje

```json
{
  "event": "messages.read",
  "timestamp": "2024-01-15T14:02:00Z",
  "phoneNumberId": "987654321",
  "statuses": [
    {
      "id": "wamid.XYZ...",
      "status": "read",
      "timestamp": "2024-01-15T14:02:00Z",
      "recipientId": "15559876543"
    }
  ]
}
```

#### messages.failed
Fallo en entrega de mensaje

```json
{
  "event": "messages.failed",
  "timestamp": "2024-01-15T14:03:00Z",
  "phoneNumberId": "987654321",
  "statuses": [
    {
      "id": "wamid.XYZ...",
      "status": "failed",
      "timestamp": "2024-01-15T14:03:00Z",
      "recipientId": "15559876543",
      "errors": [
        {
          "code": 131047,
          "title": "Re-engagement message",
          "message": "Re-engagement message was not delivered...",
          "errorData": {
            "details": "Recipient phone does not have WhatsApp"
          }
        }
      ]
    }
  ]
}
```

#### conversation.started
Nueva conversación iniciada

```json
{
  "event": "conversation.started",
  "timestamp": "2024-01-15T14:00:00Z",
  "data": {
    "conversationId": "conv_xyz123",
    "phoneNumberId": "987654321",
    "waId": "15559876543",
    "origin": "user_initiated",
    "firstMessageId": "wamid.ABC..."
  }
}
```

#### conversation.inactive
Conversación inactiva (>24h sin mensaje del usuario)

```json
{
  "event": "conversation.inactive",
  "timestamp": "2024-01-16T14:00:00Z",
  "data": {
    "conversationId": "conv_xyz123",
    "phoneNumberId": "987654321",
    "waId": "15559876543",
    "lastMessageAt": "2024-01-15T14:00:00Z",
    "inactiveDuration": 86400
  }
}
```

#### call.received
Llamada entrante

```json
{
  "event": "call.received",
  "timestamp": "2024-01-15T15:00:00Z",
  "phoneNumberId": "987654321",
  "calls": [
    {
      "id": "call_abc123",
      "from": "15559876543",
      "timestamp": "2024-01-15T15:00:00Z",
      "status": "ringing"
    }
  ]
}
```

---

## Configuración

### Crear Webhook vía API

```typescript
const response = await fetch('https://api.kapso.ai/whatsapp/123456789/webhooks', {
  method: 'POST',
  headers: {
    'X-API-Key': process.env.KAPSO_API_KEY!,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    url: 'https://myapp.com/webhooks',
    events: [
      'messages.received',
      'messages.delivered',
      'messages.read'
    ],
    active: true
  })
});

const webhook = await response.json();
console.log('Webhook secret:', webhook.secret);  // Guardar para verificación
```

### Actualizar Webhook

```typescript
PATCH https://api.kapso.ai/whatsapp/123456789/webhooks/{webhook_id}

{
  "events": [
    "messages.received",
    "messages.delivered",
    "messages.read",
    "messages.failed",      // Añadido
    "conversation.started"  // Añadido
  ],
  "buffering": {
    "enabled": true,
    "maxSize": 100,
    "maxWaitSeconds": 60
  }
}
```

### Listar Webhooks

```typescript
GET https://api.kapso.ai/whatsapp/123456789/webhooks

Response:
{
  "data": [
    {
      "id": "wh_abc123",
      "url": "https://myapp.com/webhooks",
      "events": [...],
      "secret": "whsec_...",
      "active": true,
      "buffering": {...},
      "stats": {
        "totalDelivered": 1523,
        "totalFailed": 12,
        "lastDeliveredAt": "2024-01-15T15:30:00Z"
      },
      "createdAt": "2024-01-10T10:00:00Z",
      "updatedAt": "2024-01-15T12:00:00Z"
    }
  ]
}
```

### Eliminar Webhook

```typescript
DELETE https://api.kapso.ai/whatsapp/123456789/webhooks/{webhook_id}
```

---

## Seguridad

### Verificación de Firma HMAC

**Headers del webhook**:
```
X-Webhook-Event: messages.received
X-Webhook-Signature: sha256=abc123def456...
X-Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000
X-Webhook-Payload-Version: v2
Content-Type: application/json
```

**Verificación (Node.js)**:

```typescript
import crypto from 'crypto';

function verifyWebhookSignature(
  payload: Buffer | string,
  signature: string,
  secret: string
): boolean {
  // Convertir payload a string si es necesario
  const payloadString = Buffer.isBuffer(payload)
    ? payload.toString('utf8')
    : payload;

  // Computar HMAC esperado
  const expectedSignature = crypto
    .createHmac('sha256', secret)
    .update(payloadString)
    .digest('hex');

  const expected = `sha256=${expectedSignature}`;

  // Comparación timing-safe
  return crypto.timingSafeEqual(
    Buffer.from(signature),
    Buffer.from(expected)
  );
}

// Uso en Express
app.post('/webhooks', express.raw({ type: 'application/json' }), (req, res) => {
  const signature = req.headers['x-webhook-signature'] as string;
  const secret = process.env.WEBHOOK_SECRET!;

  if (!verifyWebhookSignature(req.body, signature, secret)) {
    return res.status(401).send('Invalid signature');
  }

  const payload = JSON.parse(req.body.toString('utf8'));
  // Procesar payload...

  res.sendStatus(200);
});
```

**Verificación (SDK)**:

```typescript
import { verifySignature } from '@kapso/whatsapp-cloud-api/server';

const isValid = verifySignature({
  appSecret: process.env.WEBHOOK_SECRET!,
  rawBody: req.body,  // Buffer raw
  signatureHeader: req.headers['x-webhook-signature'] as string
});
```

### Idempotencia

**Tracking de eventos procesados**:

```typescript
const processedEvents = new Set<string>();

app.post('/webhooks', async (req, res) => {
  const idempotencyKey = req.headers['x-idempotency-key'] as string;

  // Check si ya procesamos este evento
  if (processedEvents.has(idempotencyKey)) {
    console.log('Duplicate event, skipping');
    return res.sendStatus(200);
  }

  // Procesar evento
  await handleWebhook(req.body);

  // Marcar como procesado
  processedEvents.add(idempotencyKey);

  res.sendStatus(200);
});
```

**Con base de datos**:

```typescript
// Schema
CREATE TABLE processed_webhooks (
  idempotency_key VARCHAR(255) PRIMARY KEY,
  processed_at TIMESTAMP DEFAULT NOW(),
  payload JSONB
);

CREATE INDEX idx_processed_at ON processed_webhooks(processed_at);

// Limpiar registros viejos (>7 días)
DELETE FROM processed_webhooks
WHERE processed_at < NOW() - INTERVAL '7 days';
```

```typescript
async function handleWebhook(idempotencyKey: string, payload: any) {
  // Intenta insertar
  try {
    await db.query(
      'INSERT INTO processed_webhooks (idempotency_key, payload) VALUES ($1, $2)',
      [idempotencyKey, payload]
    );

    // Si inserta exitosamente, es un evento nuevo
    await processEvent(payload);

  } catch (error) {
    if (error.code === '23505') {  // Unique violation
      console.log('Duplicate event, already processed');
      return;
    }
    throw error;
  }
}
```

---

## Features Avanzadas

### Message Buffering

**Propósito**: Agrupar eventos de alto volumen en batches

**Configuración**:
```typescript
{
  "buffering": {
    "enabled": true,
    "maxSize": 50,          // Máximo 50 mensajes por batch
    "maxWaitSeconds": 30    // O enviar después de 30 segundos
  }
}
```

**Payload batcheado**:

```
Headers:
X-Webhook-Batch: true
X-Batch-Size: 25
```

```json
{
  "event": "messages.received",
  "batch": true,
  "batchSize": 25,
  "messages": [
    { "id": "wamid.1", "type": "text", ... },
    { "id": "wamid.2", "type": "text", ... },
    // ... 25 mensajes
  ]
}
```

**Manejo en el cliente**:

```typescript
app.post('/webhooks', (req, res) => {
  const isBatch = req.headers['x-webhook-batch'] === 'true';

  if (isBatch) {
    const batchSize = parseInt(req.headers['x-batch-size'] as string);
    console.log(`Processing batch of ${batchSize} messages`);

    const { messages } = req.body;
    await Promise.all(messages.map(msg => processMessage(msg)));

  } else {
    const { messages } = req.body;
    await processMessage(messages[0]);
  }

  res.sendStatus(200);
});
```

**Cuándo usar buffering**:
- ✅ Broadcasts (miles de mensajes salientes)
- ✅ Webhooks de status (delivered, read)
- ✅ Alta carga esperada
- ❌ Mensajes críticos que requieren procesamiento inmediato
- ❌ Workflows en tiempo real

### Event Ordering

**Garantía**: Eventos relacionados se entregan en orden

**Ejemplo**:
```
1. messages.sent
2. messages.delivered
3. messages.read

# Kapso garantiza este orden para el mismo messageId
```

**Implementación**:
- Secuenciamiento por `conversationId`
- Queue interno por recurso
- Delivery secuencial de eventos relacionados

### Retry Policy

**Política de reintentos automáticos**:

1. **Intento inicial**: Delivery inmediato
2. **Retry 1**: 10 segundos después (si falla)
3. **Retry 2**: 40 segundos después
4. **Retry 3**: 90 segundos después
5. **Fallback**: Si es batch, enviar individualmente (~2.5 min total)

**Criterios de fallo**:
- Status code != 200
- Timeout (>10 segundos)
- Error de red

**Tu endpoint debe**:
- Responder en <10 segundos
- Retornar 200 OK incluso si hay error en procesamiento interno
- Procesar asíncronamente si toma tiempo

**Ejemplo de procesamiento asíncrono**:

```typescript
app.post('/webhooks', async (req, res) => {
  // 1. Responder inmediatamente
  res.sendStatus(200);

  // 2. Procesar en background
  setImmediate(async () => {
    try {
      await processWebhook(req.body);
    } catch (error) {
      console.error('Error processing webhook:', error);
      // Log para análisis, pero no afecta delivery
    }
  });
});
```

**O con queue**:

```typescript
app.post('/webhooks', async (req, res) => {
  // Push a queue
  await messageQueue.push({
    payload: req.body,
    idempotencyKey: req.headers['x-idempotency-key']
  });

  res.sendStatus(200);
});

// Worker procesa queue
messageQueue.process(async (job) => {
  await processWebhook(job.data.payload);
});
```

---

## Implementación

### Express.js Server

```typescript
import express from 'express';
import { normalizeWebhook, verifySignature } from '@kapso/whatsapp-cloud-api/server';

const app = express();

app.post('/webhooks/whatsapp',
  express.raw({ type: 'application/json' }),
  async (req, res) => {
    // 1. Verify signature
    const signature = req.headers['x-webhook-signature'] as string;
    const isValid = verifySignature({
      appSecret: process.env.WEBHOOK_SECRET!,
      rawBody: req.body,
      signatureHeader: signature
    });

    if (!isValid) {
      return res.status(401).send('Invalid signature');
    }

    // 2. Check idempotency
    const idempotencyKey = req.headers['x-idempotency-key'] as string;
    if (await isProcessed(idempotencyKey)) {
      return res.sendStatus(200);
    }

    // 3. Parse and normalize
    const payload = JSON.parse(req.body.toString('utf8'));
    const events = normalizeWebhook(payload);

    // 4. Respond quickly
    res.sendStatus(200);

    // 5. Process asynchronously
    setImmediate(async () => {
      try {
        // Handle messages
        for (const message of events.messages) {
          await handleInboundMessage(message);
        }

        // Handle status updates
        for (const status of events.statuses) {
          await handleMessageStatus(status);
        }

        // Handle calls
        for (const call of events.calls) {
          await handleCall(call);
        }

        // Mark as processed
        await markProcessed(idempotencyKey);

      } catch (error) {
        console.error('Webhook processing error:', error);
      }
    });
  }
);

async function handleInboundMessage(message: any) {
  console.log('Received message:', message.id);

  if (message.type === 'text') {
    const body = message.text.body.toLowerCase();

    if (body.includes('help')) {
      await sendHelpMessage(message.from);
    } else if (body.includes('order')) {
      await checkOrderStatus(message.from);
    }
  }

  if (message.type === 'interactive') {
    const { type, buttonReply, listReply } = message.interactive;

    if (type === 'button_reply') {
      await handleButtonClick(message.from, buttonReply.id);
    }

    if (type === 'list_reply') {
      await handleListSelection(message.from, listReply.id);
    }
  }

  if (message.type === 'image' && message.kapso?.mediaUrl) {
    // URL directa disponible
    await processImage(message.kapso.mediaUrl);
  }
}

async function handleMessageStatus(status: any) {
  console.log(`Message ${status.id}: ${status.status}`);

  if (status.status === 'failed') {
    const error = status.errors?.[0];
    console.error('Delivery failed:', error);

    // Actualizar DB, notificar, etc.
  }

  if (status.status === 'read') {
    // Usuario leyó el mensaje
    await markConversationAsActive(status.recipientId);
  }
}

app.listen(3000, () => {
  console.log('Webhook server running on port 3000');
});
```

### Next.js API Route

```typescript
// app/api/webhooks/whatsapp/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { normalizeWebhook, verifySignature } from '@kapso/whatsapp-cloud-api/server';

export async function POST(request: NextRequest) {
  // 1. Get raw body
  const rawBody = await request.arrayBuffer();
  const buffer = Buffer.from(rawBody);

  // 2. Verify signature
  const signature = request.headers.get('x-webhook-signature');
  const isValid = verifySignature({
    appSecret: process.env.WEBHOOK_SECRET!,
    rawBody: buffer,
    signatureHeader: signature!
  });

  if (!isValid) {
    return NextResponse.json({ error: 'Invalid signature' }, { status: 401 });
  }

  // 3. Parse payload
  const payload = JSON.parse(buffer.toString('utf8'));
  const events = normalizeWebhook(payload);

  // 4. Process events (async)
  processEventsAsync(events);

  // 5. Respond immediately
  return NextResponse.json({ success: true });
}

async function processEventsAsync(events: any) {
  // Tu lógica de procesamiento
}
```

### Cloudflare Workers

```typescript
export default {
  async fetch(request: Request): Promise<Response> {
    if (request.method !== 'POST') {
      return new Response('Method not allowed', { status: 405 });
    }

    const rawBody = await request.arrayBuffer();
    const buffer = new Uint8Array(rawBody);

    // Verify signature
    const signature = request.headers.get('x-webhook-signature');
    const secret = await env.WEBHOOK_SECRET;

    const encoder = new TextEncoder();
    const key = await crypto.subtle.importKey(
      'raw',
      encoder.encode(secret),
      { name: 'HMAC', hash: 'SHA-256' },
      false,
      ['sign']
    );

    const expectedSig = await crypto.subtle.sign('HMAC', key, buffer);
    const expectedHex = Array.from(new Uint8Array(expectedSig))
      .map(b => b.toString(16).padStart(2, '0'))
      .join('');

    if (`sha256=${expectedHex}` !== signature) {
      return new Response('Invalid signature', { status: 401 });
    }

    // Process webhook
    const payload = JSON.parse(new TextDecoder().decode(buffer));
    await processWebhook(payload);

    return new Response('OK');
  }
};
```

---

## Testing y Debugging

### Testing Local con ngrok

```bash
# Instalar ngrok
npm install -g ngrok

# Exponer puerto local
ngrok http 3000

# Copia la URL HTTPS (ej: https://abc123.ngrok.io)
```

```typescript
// Registrar webhook con URL de ngrok
await fetch('https://api.kapso.ai/whatsapp/123456789/webhooks', {
  method: 'POST',
  headers: {
    'X-API-Key': process.env.KAPSO_API_KEY!,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    url: 'https://abc123.ngrok.io/webhooks',
    events: ['messages.received']
  })
});
```

### Testing con Cloudflare Tunnel

```bash
# Instalar
brew install cloudflare/cloudflare/cloudflared

# Crear tunnel
cloudflared tunnel --url http://localhost:3000
```

### Logging y Debugging

```typescript
app.post('/webhooks', (req, res) => {
  // Log completo del webhook
  console.log('=== Webhook Received ===');
  console.log('Headers:', req.headers);
  console.log('Body:', req.body);
  console.log('========================');

  // Log de eventos específicos
  const events = normalizeWebhook(JSON.parse(req.body));

  console.log(`Messages: ${events.messages.length}`);
  console.log(`Statuses: ${events.statuses.length}`);
  console.log(`Calls: ${events.calls.length}`);

  events.messages.forEach(msg => {
    console.log(`[${msg.type}] from ${msg.from}: ${JSON.stringify(msg)}`);
  });

  res.sendStatus(200);
});
```

### Webhook Tester Tool

```typescript
// test-webhook.ts
import crypto from 'crypto';

async function testWebhook(url: string, secret: string, payload: any) {
  const body = JSON.stringify(payload);

  const signature = crypto
    .createHmac('sha256', secret)
    .update(body)
    .digest('hex');

  const response = await fetch(url, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'X-Webhook-Event': 'messages.received',
      'X-Webhook-Signature': `sha256=${signature}`,
      'X-Idempotency-Key': crypto.randomUUID()
    },
    body
  });

  console.log('Status:', response.status);
  console.log('Response:', await response.text());
}

// Ejemplo de uso
const testPayload = {
  event: 'messages.received',
  messages: [{
    id: 'wamid.test123',
    from: '15559876543',
    type: 'text',
    text: { body: 'Test message' },
    timestamp: new Date().toISOString()
  }]
};

await testWebhook(
  'http://localhost:3000/webhooks',
  'whsec_test_secret',
  testPayload
);
```

### Monitoreo de Webhooks

**Métricas recomendadas**:
- Delivery success rate
- Latencia de procesamiento
- Eventos por segundo
- Reintentos por hora
- Errores por tipo

**Implementación básica**:

```typescript
const metrics = {
  received: 0,
  processed: 0,
  failed: 0,
  totalLatency: 0
};

app.post('/webhooks', async (req, res) => {
  const start = Date.now();
  metrics.received++;

  try {
    await processWebhook(req.body);
    metrics.processed++;
  } catch (error) {
    metrics.failed++;
    console.error(error);
  } finally {
    metrics.totalLatency += Date.now() - start;
    res.sendStatus(200);
  }
});

// Endpoint de métricas
app.get('/metrics', (req, res) => {
  res.json({
    ...metrics,
    avgLatency: metrics.totalLatency / metrics.received
  });
});
```

---

## Best Practices

### 1. Respuesta Rápida
- Siempre responde 200 OK en <10 segundos
- Procesa lógica pesada asíncronamente
- Usa queues para procesamiento

### 2. Idempotencia
- Siempre trackea `X-Idempotency-Key`
- No proceses el mismo evento dos veces
- Limpia registros viejos regularmente

### 3. Seguridad
- Siempre verifica firma HMAC
- Usa HTTPS para tu endpoint
- Rota secrets regularmente
- No expongas información sensible en logs

### 4. Escalabilidad
- Usa buffering para alto volumen
- Procesa en paralelo cuando sea posible
- Implementa backpressure si es necesario

### 5. Observabilidad
- Log todos los webhooks recibidos
- Monitorea success/failure rate
- Alertas para caídas en delivery rate
- Trace IDs para debugging

### 6. Error Handling
- Captura y log errores
- No dejes que errores bloqueen response
- Implementa dead letter queue para fallos persistentes
