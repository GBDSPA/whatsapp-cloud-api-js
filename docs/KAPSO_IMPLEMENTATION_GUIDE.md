# Guía de Implementación de SaaS tipo Kapso

## Índice
1. [Overview del Sistema](#overview-del-sistema)
2. [Tech Stack Recomendado](#tech-stack-recomendado)
3. [Arquitectura Multi-Tenant](#arquitectura-multi-tenant)
4. [Database Schema](#database-schema)
5. [Implementación de Componentes](#implementación-de-componentes)
6. [Security & Authentication](#security--authentication)
7. [Deployment](#deployment)
8. [Monetización](#monetización)

---

## Overview del Sistema

### Componentes Principales a Implementar

```
┌──────────────────────────────────────────────────────────┐
│ 1. CUSTOMER MANAGEMENT                                   │
│    - Multi-tenant database                               │
│    - Customer onboarding                                 │
│    - Setup links                                         │
│    - WhatsApp connection management                      │
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│ 2. WHATSAPP PROXY                                        │
│    - Meta Graph API client                               │
│    - Request/response interception                       │
│    - Data enrichment                                     │
│    - Rate limiting                                       │
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│ 3. MESSAGE & CONVERSATION STORAGE                        │
│    - Inbound/outbound message persistence                │
│    - Conversation management                             │
│    - Contact storage                                     │
│    - Media storage (S3/Azure Blob)                       │
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│ 4. WEBHOOK SYSTEM                                        │
│    - Webhook receiver (Meta → Your system)               │
│    - Webhook delivery (Your system → Customer)           │
│    - Buffering & batching                                │
│    - Retry logic                                         │
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│ 5. BROADCAST ENGINE                                      │
│    - Template message campaigns                          │
│    - Recipient management                                │
│    - Rate limiting                                       │
│    - Status tracking                                     │
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│ 6. WORKFLOW AUTOMATION (Opcional)                        │
│    - Visual workflow builder                             │
│    - Trigger system                                      │
│    - Action handlers                                     │
│    - State management                                    │
└──────────────────────────────────────────────────────────┘
```

---

## Tech Stack Recomendado

### Backend

```typescript
// Framework
- Node.js 20+ (LTS)
- TypeScript 5+
- Express.js o Fastify (API server)

// Database
- PostgreSQL 15+ (Primary database)
- Redis 7+ (Cache, queues, sessions)

// ORM/Query Builder
- Prisma (recomendado) o Drizzle ORM
- Alternativa: Raw SQL con pg

// Queue/Jobs
- BullMQ (Redis-based)
- Alternativa: SQS (AWS), Cloud Tasks (GCP)

// Storage
- AWS S3 / Azure Blob / Cloudflare R2 (Media)
- Opcional: Supabase Storage

// Real-time (opcional)
- Socket.io o Supabase Realtime
```

### Frontend

```typescript
// Framework
- Next.js 14+ (App Router)
- TypeScript
- React 18+

// UI Components
- Tailwind CSS
- shadcn/ui o Radix UI
- Headless UI

// State Management
- Zustand o Jotai (ligero)
- React Query (server state)

// Forms
- React Hook Form + Zod

// Charts/Analytics
- Recharts o Chart.js
```

### Infrastructure

```bash
# Hosting
- Vercel (Frontend + Edge Functions)
- Railway / Render / Fly.io (Backend)
- AWS / GCP / Azure (Enterprise)

# Database
- Supabase (Postgres + Auth + Storage + Realtime)
- Neon (Serverless Postgres)
- PlanetScale (MySQL)

# Cache/Queue
- Upstash Redis (Serverless)
- Redis Cloud
- ElastiCache (AWS)

# Monitoring
- Sentry (Error tracking)
- Axiom / Better Stack (Logs)
- Prometheus + Grafana (Metrics)
```

---

## Arquitectura Multi-Tenant

### Estrategia: Row-Level Security (RLS)

**Ventajas**:
- Un solo database schema
- Fácil de escalar horizontalmente
- Menor complejidad operacional
- Cost-effective

**Desventajas**:
- Queries deben siempre incluir `project_id`/`customer_id`
- Posible data leakage si hay bugs
- Menos aislamiento entre tenants

### Implementación con Prisma

```prisma
// schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// Project = Tenant
model Project {
  id        String   @id @default(cuid())
  name      String
  slug      String   @unique
  apiKey    String   @unique @default(cuid())

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  customers      Customer[]
  phoneNumbers   PhoneNumber[]
  conversations  Conversation[]
  messages       Message[]
  webhooks       Webhook[]
  broadcasts     Broadcast[]

  @@index([slug])
  @@index([apiKey])
}

model Customer {
  id         String   @id @default(cuid())
  projectId  String

  name       String?
  email      String?
  metadata   Json?

  createdAt  DateTime @default(now())
  updatedAt  DateTime @updatedAt

  project       Project        @relation(fields: [projectId], references: [id], onDelete: Cascade)
  phoneNumbers  PhoneNumber[]

  @@index([projectId])
  @@index([projectId, email])
}

model PhoneNumber {
  id               String   @id @default(cuid())
  projectId        String
  customerId       String?

  phoneNumberId    String   @unique // Meta's phone number ID
  displayNumber    String   // +15551234567
  verifiedName     String?

  status           String   @default("pending") // pending, connected, disconnected
  qualityRating    String?  // GREEN, YELLOW, RED

  accessToken      String?  @db.Text
  wabaId           String?

  metadata         Json?

  createdAt        DateTime @default(now())
  updatedAt        DateTime @updatedAt

  project         Project        @relation(fields: [projectId], references: [id], onDelete: Cascade)
  customer        Customer?      @relation(fields: [customerId], references: [id], onDelete: SetNull)
  conversations   Conversation[]
  messages        Message[]
  contacts        Contact[]
  broadcasts      Broadcast[]

  @@index([projectId])
  @@index([customerId])
  @@index([phoneNumberId])
}

model Conversation {
  id              String   @id @default(cuid())
  projectId       String
  phoneNumberId   String

  waId            String   // WhatsApp ID del contacto
  status          String   @default("active") // active, ended, archived

  lastMessageAt   DateTime?
  lastMessagePreview String?

  metadata        Json?

  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  project      Project      @relation(fields: [projectId], references: [id], onDelete: Cascade)
  phoneNumber  PhoneNumber  @relation(fields: [phoneNumberId], references: [id], onDelete: Cascade)
  messages     Message[]

  @@unique([phoneNumberId, waId])
  @@index([projectId])
  @@index([phoneNumberId])
  @@index([waId])
  @@index([projectId, status])
}

model Message {
  id              String   @id // WAMID de Meta
  projectId       String
  phoneNumberId   String
  conversationId  String

  from            String
  to              String
  direction       String   // inbound, outbound
  type            String   // text, image, video, etc.

  timestamp       DateTime

  // Content (JSON flexible para todos los tipos)
  content         Json

  // Status tracking
  status          String?  // sent, delivered, read, failed

  // Metadata
  metadata        Json?

  createdAt       DateTime @default(now())

  project       Project      @relation(fields: [projectId], references: [id], onDelete: Cascade)
  phoneNumber   PhoneNumber  @relation(fields: [phoneNumberId], references: [id], onDelete: Cascade)
  conversation  Conversation @relation(fields: [conversationId], references: [id], onDelete: Cascade)

  @@index([projectId])
  @@index([phoneNumberId])
  @@index([conversationId])
  @@index([projectId, direction, timestamp])
  @@index([from])
  @@index([to])
}

model Contact {
  id              String   @id @default(cuid())
  projectId       String
  phoneNumberId   String

  waId            String   @unique
  name            String?
  profilePicture  String?

  metadata        Json?

  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  project      Project      @relation(fields: [projectId], references: [id], onDelete: Cascade)
  phoneNumber  PhoneNumber  @relation(fields: [phoneNumberId], references: [id], onDelete: Cascade)

  @@unique([phoneNumberId, waId])
  @@index([projectId])
  @@index([phoneNumberId])
}

model Webhook {
  id         String   @id @default(cuid())
  projectId  String

  url        String
  events     String[]
  secret     String
  active     Boolean  @default(true)

  // Buffering config
  buffering  Json?

  // Stats
  stats      Json?

  createdAt  DateTime @default(now())
  updatedAt  DateTime @updatedAt

  project    Project  @relation(fields: [projectId], references: [id], onDelete: Cascade)
  deliveries WebhookDelivery[]

  @@index([projectId])
}

model WebhookDelivery {
  id             String   @id @default(cuid())
  webhookId      String

  event          String
  payload        Json

  status         String   // pending, success, failed
  statusCode     Int?
  error          String?

  attempts       Int      @default(0)
  lastAttemptAt  DateTime?

  idempotencyKey String   @unique

  createdAt      DateTime @default(now())

  webhook        Webhook  @relation(fields: [webhookId], references: [id], onDelete: Cascade)

  @@index([webhookId])
  @@index([status])
  @@index([createdAt])
}

model Broadcast {
  id              String   @id @default(cuid())
  projectId       String
  phoneNumberId   String

  templateName    String
  templateLang    String
  templateParams  Json?

  status          String   @default("draft") // draft, sending, completed, failed

  totalRecipients Int      @default(0)
  sentCount       Int      @default(0)
  deliveredCount  Int      @default(0)
  readCount       Int      @default(0)
  failedCount     Int      @default(0)

  createdAt       DateTime @default(now())
  sentAt          DateTime?
  completedAt     DateTime?

  project      Project      @relation(fields: [projectId], references: [id], onDelete: Cascade)
  phoneNumber  PhoneNumber  @relation(fields: [phoneNumberId], references: [id], onDelete: Cascade)
  recipients   BroadcastRecipient[]

  @@index([projectId])
  @@index([phoneNumberId])
  @@index([status])
}

model BroadcastRecipient {
  id           String   @id @default(cuid())
  broadcastId  String

  phoneNumber  String
  status       String   @default("pending") // pending, sent, delivered, read, failed

  messageId    String?  // WAMID
  error        String?

  sentAt       DateTime?
  deliveredAt  DateTime?
  readAt       DateTime?

  broadcast    Broadcast @relation(fields: [broadcastId], references: [id], onDelete: Cascade)

  @@index([broadcastId])
  @@index([status])
}
```

### Middleware de Multi-Tenancy

```typescript
// middleware/tenant.ts
import { Request, Response, NextFunction } from 'express';
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient();

export interface TenantRequest extends Request {
  project?: {
    id: string;
    name: string;
    slug: string;
  };
  customer?: {
    id: string;
    name?: string;
  };
}

export async function tenantMiddleware(
  req: TenantRequest,
  res: Response,
  next: NextFunction
) {
  // Obtener API key del header
  const apiKey = req.headers['x-api-key'] as string;

  if (!apiKey) {
    return res.status(401).json({ error: 'API key required' });
  }

  // Buscar proyecto
  const project = await prisma.project.findUnique({
    where: { apiKey },
    select: {
      id: true,
      name: true,
      slug: true
    }
  });

  if (!project) {
    return res.status(401).json({ error: 'Invalid API key' });
  }

  // Adjuntar proyecto al request
  req.project = project;

  next();
}

// Uso
app.use('/api', tenantMiddleware);
```

---

## Implementación de Componentes

### 1. WhatsApp Proxy

```typescript
// routes/whatsapp-proxy.ts
import express from 'express';
import { tenantMiddleware, TenantRequest } from '../middleware/tenant';

const router = express.Router();

// Proxy genérico a Meta Graph API
router.all(
  '/meta/whatsapp/*',
  tenantMiddleware,
  async (req: TenantRequest, res) => {
    const { project } = req;

    // Extraer path después de /meta/whatsapp
    const metaPath = req.path.replace('/meta/whatsapp/', '');

    try {
      // Obtener access token del phone number
      const phoneNumberId = extractPhoneNumberId(metaPath, req.body);

      const phoneNumber = await prisma.phoneNumber.findFirst({
        where: {
          projectId: project!.id,
          phoneNumberId
        }
      });

      if (!phoneNumber || !phoneNumber.accessToken) {
        return res.status(404).json({ error: 'Phone number not found' });
      }

      // Proxy request a Meta
      const metaUrl = `https://graph.facebook.com/v18.0/${metaPath}`;

      const metaResponse = await fetch(metaUrl, {
        method: req.method,
        headers: {
          'Authorization': `Bearer ${phoneNumber.accessToken}`,
          'Content-Type': 'application/json'
        },
        body: req.method !== 'GET' ? JSON.stringify(req.body) : undefined
      });

      const data = await metaResponse.json();

      // Almacenar mensaje si es envío
      if (req.path.includes('/messages') && req.method === 'POST') {
        await storeOutboundMessage(project!.id, phoneNumberId, req.body, data);
      }

      // Enriquecer respuesta si se solicita
      const fields = req.query.fields as string;
      if (fields?.startsWith('kapso(')) {
        const enriched = await enrichResponse(
          data,
          fields,
          project!.id,
          phoneNumberId
        );
        return res.json(enriched);
      }

      res.json(data);

    } catch (error) {
      console.error('Proxy error:', error);
      res.status(500).json({ error: 'Proxy error' });
    }
  }
);

function extractPhoneNumberId(path: string, body: any): string {
  // Extraer phone_number_id de path o body
  const match = path.match(/^(\d+)\//);
  if (match) return match[1];

  if (body?.phone_number_id) return body.phone_number_id;
  if (body?.phoneNumberId) return body.phoneNumberId;

  throw new Error('Phone number ID not found');
}

async function storeOutboundMessage(
  projectId: string,
  phoneNumberId: string,
  body: any,
  response: any
) {
  const messageId = response.messages?.[0]?.id;
  if (!messageId) return;

  // Guardar en DB
  await prisma.message.create({
    data: {
      id: messageId,
      projectId,
      phoneNumberId,
      conversationId: await getOrCreateConversation(
        projectId,
        phoneNumberId,
        body.to
      ),
      from: phoneNumberId,
      to: body.to,
      direction: 'outbound',
      type: body.type,
      timestamp: new Date(),
      content: body,
      status: 'sent'
    }
  });
}

export default router;
```

### 2. Webhook Receiver (Meta → Sistema)

```typescript
// routes/webhooks-meta.ts
import express from 'express';
import crypto from 'crypto';

const router = express.Router();

// Verificación de webhook (GET)
router.get('/webhooks/meta', (req, res) => {
  const mode = req.query['hub.mode'];
  const token = req.query['hub.verify_token'];
  const challenge = req.query['hub.challenge'];

  if (mode === 'subscribe' && token === process.env.WEBHOOK_VERIFY_TOKEN) {
    res.status(200).send(challenge);
  } else {
    res.sendStatus(403);
  }
});

// Recepción de webhook (POST)
router.post(
  '/webhooks/meta',
  express.raw({ type: 'application/json' }),
  async (req, res) => {
    // Verificar signature
    const signature = req.headers['x-hub-signature-256'] as string;
    const isValid = verifyMetaSignature(req.body, signature);

    if (!isValid) {
      return res.status(401).send('Invalid signature');
    }

    // Responder rápido
    res.sendStatus(200);

    // Procesar async
    setImmediate(async () => {
      try {
        const payload = JSON.parse(req.body.toString('utf8'));
        await processMetaWebhook(payload);
      } catch (error) {
        console.error('Webhook processing error:', error);
      }
    });
  }
);

function verifyMetaSignature(rawBody: Buffer, signature: string): boolean {
  const appSecret = process.env.META_APP_SECRET!;

  const expectedSig = crypto
    .createHmac('sha256', appSecret)
    .update(rawBody)
    .digest('hex');

  return signature === `sha256=${expectedSig}`;
}

async function processMetaWebhook(payload: any) {
  for (const entry of payload.entry) {
    for (const change of entry.changes) {
      const { field, value } = change;

      if (field === 'messages') {
        await processMessageWebhook(value);
      }
    }
  }
}

async function processMessageWebhook(value: any) {
  const phoneNumberId = value.metadata.phone_number_id;

  // Buscar phone number para obtener projectId
  const phoneNumber = await prisma.phoneNumber.findUnique({
    where: { phoneNumberId },
    include: { project: true }
  });

  if (!phoneNumber) {
    console.error('Phone number not found:', phoneNumberId);
    return;
  }

  // Procesar mensajes
  if (value.messages) {
    for (const message of value.messages) {
      await storeInboundMessage(phoneNumber, message);

      // Download media si aplica
      if (['image', 'video', 'audio', 'document'].includes(message.type)) {
        await downloadAndStoreMedia(phoneNumber, message);
      }

      // Enviar a webhook del cliente
      await deliverToCustomerWebhook(
        phoneNumber.projectId,
        'messages.received',
        { messages: [message] }
      );
    }
  }

  // Procesar statuses
  if (value.statuses) {
    for (const status of value.statuses) {
      await updateMessageStatus(phoneNumber.projectId, status);

      await deliverToCustomerWebhook(
        phoneNumber.projectId,
        `messages.${status.status}`,
        { statuses: [status] }
      );
    }
  }
}

async function storeInboundMessage(phoneNumber: any, message: any) {
  const conversationId = await getOrCreateConversation(
    phoneNumber.projectId,
    phoneNumber.id,
    message.from
  );

  await prisma.message.create({
    data: {
      id: message.id,
      projectId: phoneNumber.projectId,
      phoneNumberId: phoneNumber.id,
      conversationId,
      from: message.from,
      to: phoneNumber.displayNumber,
      direction: 'inbound',
      type: message.type,
      timestamp: new Date(parseInt(message.timestamp) * 1000),
      content: message,
      status: 'received'
    }
  });

  // Actualizar conversación
  await prisma.conversation.update({
    where: { id: conversationId },
    data: {
      lastMessageAt: new Date(),
      lastMessagePreview: getMessagePreview(message)
    }
  });
}

export default router;
```

### 3. Webhook Delivery (Sistema → Cliente)

```typescript
// services/webhook-delivery.ts
import crypto from 'crypto';
import { Queue, Worker } from 'bullmq';

const webhookQueue = new Queue('webhooks', {
  connection: {
    host: process.env.REDIS_HOST,
    port: parseInt(process.env.REDIS_PORT!)
  }
});

export async function deliverToCustomerWebhook(
  projectId: string,
  event: string,
  payload: any
) {
  // Buscar webhooks suscritos a este evento
  const webhooks = await prisma.webhook.findMany({
    where: {
      projectId,
      active: true,
      events: {
        has: event
      }
    }
  });

  for (const webhook of webhooks) {
    // Encolar delivery
    await webhookQueue.add(
      'deliver',
      {
        webhookId: webhook.id,
        event,
        payload
      },
      {
        attempts: 3,
        backoff: {
          type: 'exponential',
          delay: 10000  // 10s, 40s, 90s
        }
      }
    );
  }
}

// Worker
const webhookWorker = new Worker(
  'webhooks',
  async (job) => {
    const { webhookId, event, payload } = job.data;

    const webhook = await prisma.webhook.findUnique({
      where: { id: webhookId }
    });

    if (!webhook) return;

    const idempotencyKey = crypto.randomUUID();

    try {
      // Crear signature
      const body = JSON.stringify(payload);
      const signature = crypto
        .createHmac('sha256', webhook.secret)
        .update(body)
        .digest('hex');

      // Enviar webhook
      const response = await fetch(webhook.url, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'X-Webhook-Event': event,
          'X-Webhook-Signature': `sha256=${signature}`,
          'X-Idempotency-Key': idempotencyKey
        },
        body,
        signal: AbortSignal.timeout(10000)  // 10s timeout
      });

      // Log delivery
      await prisma.webhookDelivery.create({
        data: {
          webhookId,
          event,
          payload,
          status: response.ok ? 'success' : 'failed',
          statusCode: response.status,
          attempts: job.attemptsMade,
          lastAttemptAt: new Date(),
          idempotencyKey
        }
      });

      if (!response.ok) {
        throw new Error(`HTTP ${response.status}`);
      }

    } catch (error) {
      // Log error
      await prisma.webhookDelivery.create({
        data: {
          webhookId,
          event,
          payload,
          status: 'failed',
          error: error.message,
          attempts: job.attemptsMade,
          lastAttemptAt: new Date(),
          idempotencyKey
        }
      });

      throw error;  // Re-throw para trigger retry
    }
  },
  {
    connection: {
      host: process.env.REDIS_HOST,
      port: parseInt(process.env.REDIS_PORT!)
    },
    concurrency: 10
  }
);
```

### 4. Broadcast Engine

```typescript
// services/broadcast.ts
import { Queue, Worker } from 'bullmq';

const broadcastQueue = new Queue('broadcasts', {
  connection: { /* redis config */ }
});

export async function sendBroadcast(broadcastId: string) {
  const broadcast = await prisma.broadcast.findUnique({
    where: { id: broadcastId },
    include: {
      phoneNumber: true,
      recipients: {
        where: { status: 'pending' }
      }
    }
  });

  if (!broadcast) throw new Error('Broadcast not found');

  // Actualizar status
  await prisma.broadcast.update({
    where: { id: broadcastId },
    data: {
      status: 'sending',
      sentAt: new Date()
    }
  });

  // Encolar envío de cada destinatario
  for (const recipient of broadcast.recipients) {
    await broadcastQueue.add(
      'send-message',
      {
        broadcastId,
        recipientId: recipient.id
      },
      {
        attempts: 3,
        backoff: {
          type: 'exponential',
          delay: 5000
        }
      }
    );
  }
}

// Worker
const broadcastWorker = new Worker(
  'broadcasts',
  async (job) => {
    const { broadcastId, recipientId } = job.data;

    const broadcast = await prisma.broadcast.findUnique({
      where: { id: broadcastId },
      include: { phoneNumber: true }
    });

    const recipient = await prisma.broadcastRecipient.findUnique({
      where: { id: recipientId }
    });

    if (!broadcast || !recipient) return;

    try {
      // Enviar mensaje via Meta API
      const response = await fetch(
        `https://graph.facebook.com/v18.0/${broadcast.phoneNumber.phoneNumberId}/messages`,
        {
          method: 'POST',
          headers: {
            'Authorization': `Bearer ${broadcast.phoneNumber.accessToken}`,
            'Content-Type': 'application/json'
          },
          body: JSON.stringify({
            messaging_product: 'whatsapp',
            to: recipient.phoneNumber,
            type: 'template',
            template: {
              name: broadcast.templateName,
              language: { code: broadcast.templateLang },
              components: broadcast.templateParams
            }
          })
        }
      );

      const data = await response.json();

      if (response.ok) {
        // Actualizar recipient
        await prisma.broadcastRecipient.update({
          where: { id: recipientId },
          data: {
            status: 'sent',
            messageId: data.messages[0].id,
            sentAt: new Date()
          }
        });

        // Actualizar broadcast stats
        await prisma.broadcast.update({
          where: { id: broadcastId },
          data: {
            sentCount: { increment: 1 }
          }
        });

      } else {
        throw new Error(data.error?.message || 'Send failed');
      }

    } catch (error) {
      // Actualizar recipient como failed
      await prisma.broadcastRecipient.update({
        where: { id: recipientId },
        data: {
          status: 'failed',
          error: error.message
        }
      });

      // Actualizar broadcast stats
      await prisma.broadcast.update({
        where: { id: broadcastId },
        data: {
          failedCount: { increment: 1 }
        }
      });

      throw error;
    }
  },
  {
    connection: { /* redis */ },
    concurrency: 5,  // Max 5 mensajes concurrentes
    limiter: {
      max: 20,  // Max 20 mensajes
      duration: 1000  // Por segundo
    }
  }
);
```

---

## Security & Authentication

### API Key Management

```typescript
// utils/api-keys.ts
import crypto from 'crypto';

export function generateApiKey(): string {
  const prefix = 'kp';  // Kapso prefix
  const random = crypto.randomBytes(24).toString('base64url');
  return `${prefix}_${random}`;
}

export function generateWebhookSecret(): string {
  const prefix = 'whsec';
  const random = crypto.randomBytes(32).toString('base64url');
  return `${prefix}_${random}`;
}

// Crear proyecto
async function createProject(name: string) {
  const apiKey = generateApiKey();

  const project = await prisma.project.create({
    data: {
      name,
      slug: slugify(name),
      apiKey
    }
  });

  return project;
}
```

### Rate Limiting

```typescript
// middleware/rate-limit.ts
import { RateLimiterRedis } from 'rate-limiter-flexible';
import Redis from 'ioredis';

const redis = new Redis({
  host: process.env.REDIS_HOST,
  port: parseInt(process.env.REDIS_PORT!)
});

const rateLimiter = new RateLimiterRedis({
  storeClient: redis,
  keyPrefix: 'rl',
  points: 100,  // Requests
  duration: 60  // Per 60 seconds
});

export async function rateLimitMiddleware(
  req: TenantRequest,
  res: Response,
  next: NextFunction
) {
  const { project } = req;

  try {
    await rateLimiter.consume(project!.id);
    next();
  } catch (error) {
    res.status(429).json({
      error: 'Too many requests',
      retryAfter: error.msBeforeNext / 1000
    });
  }
}
```

---

## Deployment

### Docker Compose (Development)

```yaml
# docker-compose.yml
version: '3.8'

services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: kapso
      POSTGRES_USER: kapso
      POSTGRES_PASSWORD: secret
    ports:
      - '5432:5432'
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7
    ports:
      - '6379:6379'
    volumes:
      - redis_data:/data

  app:
    build: .
    ports:
      - '3000:3000'
    environment:
      DATABASE_URL: postgresql://kapso:secret@postgres:5432/kapso
      REDIS_HOST: redis
      REDIS_PORT: 6379
    depends_on:
      - postgres
      - redis

volumes:
  postgres_data:
  redis_data:
```

### Production Checklist

```bash
# 1. Database
- ✅ Connection pooling (PgBouncer)
- ✅ Read replicas para queries
- ✅ Automated backups
- ✅ SSL/TLS enabled

# 2. Redis
- ✅ Persistence enabled (AOF)
- ✅ Clustering para HA
- ✅ Monitoring

# 3. Application
- ✅ Multiple instances (horizontal scaling)
- ✅ Load balancer
- ✅ Health checks
- ✅ Graceful shutdown

# 4. Security
- ✅ HTTPS only
- ✅ API key rotation policy
- ✅ Webhook secret rotation
- ✅ Rate limiting
- ✅ DDoS protection
- ✅ CORS configuration

# 5. Monitoring
- ✅ Error tracking (Sentry)
- ✅ Logging (structured JSON)
- ✅ Metrics (Prometheus)
- ✅ Alerts (PagerDuty, Slack)
- ✅ Uptime monitoring

# 6. Compliance
- ✅ GDPR compliance
- ✅ Data encryption at rest
- ✅ Audit logs
- ✅ Terms of Service
- ✅ Privacy Policy
```

---

## Monetización

### Pricing Tiers

```typescript
// Ejemplo de pricing structure
const pricingTiers = {
  free: {
    name: 'Free',
    price: 0,
    limits: {
      messages: 1000,  // Por mes
      phoneNumbers: 1,
      webhooks: 2,
      broadcasts: 0,
      support: 'community'
    }
  },
  starter: {
    name: 'Starter',
    price: 29,  // USD/mes
    limits: {
      messages: 10000,
      phoneNumbers: 3,
      webhooks: 10,
      broadcasts: 'unlimited',
      support: 'email'
    }
  },
  pro: {
    name: 'Pro',
    price: 99,
    limits: {
      messages: 50000,
      phoneNumbers: 10,
      webhooks: 'unlimited',
      broadcasts: 'unlimited',
      workflows: 'unlimited',
      support: 'priority'
    }
  },
  enterprise: {
    name: 'Enterprise',
    price: 'custom',
    limits: {
      messages: 'unlimited',
      phoneNumbers: 'unlimited',
      webhooks: 'unlimited',
      broadcasts: 'unlimited',
      workflows: 'unlimited',
      support: 'dedicated',
      sla: true,
      whiteLabel: true
    }
  }
};
```

### Usage Tracking

```typescript
// Trackear uso
async function trackMessageSent(projectId: string) {
  const today = new Date().toISOString().split('T')[0];

  await prisma.$executeRaw`
    INSERT INTO usage_tracking (project_id, date, metric, value)
    VALUES (${projectId}, ${today}, 'messages_sent', 1)
    ON CONFLICT (project_id, date, metric)
    DO UPDATE SET value = usage_tracking.value + 1
  `;
}

// Verificar límites
async function checkMessageLimit(projectId: string): Promise<boolean> {
  const project = await prisma.project.findUnique({
    where: { id: projectId },
    include: { subscription: true }
  });

  const tier = pricingTiers[project.subscription.tier];
  const usage = await getMonthlyUsage(projectId, 'messages_sent');

  return usage < tier.limits.messages;
}
```

### Integraciones de Pago

```typescript
// Stripe integration
import Stripe from 'stripe';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

// Crear checkout session
async function createCheckoutSession(projectId: string, tier: string) {
  const session = await stripe.checkout.sessions.create({
    mode: 'subscription',
    payment_method_types: ['card'],
    line_items: [
      {
        price: STRIPE_PRICE_IDS[tier],
        quantity: 1
      }
    ],
    metadata: {
      projectId
    },
    success_url: `${process.env.APP_URL}/dashboard?success=true`,
    cancel_url: `${process.env.APP_URL}/pricing?canceled=true`
  });

  return session;
}

// Webhook de Stripe
app.post('/webhooks/stripe',
  express.raw({ type: 'application/json' }),
  async (req, res) => {
    const sig = req.headers['stripe-signature'];

    try {
      const event = stripe.webhooks.constructEvent(
        req.body,
        sig,
        process.env.STRIPE_WEBHOOK_SECRET!
      );

      if (event.type === 'checkout.session.completed') {
        const session = event.data.object;
        await activateSubscription(session.metadata.projectId, session.subscription);
      }

      if (event.type === 'invoice.payment_failed') {
        const invoice = event.data.object;
        await handlePaymentFailure(invoice.subscription);
      }

      res.sendStatus(200);
    } catch (error) {
      res.status(400).send(`Webhook error: ${error.message}`);
    }
  }
);
```

---

## Recursos y Próximos Pasos

### Implementación Fase por Fase

**Fase 1: MVP (2-4 semanas)**
- ✅ Customer management
- ✅ WhatsApp proxy básico
- ✅ Message storage
- ✅ Dashboard básico

**Fase 2: Core Features (2-3 semanas)**
- ✅ Webhook system completo
- ✅ Media storage
- ✅ Broadcast engine
- ✅ Analytics básico

**Fase 3: Advanced (3-4 semanas)**
- ✅ Workflow automation
- ✅ Flow support
- ✅ Team collaboration
- ✅ Advanced analytics

**Fase 4: Scale (Ongoing)**
- ✅ Performance optimization
- ✅ Advanced security
- ✅ Compliance features
- ✅ Enterprise features

### Tools Recomendadas

- **Diseño**: Figma, shadcn/ui
- **Backend**: Prisma Studio, Postman
- **Database**: pgAdmin, TablePlus
- **Monitoring**: Sentry, Axiom, Grafana
- **Deploy**: Vercel, Railway, AWS
- **Docs**: Mintlify (como Kapso)
