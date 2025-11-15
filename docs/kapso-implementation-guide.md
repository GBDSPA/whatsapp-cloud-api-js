# Guía de Implementación: Sistema Completo con Kapso

Esta guía te llevará paso a paso para implementar un sistema completo de WhatsApp Business usando Kapso, desde la configuración inicial hasta el deployment en producción.

## Tabla de Contenidos

1. [Requisitos Previos](#requisitos-previos)
2. [Setup Inicial](#setup-inicial)
3. [Arquitectura del Proyecto](#arquitectura-del-proyecto)
4. [Implementación Backend](#implementación-backend)
5. [Webhooks y Eventos](#webhooks-y-eventos)
6. [Sistema de Gestión](#sistema-de-gestión)
7. [Testing](#testing)
8. [Deployment](#deployment)
9. [Monitoreo y Logging](#monitoreo-y-logging)
10. [Escalabilidad](#escalabilidad)

---

## Requisitos Previos

### 1. Cuenta Kapso

1. Regístrate en [https://kapso.ai](https://kapso.ai)
2. Crea un nuevo proyecto
3. Obtén tu API Key desde el dashboard
4. Provisiona un número de WhatsApp (toma ~2 minutos)
5. Anota tu `PHONE_NUMBER_ID` y `WABA_ID`

### 2. Entorno de Desarrollo

```bash
# Node.js 18+
node --version  # v18.0.0 o superior

# npm o pnpm
npm --version
```

### 3. Herramientas Recomendadas

- **VS Code** con extensiones TypeScript
- **Postman** o **Insomnia** para testing de APIs
- **ngrok** para webhooks en desarrollo local
- **Docker** para deployment (opcional)

---

## Setup Inicial

### Paso 1: Crear Proyecto

```bash
mkdir whatsapp-system
cd whatsapp-system
npm init -y
```

### Paso 2: Instalar Dependencias

```bash
# SDK de WhatsApp
npm install @kapso/whatsapp-cloud-api

# Framework web (Express)
npm install express
npm install @types/express --save-dev

# Validación
npm install zod

# Utilidades
npm install dotenv
npm install winston  # logging
npm install node-cache  # caching
npm install p-queue  # rate limiting

# Development
npm install -D typescript @types/node tsx nodemon
npm install -D vitest  # testing
```

### Paso 3: Configurar TypeScript

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "commonjs",
    "lib": ["ES2022"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

### Paso 4: Variables de Entorno

```env
# .env
NODE_ENV=development

# Kapso
KAPSO_API_KEY=your_kapso_api_key_here
KAPSO_BASE_URL=https://api.kapso.ai/meta/whatsapp

# WhatsApp
PHONE_NUMBER_ID=your_phone_number_id
WABA_ID=your_waba_id

# Server
PORT=3000
WEBHOOK_VERIFY_TOKEN=your_random_secret_token

# Meta (si usas webhooks directos de Meta)
META_APP_SECRET=your_meta_app_secret

# Database (opcional, para guardar logs localmente)
DATABASE_URL=postgresql://user:password@localhost:5432/whatsapp_db
```

### Paso 5: Scripts package.json

```json
{
  "scripts": {
    "dev": "tsx watch src/index.ts",
    "build": "tsc",
    "start": "node dist/index.js",
    "test": "vitest",
    "lint": "eslint src --ext .ts"
  }
}
```

---

## Arquitectura del Proyecto

### Estructura de Carpetas

```
whatsapp-system/
├── src/
│   ├── config/
│   │   ├── client.ts          # Cliente de WhatsApp
│   │   ├── logger.ts          # Winston logger
│   │   └── cache.ts           # Node-cache config
│   ├── services/
│   │   ├── messages.service.ts    # Lógica de mensajes
│   │   ├── conversations.service.ts  # Gestión conversaciones
│   │   ├── contacts.service.ts    # Gestión contactos
│   │   └── templates.service.ts   # Gestión templates
│   ├── webhooks/
│   │   ├── handler.ts         # Webhook handler principal
│   │   └── processors/
│   │       ├── message.processor.ts
│   │       ├── status.processor.ts
│   │       └── call.processor.ts
│   ├── routes/
│   │   ├── webhook.routes.ts  # Rutas webhooks
│   │   ├── messages.routes.ts # API mensajes
│   │   └── admin.routes.ts    # API admin
│   ├── middleware/
│   │   ├── auth.ts           # Autenticación
│   │   ├── validation.ts     # Validación requests
│   │   └── errorHandler.ts   # Manejo errores
│   ├── types/
│   │   └── index.ts          # Types personalizados
│   ├── utils/
│   │   ├── phone.ts          # Validación números
│   │   └── retry.ts          # Retry logic
│   └── index.ts              # Entry point
├── tests/
│   ├── services/
│   └── webhooks/
├── .env
├── .env.example
├── tsconfig.json
├── package.json
└── README.md
```

---

## Implementación Backend

### 1. Cliente de WhatsApp (src/config/client.ts)

```typescript
import { WhatsAppClient } from "@kapso/whatsapp-cloud-api";
import { config } from "dotenv";

config();

if (!process.env.KAPSO_API_KEY) {
  throw new Error("KAPSO_API_KEY is required");
}

if (!process.env.PHONE_NUMBER_ID) {
  throw new Error("PHONE_NUMBER_ID is required");
}

export const whatsappClient = new WhatsAppClient({
  baseUrl: process.env.KAPSO_BASE_URL!,
  kapsoApiKey: process.env.KAPSO_API_KEY!,
});

export const PHONE_NUMBER_ID = process.env.PHONE_NUMBER_ID!;
export const WABA_ID = process.env.WABA_ID!;

// Verificar conexión
if (!whatsappClient.isKapsoProxy()) {
  throw new Error("Client is not using Kapso proxy");
}

console.log("✅ WhatsApp client initialized with Kapso proxy");
```

### 2. Logger (src/config/logger.ts)

```typescript
import winston from "winston";

export const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || "info",
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  defaultMeta: { service: "whatsapp-system" },
  transports: [
    new winston.transports.File({
      filename: "logs/error.log",
      level: "error",
    }),
    new winston.transports.File({ filename: "logs/combined.log" }),
  ],
});

if (process.env.NODE_ENV !== "production") {
  logger.add(
    new winston.transports.Console({
      format: winston.format.combine(
        winston.format.colorize(),
        winston.format.simple()
      ),
    })
  );
}
```

### 3. Cache (src/config/cache.ts)

```typescript
import NodeCache from "node-cache";

// Cache con TTL de 5 minutos
export const cache = new NodeCache({
  stdTTL: 300,
  checkperiod: 60,
  useClones: false,
});

export const CacheKeys = {
  conversation: (id: string) => `conversation:${id}`,
  contact: (waId: string) => `contact:${waId}`,
  messages: (conversationId: string) => `messages:${conversationId}`,
  templates: () => "templates:list",
} as const;
```

### 4. Service: Messages (src/services/messages.service.ts)

```typescript
import { whatsappClient, PHONE_NUMBER_ID } from "../config/client";
import { logger } from "../config/logger";
import { buildKapsoMessageFields } from "@kapso/whatsapp-cloud-api";
import { retryWithBackoff } from "../utils/retry";
import { cache, CacheKeys } from "../config/cache";

export class MessagesService {
  /**
   * Enviar mensaje de texto
   */
  async sendText(to: string, body: string) {
    logger.info("Sending text message", { to, bodyLength: body.length });

    return retryWithBackoff(async () => {
      return await whatsappClient.messages.sendText({
        phoneNumberId: PHONE_NUMBER_ID,
        to,
        body,
      });
    });
  }

  /**
   * Enviar imagen
   */
  async sendImage(to: string, imageUrl: string, caption?: string) {
    logger.info("Sending image", { to, imageUrl });

    return retryWithBackoff(async () => {
      return await whatsappClient.messages.sendImage({
        phoneNumberId: PHONE_NUMBER_ID,
        to,
        image: { link: imageUrl, caption },
      });
    });
  }

  /**
   * Enviar botones interactivos
   */
  async sendButtons(
    to: string,
    bodyText: string,
    buttons: Array<{ id: string; title: string }>
  ) {
    logger.info("Sending interactive buttons", { to, buttonCount: buttons.length });

    return retryWithBackoff(async () => {
      return await whatsappClient.messages.sendInteractiveButtons({
        phoneNumberId: PHONE_NUMBER_ID,
        to,
        bodyText,
        buttons,
      });
    });
  }

  /**
   * Marcar mensaje como leído
   */
  async markAsRead(messageId: string) {
    logger.info("Marking message as read", { messageId });

    return await whatsappClient.messages.markRead({
      phoneNumberId: PHONE_NUMBER_ID,
      messageId,
    });
  }

  /**
   * Obtener historial de mensajes de una conversación
   */
  async getConversationHistory(conversationId: string, limit = 100) {
    const cacheKey = CacheKeys.messages(conversationId);
    const cached = cache.get(cacheKey);

    if (cached) {
      logger.debug("Returning cached messages", { conversationId });
      return cached;
    }

    logger.info("Fetching conversation history", { conversationId, limit });

    const result = await whatsappClient.messages.listByConversation({
      phoneNumberId: PHONE_NUMBER_ID,
      conversationId,
      limit,
      fields: buildKapsoMessageFields(
        "media_url",
        "contact_name",
        "direction",
        "content"
      ),
    });

    cache.set(cacheKey, result, 60); // Cache por 1 minuto
    return result;
  }

  /**
   * Query de mensajes con filtros
   */
  async queryMessages(options: {
    direction?: "inbound" | "outbound";
    since?: string;
    until?: string;
    limit?: number;
  }) {
    logger.info("Querying messages", options);

    return await whatsappClient.messages.query({
      phoneNumberId: PHONE_NUMBER_ID,
      ...options,
      fields: buildKapsoMessageFields("direction", "contact_name", "media_url"),
    });
  }
}

export const messagesService = new MessagesService();
```

### 5. Service: Conversations (src/services/conversations.service.ts)

```typescript
import { whatsappClient, PHONE_NUMBER_ID } from "../config/client";
import { logger } from "../config/logger";
import { cache, CacheKeys } from "../config/cache";

export class ConversationsService {
  /**
   * Listar conversaciones activas
   */
  async getActiveConversations(limit = 100) {
    logger.info("Fetching active conversations", { limit });

    const result = await whatsappClient.conversations.list({
      phoneNumberId: PHONE_NUMBER_ID,
      status: "active",
      limit,
    });

    return result.data;
  }

  /**
   * Obtener conversación por ID
   */
  async getConversation(conversationId: string) {
    const cacheKey = CacheKeys.conversation(conversationId);
    const cached = cache.get(cacheKey);

    if (cached) {
      logger.debug("Returning cached conversation", { conversationId });
      return cached;
    }

    logger.info("Fetching conversation", { conversationId });

    const conversation = await whatsappClient.conversations.get({
      conversationId,
    });

    cache.set(cacheKey, conversation, 300); // 5 minutos
    return conversation;
  }

  /**
   * Asignar conversación a un agente
   */
  async assignToAgent(conversationId: string, agentId: string) {
    logger.info("Assigning conversation to agent", { conversationId, agentId });

    cache.del(CacheKeys.conversation(conversationId)); // Invalidar cache

    return await whatsappClient.conversations.updateStatus({
      conversationId,
      metadata: {
        assignedTo: agentId,
        assignedAt: new Date().toISOString(),
        status: "assigned",
      },
    });
  }

  /**
   * Cerrar conversación
   */
  async closeConversation(conversationId: string, resolution?: string) {
    logger.info("Closing conversation", { conversationId, resolution });

    cache.del(CacheKeys.conversation(conversationId));

    return await whatsappClient.conversations.updateStatus({
      conversationId,
      status: "ended",
      metadata: {
        closedAt: new Date().toISOString(),
        resolution: resolution || "completed",
      },
    });
  }

  /**
   * Agregar metadata a conversación
   */
  async updateMetadata(conversationId: string, metadata: Record<string, any>) {
    logger.info("Updating conversation metadata", { conversationId });

    cache.del(CacheKeys.conversation(conversationId));

    const current = await this.getConversation(conversationId);

    return await whatsappClient.conversations.updateStatus({
      conversationId,
      metadata: {
        ...current.metadata,
        ...metadata,
      },
    });
  }

  /**
   * Obtener métricas de conversaciones
   */
  async getMetrics() {
    logger.info("Calculating conversation metrics");

    const allConversations = await whatsappClient.conversations.list({
      phoneNumberId: PHONE_NUMBER_ID,
      limit: 1000,
    });

    const active = allConversations.data.filter((c) => c.status === "active");
    const ended = allConversations.data.filter((c) => c.status === "ended");

    return {
      total: allConversations.data.length,
      active: active.length,
      ended: ended.length,
      avgMessagesPerConversation:
        allConversations.data.reduce(
          (sum, c) => sum + (c.kapso?.messagesCount || 0),
          0
        ) / allConversations.data.length,
    };
  }
}

export const conversationsService = new ConversationsService();
```

### 6. Service: Contacts (src/services/contacts.service.ts)

```typescript
import { whatsappClient, PHONE_NUMBER_ID } from "../config/client";
import { logger } from "../config/logger";
import { cache, CacheKeys } from "../config/cache";

export class ContactsService {
  /**
   * Listar todos los contactos
   */
  async getAllContacts(limit = 1000) {
    logger.info("Fetching all contacts", { limit });

    const result = await whatsappClient.contacts.list({
      phoneNumberId: PHONE_NUMBER_ID,
      limit,
    });

    return result.data;
  }

  /**
   * Obtener contacto por WhatsApp ID
   */
  async getContact(waId: string) {
    const cacheKey = CacheKeys.contact(waId);
    const cached = cache.get(cacheKey);

    if (cached) {
      logger.debug("Returning cached contact", { waId });
      return cached;
    }

    logger.info("Fetching contact", { waId });

    const contact = await whatsappClient.contacts.get({
      phoneNumberId: PHONE_NUMBER_ID,
      waId,
    });

    cache.set(cacheKey, contact, 600); // 10 minutos
    return contact;
  }

  /**
   * Obtener contactos por customerId
   */
  async getContactsByCustomerId(customerId: string) {
    logger.info("Fetching contacts by customerId", { customerId });

    const result = await whatsappClient.contacts.list({
      phoneNumberId: PHONE_NUMBER_ID,
      customerId,
    });

    return result.data;
  }

  /**
   * Actualizar contacto
   */
  async updateContact(
    waId: string,
    data: {
      displayName?: string;
      metadata?: Record<string, any>;
    }
  ) {
    logger.info("Updating contact", { waId, data });

    cache.del(CacheKeys.contact(waId));

    return await whatsappClient.contacts.update({
      phoneNumberId: PHONE_NUMBER_ID,
      waId,
      ...data,
    });
  }

  /**
   * Marcar contacto como VIP
   */
  async markAsVIP(waId: string) {
    logger.info("Marking contact as VIP", { waId });

    const contact = await this.getContact(waId);

    const tags = contact.metadata?.tags || [];
    if (!tags.includes("vip")) {
      tags.push("vip");
    }

    return await this.updateContact(waId, {
      metadata: {
        ...contact.metadata,
        tags,
        vipSince: new Date().toISOString(),
      },
    });
  }

  /**
   * Agregar tags a contacto
   */
  async addTags(waId: string, newTags: string[]) {
    logger.info("Adding tags to contact", { waId, newTags });

    const contact = await this.getContact(waId);
    const existingTags = contact.metadata?.tags || [];
    const uniqueTags = Array.from(new Set([...existingTags, ...newTags]));

    return await this.updateContact(waId, {
      metadata: {
        ...contact.metadata,
        tags: uniqueTags,
      },
    });
  }

  /**
   * Obtener contactos VIP
   */
  async getVIPContacts() {
    logger.info("Fetching VIP contacts");

    const allContacts = await this.getAllContacts();

    return allContacts.filter((contact) =>
      contact.metadata?.tags?.includes("vip")
    );
  }
}

export const contactsService = new ContactsService();
```

---

## Webhooks y Eventos

### 1. Webhook Handler (src/webhooks/handler.ts)

```typescript
import { Request, Response } from "express";
import { normalizeWebhook, verifySignature } from "@kapso/whatsapp-cloud-api/server";
import { logger } from "../config/logger";
import { processMessage } from "./processors/message.processor";
import { processStatus } from "./processors/status.processor";
import { processCall } from "./processors/call.processor";

export async function handleWebhookVerification(req: Request, res: Response) {
  const mode = req.query["hub.mode"];
  const token = req.query["hub.verify_token"];
  const challenge = req.query["hub.challenge"];

  if (mode === "subscribe" && token === process.env.WEBHOOK_VERIFY_TOKEN) {
    logger.info("Webhook verified successfully");
    res.status(200).send(challenge);
  } else {
    logger.warn("Webhook verification failed");
    res.sendStatus(403);
  }
}

export async function handleWebhookEvent(req: Request, res: Response) {
  try {
    // Verificar firma (si usas Meta directo)
    if (process.env.META_APP_SECRET) {
      const signature = req.headers["x-hub-signature-256"] as string;
      const isValid = verifySignature({
        appSecret: process.env.META_APP_SECRET,
        rawBody: req.body,
        signatureHeader: signature,
      });

      if (!isValid) {
        logger.warn("Invalid webhook signature");
        return res.sendStatus(401);
      }
    }

    // Parsear payload
    const payload = typeof req.body === "string" ? JSON.parse(req.body) : req.body;

    // Normalizar con Kapso
    const events = normalizeWebhook(payload);

    logger.info("Webhook received", {
      messages: events.messages.length,
      statuses: events.statuses.length,
      calls: events.calls.length,
    });

    // Procesar eventos en paralelo
    await Promise.all([
      ...events.messages.map((msg) => processMessage(msg)),
      ...events.statuses.map((status) => processStatus(status)),
      ...events.calls.map((call) => processCall(call)),
    ]);

    res.sendStatus(200);
  } catch (error) {
    logger.error("Error processing webhook", { error });
    res.sendStatus(500);
  }
}
```

### 2. Message Processor (src/webhooks/processors/message.processor.ts)

```typescript
import { UnifiedMessage } from "@kapso/whatsapp-cloud-api";
import { logger } from "../../config/logger";
import { messagesService } from "../../services/messages.service";

export async function processMessage(message: UnifiedMessage) {
  logger.info("Processing message", {
    id: message.id,
    type: message.type,
    from: message.from,
    direction: message.kapso?.direction,
  });

  // Ignorar mensajes salientes
  if (message.kapso?.direction === "outbound") {
    return;
  }

  // Marcar como leído
  await messagesService.markAsRead(message.id);

  // Procesar según tipo
  switch (message.type) {
    case "text":
      await handleTextMessage(message);
      break;

    case "interactive":
      await handleInteractiveMessage(message);
      break;

    case "image":
    case "video":
    case "document":
      await handleMediaMessage(message);
      break;

    case "order":
      await handleOrderMessage(message);
      break;

    default:
      logger.warn("Unhandled message type", { type: message.type });
  }
}

async function handleTextMessage(message: UnifiedMessage) {
  const text = message.text?.body?.toLowerCase() || "";
  const from = message.from!;

  logger.info("Handling text message", { from, text });

  // Auto-respuestas simples
  if (text.includes("hola") || text.includes("hi")) {
    await messagesService.sendText(
      from,
      "¡Hola! ¿En qué puedo ayudarte hoy?"
    );
  } else if (text.includes("ayuda") || text.includes("help")) {
    await messagesService.sendButtons(from, "¿Qué necesitas?", [
      { id: "soporte", title: "Soporte Técnico" },
      { id: "ventas", title: "Ventas" },
      { id: "info", title: "Información" },
    ]);
  } else {
    // Mensaje genérico
    await messagesService.sendText(
      from,
      "Gracias por tu mensaje. Un agente se contactará contigo pronto."
    );
  }
}

async function handleInteractiveMessage(message: UnifiedMessage) {
  const from = message.from!;
  const interactive = message.interactive;

  logger.info("Handling interactive message", { from, interactive });

  if (interactive?.type === "button_reply") {
    const buttonId = (interactive as any).button_reply?.id;

    switch (buttonId) {
      case "soporte":
        await messagesService.sendText(
          from,
          "Te conectaré con soporte técnico..."
        );
        break;

      case "ventas":
        await messagesService.sendText(
          from,
          "Te conectaré con el equipo de ventas..."
        );
        break;

      case "info":
        await messagesService.sendText(
          from,
          "Aquí está la información que solicitaste..."
        );
        break;
    }
  }
}

async function handleMediaMessage(message: UnifiedMessage) {
  const from = message.from!;

  logger.info("Handling media message", {
    from,
    type: message.type,
    hasMediaUrl: !!message.kapso?.mediaUrl,
  });

  await messagesService.sendText(
    from,
    "Hemos recibido tu archivo. Lo revisaremos pronto."
  );
}

async function handleOrderMessage(message: UnifiedMessage) {
  const from = message.from!;
  const orderText = message.order?.orderText || message.kapso?.orderText;

  logger.info("Handling order message", { from, orderText });

  await messagesService.sendText(
    from,
    `Pedido recibido. Procesaremos tu orden lo antes posible.`
  );
}
```

### 3. Status Processor (src/webhooks/processors/status.processor.ts)

```typescript
import { logger } from "../../config/logger";

export async function processStatus(status: any) {
  logger.info("Processing status update", {
    id: status.id,
    status: status.status,
    recipient: status.recipientId,
  });

  switch (status.status) {
    case "sent":
      logger.debug("Message sent", { id: status.id });
      break;

    case "delivered":
      logger.debug("Message delivered", { id: status.id });
      break;

    case "read":
      logger.debug("Message read", { id: status.id });
      break;

    case "failed":
      logger.error("Message failed", {
        id: status.id,
        errors: status.errors,
      });
      // Aquí puedes agregar lógica de retry o notificación
      break;
  }
}
```

---

## Continuará...

Esta guía continúa en las siguientes secciones con:
- API Routes
- Testing
- Deployment
- Monitoring

¿Quieres que continúe con estas secciones?
