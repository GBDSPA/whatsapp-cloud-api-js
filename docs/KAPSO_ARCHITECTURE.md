# Arquitectura Completa de Kapso

## Índice
1. [Visión General](#visión-general)
2. [Arquitectura del Sistema](#arquitectura-del-sistema)
3. [Componentes Principales](#componentes-principales)
4. [Flujo de Datos](#flujo-de-datos)
5. [Infraestructura Técnica](#infraestructura-técnica)

---

## Visión General

**Kapso** es una plataforma SaaS multi-tenant que proporciona una capa de abstracción y servicios adicionales sobre la WhatsApp Cloud API de Meta. La plataforma permite a las empresas integrar WhatsApp en sus aplicaciones sin necesidad de configurar directamente con Meta, además de proporcionar funcionalidades adicionales como almacenamiento de mensajes, workflows automatizados, y gestión de clientes.

### Propuesta de Valor Principal

1. **Onboarding rápido**: Conectar un número de WhatsApp en ~2 minutos vs ~1 hora con Meta directamente
2. **Multi-tenancy**: Gestionar miles de clientes de forma aislada y segura
3. **Almacenamiento y consulta**: Persistencia de conversaciones, mensajes y contactos
4. **Webhooks mejorados**: Sistema de eventos enriquecidos con buffering y reintentos
5. **Automatización**: Workflows visuales y agentes de IA
6. **Broadcasts**: Sistema de mensajería masiva con plantillas
7. **Proxy inteligente**: Enriquecimiento de respuestas de Meta con datos adicionales

---

## Arquitectura del Sistema

### Capas Arquitectónicas

```
┌─────────────────────────────────────────────────────────────┐
│                    CAPA DE PRESENTACIÓN                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Dashboard   │  │ Docs Portal  │  │ Setup Links  │      │
│  │  (Next.js)   │  │ (Mintlify)   │  │   (Hosted)   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                      CAPA DE API                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ Platform API │  │ WhatsApp API │  │  Legacy API  │      │
│  │   (REST)     │  │ Proxy (REST) │  │    (REST)    │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│         ↓                  ↓                  ↓             │
│  ┌──────────────────────────────────────────────────┐      │
│  │         Authentication & Authorization           │      │
│  │    (API Keys, Bearer Tokens, Multi-tenant)       │      │
│  └──────────────────────────────────────────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                   CAPA DE SERVICIOS                         │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐             │
│  │  Customer  │ │  Webhook   │ │ Broadcast  │             │
│  │ Management │ │   System   │ │   Engine   │             │
│  └────────────┘ └────────────┘ └────────────┘             │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐             │
│  │  Workflow  │ │   Media    │ │ Connection │             │
│  │   Engine   │ │  Storage   │ │   Health   │             │
│  └────────────┘ └────────────┘ └────────────┘             │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                  CAPA DE INTEGRACIÓN                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Meta Graph  │  │   Supabase   │  │  Serverless  │      │
│  │  API Client  │  │  Integration │  │  Functions   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                   CAPA DE DATOS                             │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐             │
│  │ PostgreSQL │ │   Redis    │ │   S3/Blob  │             │
│  │ (Primary)  │ │  (Cache)   │ │  (Media)   │             │
│  └────────────┘ └────────────┘ └────────────┘             │
└─────────────────────────────────────────────────────────────┘
```

---

## Componentes Principales

### 1. Sistema de Proxy WhatsApp

**Función**: Interceptar y enriquecer todas las llamadas a Meta Graph API

**Características clave**:
- Ruteo transparente a Meta Graph API
- Inyección automática de credenciales del cliente
- Enriquecimiento de respuestas con datos de Kapso vía `fields=kapso(...)`
- Validación y normalización de payloads
- Rate limiting y throttling por cliente
- Logging y telemetría de todas las operaciones

**Endpoints principales**:
```
POST   /meta/whatsapp/{phone_number_id}/messages
GET    /meta/whatsapp/{media_id}
DELETE /meta/whatsapp/{media_id}
POST   /meta/whatsapp/{phone_number_id}/media
GET    /meta/whatsapp/{waba_id}/message_templates
POST   /meta/whatsapp/{waba_id}/message_templates
```

**Enriquecimientos Kapso**:
- `kapso.media_url`: URLs directas para media (sin autenticación temporal)
- `kapso.flow_response`: Datos de respuesta de WhatsApp Flows
- `kapso.flow_token`: Tokens de Flow para continuación
- `kapso.content`: Payload original completo del mensaje
- `kapso.direction`: `"inbound"` o `"outbound"`
- `kapso.source`: `"smb_message_echo"` para mensajes iniciados por el negocio

### 2. Customer Management System

**Función**: Gestión multi-tenant de clientes y sus recursos

**Modelo de datos**:
```typescript
interface Customer {
  id: string;
  projectId: string;
  name?: string;
  email?: string;
  metadata?: Record<string, any>;
  createdAt: string;
  updatedAt: string;
}

interface PhoneNumber {
  id: string;
  customerId: string;
  phoneNumberId: string;  // Meta's phone number ID
  displayNumber: string;  // E.164 format
  status: 'connected' | 'disconnected' | 'pending';
  verifiedName?: string;
  qualityRating?: 'GREEN' | 'YELLOW' | 'RED';
  throughputLevel?: string;
  lastHealthCheck?: string;
  metadata?: Record<string, any>;
}
```

**Operaciones API**:
- `GET /customers` - Listar clientes (más reciente primero)
- `POST /customers` - Crear nuevo cliente
- `GET /customers/{customer_id}` - Obtener detalles
- `PATCH /customers/{customer_id}` - Actualizar cliente
- `DELETE /customers/{customer_id}` - Eliminar cliente

**Setup Links** (Onboarding):
```typescript
interface SetupLink {
  url: string;
  customerId: string;
  expiresAt?: string;
  metadata?: {
    allowPhoneNumberProvisioning?: boolean;
    redirectUrl?: string;
  };
}
```

**Flujo de onboarding**:
1. API crea un setup link para un cliente
2. Cliente completa Meta Embedded Signup vía el link
3. Kapso detecta la conexión exitosa
4. Webhook notifica: `customer.whatsapp.connected`
5. Cliente queda listo para enviar mensajes

### 3. Storage & Query System

**Función**: Persistencia y consulta de datos de WhatsApp

**Entidades almacenadas**:

#### Conversations
```typescript
interface Conversation {
  id: string;
  phoneNumberId: string;
  customerId: string;
  waId: string;  // WhatsApp ID del contacto
  status: 'active' | 'ended' | 'archived';
  lastMessageAt: string;
  lastMessagePreview?: string;
  metadata?: Record<string, any>;
  createdAt: string;
  updatedAt: string;
}
```

API:
- `GET /conversations` - Listar conversaciones
- `GET /conversations/{id}` - Obtener detalles
- `PATCH /conversations/{id}` - Actualizar status/metadata

#### Messages
```typescript
interface Message {
  id: string;           // WAMID de Meta
  conversationId: string;
  phoneNumberId: string;
  from: string;
  to: string;
  type: 'text' | 'image' | 'video' | 'audio' | 'document' |
        'location' | 'contacts' | 'interactive' | 'template' |
        'reaction' | 'sticker';
  timestamp: string;

  // Type-specific content
  text?: { body: string };
  image?: { id?: string; link?: string; caption?: string };
  // ... otros tipos

  // Kapso enrichments
  kapso?: {
    direction: 'inbound' | 'outbound';
    mediaUrl?: string;
    content?: any;  // Original payload
    flowResponse?: any;
    flowToken?: string;
    source?: string;
  };
}
```

API:
- `GET /messages` - Consultar mensajes (filtros: phoneNumberId, direction, since, until)
- `GET /conversations/{id}/messages` - Mensajes de una conversación
- Soporte para paginación con cursors (before/after)

#### Contacts
```typescript
interface Contact {
  id: string;
  phoneNumberId: string;
  customerId?: string;
  waId: string;
  name?: string;
  profilePictureUrl?: string;
  metadata?: {
    tags?: string[];
    source?: string;
    customFields?: Record<string, any>;
  };
  createdAt: string;
  updatedAt: string;
}
```

API:
- `GET /contacts` - Listar contactos
- `GET /contacts/{wa_id}` - Obtener contacto
- `PATCH /contacts/{wa_id}` - Actualizar metadata

#### Calls (Voice)
```typescript
interface Call {
  id: string;
  phoneNumberId: string;
  from: string;
  to: string;
  direction: 'INBOUND' | 'OUTBOUND';
  status: 'initiated' | 'ringing' | 'answered' | 'ended' | 'missed';
  duration?: number;  // segundos
  timestamp: string;
  metadata?: Record<string, any>;
}
```

API:
- `GET /calls` - Listar llamadas
- `GET /calls/{id}` - Obtener detalles
- `POST /calls` - Iniciar llamada

### 4. Webhook System

**Arquitectura de webhooks de dos niveles**:

#### Project Webhooks
**Alcance**: A nivel de proyecto/cuenta
**Eventos**:
- `customer.whatsapp.connected` - Cliente conectó WhatsApp
- `customer.whatsapp.disconnected` - Cliente desconectó
- `phone_number.health.degraded` - Salud del número deteriorada
- `phone_number.quality_rating.changed` - Cambio en rating de calidad

#### WhatsApp Webhooks
**Alcance**: Por número de teléfono
**Eventos principales**:
- `messages.received` - Mensaje entrante
- `messages.sent` - Mensaje enviado (echo)
- `messages.delivered` - Confirmación de entrega
- `messages.read` - Confirmación de lectura
- `messages.failed` - Fallo en envío
- `conversation.started` - Nueva conversación
- `conversation.inactive` - Conversación inactiva (24h)
- `contact.updated` - Cambio en información de contacto
- `call.received` - Llamada entrante

**Configuración de webhook**:
```typescript
interface WebhookConfig {
  url: string;
  events: string[];  // Lista de eventos suscritos
  secret: string;    // Para firma HMAC
  active: boolean;
  buffering?: {
    enabled: boolean;
    maxSize: number;      // Ej: 100 mensajes
    maxWaitSeconds: number;  // Ej: 30 segundos
  };
}
```

**Headers de webhook**:
```
X-Webhook-Event: messages.received
X-Webhook-Signature: sha256=abc123...
X-Idempotency-Key: uuid-v4
X-Webhook-Payload-Version: v2
Content-Type: application/json

// Si es batched:
X-Webhook-Batch: true
X-Batch-Size: 25
```

**Política de reintentos**:
1. Intento inicial
2. Reintento a los 10 segundos (si falla)
3. Reintento a los 40 segundos
4. Reintento a los 90 segundos
5. Si está batcheado, fallback a envío individual (~2.5 min total)

**Verificación de firma**:
```javascript
const crypto = require('crypto');

function verifyWebhookSignature(payload, signature, secret) {
  const expectedSignature = crypto
    .createHmac('sha256', secret)
    .update(JSON.stringify(payload))
    .digest('hex');

  const expected = `sha256=${expectedSignature}`;

  // Usar timingSafeEqual para prevenir timing attacks
  return crypto.timingSafeEqual(
    Buffer.from(signature),
    Buffer.from(expected)
  );
}
```

**Buffering de mensajes**:
- Agrupa mensajes de alto volumen antes de enviar
- Configurable por webhook
- Reduce carga en el servidor del cliente
- Útil para picos de tráfico (ej: broadcasts)

### 5. Broadcast System

**Función**: Envío masivo de mensajes template a múltiples destinatarios

**Flujo de trabajo**:
```
1. Crear broadcast (draft)
2. Agregar destinatarios (batch)
3. Enviar broadcast
4. Trackear estado por destinatario
```

**Modelo de datos**:
```typescript
interface Broadcast {
  id: string;
  phoneNumberId: string;
  customerId?: string;
  templateName: string;
  templateLanguage: string;
  status: 'draft' | 'sending' | 'completed' | 'failed';
  totalRecipients: number;
  sentCount: number;
  deliveredCount: number;
  readCount: number;
  failedCount: number;
  createdAt: string;
  sentAt?: string;
  completedAt?: string;
}

interface BroadcastRecipient {
  id: string;
  broadcastId: string;
  phoneNumber: string;
  status: 'pending' | 'sent' | 'delivered' | 'read' | 'failed';
  messageId?: string;  // WAMID de Meta
  error?: string;
  sentAt?: string;
  deliveredAt?: string;
  readAt?: string;
}
```

**API Endpoints**:
```
POST   /broadcasts                    # Crear broadcast
GET    /broadcasts                    # Listar broadcasts
GET    /broadcasts/{id}               # Obtener detalles
POST   /broadcasts/{id}/recipients    # Agregar destinatarios
GET    /broadcasts/{id}/recipients    # Listar destinatarios
POST   /broadcasts/{id}/send          # Enviar broadcast
```

**Ejemplo de creación**:
```typescript
// 1. Crear broadcast
const broadcast = await client.post('/broadcasts', {
  phoneNumberId: '123456789',
  templateName: 'weekly_promotion',
  templateLanguage: 'en_US',
  templateParams: {
    header: { type: 'image', image: { link: 'https://...' } },
    body: [
      { type: 'text', text: 'John' },  // {{1}}
      { type: 'text', text: '20%' }    // {{2}}
    ]
  }
});

// 2. Agregar destinatarios (soporte para batch)
await client.post(`/broadcasts/${broadcast.id}/recipients`, {
  recipients: [
    { phoneNumber: '+15551234567' },
    { phoneNumber: '+15559876543' },
    // ... hasta 1000 por batch
  ]
});

// 3. Enviar
await client.post(`/broadcasts/${broadcast.id}/send`);
```

**Características de implementación**:
- Rate limiting automático según limits de Meta
- Retry automático para fallos temporales
- Webhooks de progreso
- Estadísticas en tiempo real
- Deduplicación de destinatarios

### 6. Workflow Automation System

**Función**: Automatización visual de interacciones de WhatsApp

**Componentes**:

#### Workflow Builder (Visual)
- Editor de nodos drag-and-drop
- Tipos de nodos disponibles:
  - **Message**: Enviar texto, template, interactivo
  - **Wait**: Esperar respuesta del usuario
  - **Decide**: Lógica condicional (if/else)
  - **AI Agent**: Ejecutar agente de IA
  - **Function**: Llamar función serverless
  - **Handoff**: Transferir a humano
  - **API Call**: Integrar con APIs externas
  - **Database**: Consultar/escribir en DB

#### Variables y Contexto
```typescript
interface WorkflowContext {
  customer: {
    name?: string;
    email?: string;
    customFields?: Record<string, any>;
  };
  conversation: {
    id: string;
    waId: string;
    history: Message[];
  };
  variables: Record<string, any>;  // Variables del workflow
}
```

#### Triggers
- **Inbound message**: Mensaje del usuario
- **Keyword match**: Detección de palabra clave
- **Template button**: Click en botón de template
- **Flow completion**: Finalización de Flow
- **Schedule**: Ejecución programada
- **Webhook**: Evento externo
- **API**: Inicio manual vía API

#### Ejemplo de workflow:
```yaml
name: "Customer Support"
trigger:
  type: "inbound_message"

nodes:
  - id: "welcome"
    type: "message"
    content:
      type: "interactive_buttons"
      body: "¿Cómo puedo ayudarte?"
      buttons:
        - id: "order", title: "Estado de pedido"
        - id: "support", title: "Soporte técnico"
        - id: "human", title: "Hablar con humano"

  - id: "wait_choice"
    type: "wait"
    timeout: 300  # 5 minutos

  - id: "decide_action"
    type: "decide"
    conditions:
      - if: "response.button_id == 'order'"
        goto: "check_order"
      - if: "response.button_id == 'support'"
        goto: "ai_agent"
      - if: "response.button_id == 'human'"
        goto: "handoff"

  - id: "check_order"
    type: "function"
    function: "check-order-status"
    inputs:
      customer_id: "{{customer.id}}"

  - id: "ai_agent"
    type: "ai_agent"
    agent: "support-bot"
    context: "{{conversation.history}}"

  - id: "handoff"
    type: "handoff"
    queue: "support-team"
```

**API de workflows**:
```
POST   /workflows                 # Crear workflow
GET    /workflows                 # Listar workflows
GET    /workflows/{id}            # Obtener workflow
PATCH  /workflows/{id}            # Actualizar workflow
DELETE /workflows/{id}            # Eliminar workflow
POST   /workflows/{id}/start      # Iniciar ejecución
POST   /workflows/{id}/resume     # Reanudar ejecución pausada
```

### 7. Media Storage & Management

**Función**: Gestión centralizada de archivos multimedia

**Flujo de media**:

#### Inbound (recibido):
1. Webhook de Meta incluye `media_id`
2. Kapso descarga automáticamente de Meta
3. Almacena en S3/Blob storage
4. Genera URL pública permanente
5. Asocia con mensaje en DB
6. Expone vía `kapso.media_url`

#### Outbound (enviado):
1. Cliente sube media vía `/media` endpoint
2. Kapso almacena y obtiene `media_id` de Meta
3. Cliente envía mensaje con `media_id`
4. Kapso espía el echo del mensaje enviado
5. Almacena copia del media enviado
6. Genera URL pública para histórico

**Ventajas**:
- URLs permanentes (Meta expiran en 5 días)
- No requiere autenticación para acceso
- Optimización de cache
- Backup automático
- Compatible con SSR (Server-Side Rendering)

**API**:
```typescript
// Upload
const media = await client.media.upload({
  phoneNumberId: '123',
  type: 'image',
  file: blob,
  fileName: 'photo.jpg'
});
// Returns: { id: 'meta-media-id' }

// Get metadata
const metadata = await client.media.get({
  mediaId: media.id,
  phoneNumberId: '123'  // Requerido en Kapso proxy
});

// Download (Kapso maneja auth automáticamente)
const bytes = await client.media.download({
  mediaId: media.id,
  phoneNumberId: '123'
});

// Delete
await client.media.delete({
  mediaId: media.id,
  phoneNumberId: '123'
});
```

### 8. Template Management

**Función**: Gestión de plantillas de WhatsApp aprobadas por Meta

**Características clave de Kapso**:
- Validación estricta antes de enviar a Meta
- Builder tipado para creación
- Soporte para todos los tipos de plantillas
- Versionado automático
- Cache de plantillas aprobadas

**Tipos de plantillas soportadas**:

#### 1. Simple Text
```typescript
{
  name: 'welcome_message',
  category: 'MARKETING',
  language: 'en_US',
  components: [
    {
      type: 'BODY',
      text: 'Welcome {{1}}! Use code {{2}} for 10% off.',
      example: { bodyText: [['John', 'SAVE10']] }
    }
  ]
}
```

#### 2. Named Parameters
```typescript
{
  name: 'order_confirmation',
  category: 'UTILITY',
  language: 'en_US',
  parameterFormat: 'NAMED',
  components: [
    {
      type: 'BODY',
      text: 'Hi {{customer_name}}, order {{order_id}} confirmed.',
      example: {
        bodyTextNamedParams: [
          { paramName: 'customer_name', example: 'Jane' },
          { paramName: 'order_id', example: 'ORD-123' }
        ]
      }
    }
  ]
}
```

#### 3. Con Headers
```typescript
// Tipos de header: TEXT, IMAGE, VIDEO, DOCUMENT, LOCATION
{
  components: [
    {
      type: 'HEADER',
      format: 'IMAGE',
      example: {
        headerHandle: ['https://example.com/header.jpg']
      }
    },
    {
      type: 'BODY',
      text: 'Check out our new product!'
    }
  ]
}
```

#### 4. Con Botones
```typescript
{
  components: [
    {
      type: 'BUTTONS',
      buttons: [
        {
          type: 'QUICK_REPLY',
          text: 'Yes, I agree'
        },
        {
          type: 'URL',
          text: 'View Details',
          url: 'https://example.com/product/{{1}}',
          example: ['SKU-123']
        },
        {
          type: 'PHONE_NUMBER',
          text: 'Call Us',
          phoneNumber: '+15551234567'
        }
      ]
    }
  ]
}
```

#### 5. Authentication (OTP)
```typescript
{
  name: 'auth_code',
  category: 'AUTHENTICATION',
  language: 'en_US',
  messageSendTtlSeconds: 60,
  components: [
    {
      type: 'BODY',
      addSecurityRecommendation: true
    },
    {
      type: 'FOOTER',
      codeExpirationMinutes: 10
    },
    {
      type: 'BUTTONS',
      buttons: [
        { type: 'OTP', otpType: 'COPY_CODE' }
      ]
    }
  ]
}
```

#### 6. Catalog/MPM
```typescript
{
  components: [
    {
      type: 'BODY',
      text: 'Browse our catalog'
    },
    {
      type: 'BUTTONS',
      buttons: [
        { type: 'CATALOG', text: 'View Products' }
      ]
    }
  ]
}
```

#### 7. WhatsApp Flows
```typescript
{
  components: [
    {
      type: 'BUTTONS',
      buttons: [
        {
          type: 'FLOW',
          text: 'Complete Survey',
          flowId: '123456789',
          flowAction: 'navigate'
        }
      ]
    }
  ]
}
```

**Envío de template con Kapso**:
```typescript
import { buildTemplateSendPayload } from '@kapso/whatsapp-cloud-api';

const template = buildTemplateSendPayload({
  name: 'order_confirmation',
  language: 'en_US',
  header: {
    type: 'image',
    image: { link: 'https://cdn.example/banner.jpg' }
  },
  body: [
    { type: 'text', text: 'Jane', parameterName: 'customerName' },
    { type: 'text', text: 'ORD-123', parameterName: 'orderId' }
  ],
  buttons: [
    {
      type: 'button',
      subType: 'url',
      index: 0,
      parameters: [{ type: 'text', text: 'ORD-123' }]
    }
  ]
});

await client.messages.sendTemplate({
  phoneNumberId: '123',
  to: '+15551234567',
  template
});
```

---

## Flujo de Datos

### Flujo de Mensaje Outbound

```
Cliente → Kapso API → Validación → Meta Graph API
                ↓
         Store en DB
                ↓
         Webhook echo ← Meta
                ↓
         Enriquecimiento
                ↓
         Actualizar DB
                ↓
         Webhook cliente (opcional)
```

### Flujo de Mensaje Inbound

```
WhatsApp → Meta → Webhook Kapso
                      ↓
               Normalización
                      ↓
                Store en DB
                      ↓
              Download media (si aplica)
                      ↓
              Store media → S3
                      ↓
         Webhook buffered → Cliente
                      ↓
         Workflow trigger (si aplica)
```

### Flujo de Broadcast

```
Cliente → POST /broadcasts (draft)
            ↓
         POST /recipients (batch)
            ↓
         POST /send
            ↓
    Broadcast Engine procesa cola
            ↓
    Rate limiting + retry logic
            ↓
    Envío secuencial a Meta
            ↓
    Actualizar status por destinatario
            ↓
    Webhooks de progreso
            ↓
    Completado
```

---

## Infraestructura Técnica

### Stack Tecnológico

**Frontend**:
- Next.js (App Router)
- TypeScript
- Mintlify (documentación)
- Tailwind CSS

**Backend**:
- Node.js / TypeScript
- Express.js (API server)
- PostgreSQL (base de datos principal)
- Redis (cache, queues)
- S3 / Azure Blob (media storage)

**Infraestructura**:
- Serverless functions (Edge/Lambda)
- CDN para media
- Load balancers
- Auto-scaling

**Observabilidad**:
- Logging estructurado
- Métricas de rendimiento
- Alertas automáticas
- Tracing distribuido

### Seguridad

**Autenticación**:
- API Keys (X-API-Key header)
- Bearer Tokens (OAuth-style)
- HMAC signatures para webhooks

**Autorización**:
- Multi-tenant isolation estricta
- RBAC (Role-Based Access Control)
- Scopes por API key

**Datos**:
- Encriptación en tránsito (TLS 1.3)
- Encriptación en reposo
- PII sanitization en logs
- GDPR compliance

**Rate Limiting**:
- Por API key
- Por endpoint
- Ventanas deslizantes
- Quotas configurables

### Escalabilidad

**Horizontal**:
- API servers stateless
- Database read replicas
- Media CDN distribution
- Queue-based async processing

**Vertical**:
- Database connection pooling
- Redis clustering
- Efficient indexing

**Optimizaciones**:
- GraphQL batching (Meta API)
- Webhook buffering
- Media lazy loading
- Cursor-based pagination

---

## Integración con Terceros

### Supabase
- Backup automático de mensajes
- Realtime subscriptions
- Functions para procesamiento

### Cloudflare Workers
- Edge functions para webhooks
- KV storage para cache
- Durable Objects para state

### Make.com / Zapier
- 2,700+ integraciones
- Triggers de WhatsApp events
- Actions para enviar mensajes

### Voice Agents
- Integración con proveedores VoIP
- Voice-to-text
- Text-to-voice
- Call recording

---

## Modelo de Negocio

### Planes típicos de SaaS similar:

**Free Tier**:
- 1,000 mensajes/mes
- 1 número de WhatsApp
- Webhooks básicos
- Soporte comunidad

**Starter** ($29/mes):
- 10,000 mensajes/mes
- 3 números
- Webhooks avanzados
- Email support

**Pro** ($99/mes):
- 50,000 mensajes/mes
- 10 números
- Workflows ilimitados
- Broadcasts
- Priority support

**Enterprise** (Custom):
- Mensajes ilimitados
- Números ilimitados
- SLA garantizado
- Dedicated support
- White-label
- On-premise option

### Métricas clave:
- MAU (Monthly Active Users)
- Mensajes enviados/recibidos
- Template approval rate
- Webhook delivery success rate
- Media storage utilizado
- API uptime %
