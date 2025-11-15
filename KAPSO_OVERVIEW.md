# Kapso - Overview Completo

## 📋 Resumen Ejecutivo

Este documento proporciona un overview completo de **Kapso**, la plataforma que extiende el WhatsApp Cloud API con funcionalidades empresariales avanzadas.

---

## 🎯 ¿Qué es Kapso?

Kapso es una **plataforma proxy** del WhatsApp Cloud API de Meta que ofrece:

1. **Setup ultrarrápido** (~2 minutos vs ~1 hora con Meta)
2. **Números WhatsApp provistos** (US, funciona globalmente)
3. **Almacenamiento y query** de mensajes, conversaciones y contactos
4. **Inbox empresarial** integrado
5. **Backup automático** a Supabase
6. **Multi-tenant** por diseño
7. **Extensiones propias** bajo la clave `kapso`

### Arquitectura

```
Tu App ──> Kapso API Proxy ──┬──> Meta WhatsApp API
                              │
                              └──> Kapso Storage (Messages, Conversations, Contacts)
```

---

## 🚀 Quick Start

### Instalación

```bash
npm install @kapso/whatsapp-cloud-api
```

### Setup Mínimo

```typescript
import { WhatsAppClient } from "@kapso/whatsapp-cloud-api";

const client = new WhatsAppClient({
  baseUrl: "https://api.kapso.ai/meta/whatsapp",
  kapsoApiKey: process.env.KAPSO_API_KEY!,
});

// Enviar mensaje
await client.messages.sendText({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  to: "+15551234567",
  body: "¡Hola desde Kapso!",
});

// Query historial (SOLO KAPSO)
const messages = await client.messages.query({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  limit: 100,
});
```

---

## 📦 Recursos Disponibles

### Funciona con Meta Y Kapso

| Recurso | Descripción | Métodos Principales |
|---------|-------------|---------------------|
| **messages** (envío) | Envío de mensajes | `sendText()`, `sendImage()`, `sendInteractiveButtons()`, etc. |
| **media** | Upload/download media | `upload()`, `get()`, `download()`, `delete()` |
| **templates** | CRUD de templates | `list()`, `create()`, `delete()` |
| **phoneNumbers** | Config de números | `requestCode()`, `verifyCode()`, `register()`, `settings.*`, `businessProfile.*` |
| **flows** | WhatsApp Flows | `create()`, `updateAsset()`, `publish()`, `deploy()`, `preview()` |

### Solo Kapso (requiere proxy)

| Recurso | Descripción | Métodos Principales |
|---------|-------------|---------------------|
| **conversations** | Gestión de conversaciones | `list()`, `get()`, `updateStatus()` |
| **messages** (query) | Historial de mensajes | `query()`, `listByConversation()` |
| **contacts** | Directorio de contactos | `list()`, `get()`, `update()` |
| **calls** (history) | Historial de llamadas | `list()`, `get()` |

---

## 💡 Casos de Uso

### 1. Sistema de Soporte

```typescript
// Listar tickets activos
const conversations = await client.conversations.list({
  phoneNumberId: PHONE_NUMBER_ID,
  status: "active",
});

// Ver historial de un ticket
const messages = await client.messages.listByConversation({
  phoneNumberId: PHONE_NUMBER_ID,
  conversationId: conversations.data[0].id,
});

// Asignar a agente
await client.conversations.updateStatus({
  conversationId: conversations.data[0].id,
  metadata: {
    assignedTo: "agent_123",
    priority: "high",
  },
});

// Cerrar ticket
await client.conversations.updateStatus({
  conversationId: conversations.data[0].id,
  status: "ended",
  metadata: { resolution: "Resuelto" },
});
```

### 2. CRM con Contactos

```typescript
// Actualizar contacto con metadata
await client.contacts.update({
  phoneNumberId: PHONE_NUMBER_ID,
  waId: "15551234567",
  displayName: "Juan Pérez VIP",
  metadata: {
    tags: ["vip", "premium"],
    lifetimeValue: 5000,
    lastPurchase: "2025-01-15",
    customerId: "CUST-001",
  },
});

// Buscar contactos VIP
const contacts = await client.contacts.list({
  phoneNumberId: PHONE_NUMBER_ID,
  limit: 1000,
});

const vips = contacts.data.filter(c =>
  c.metadata?.tags?.includes("vip")
);
```

### 3. Analytics y Métricas

```typescript
import { buildKapsoMessageFields } from "@kapso/whatsapp-cloud-api";

// Mensajes del último mes
const messages = await client.messages.query({
  phoneNumberId: PHONE_NUMBER_ID,
  since: "2025-10-01T00:00:00Z",
  until: "2025-10-31T23:59:59Z",
  fields: buildKapsoMessageFields("direction"),
});

const inbound = messages.data.filter(
  m => m.kapso?.direction === "inbound"
).length;

const outbound = messages.data.filter(
  m => m.kapso?.direction === "outbound"
).length;

console.log({ inbound, outbound, total: messages.data.length });
```

---

## 🔧 Extensiones de Kapso

### Campos Adicionales

Kapso agrega información extra bajo la clave `kapso`:

```typescript
const messages = await client.messages.query({
  phoneNumberId: PHONE_NUMBER_ID,
  fields: buildKapsoMessageFields(
    "direction",      // "inbound" | "outbound"
    "contact_name",   // Nombre del contacto
    "media_url",      // URL directa del media
    "content",        // Payload original completo
    "flow_response",  // Respuesta de Flow
    "order_text"      // Texto del pedido
  ),
});

messages.data.forEach(msg => {
  console.log("Dirección:", msg.kapso?.direction);
  console.log("Contacto:", msg.kapso?.contactName);
  console.log("Media URL:", msg.kapso?.mediaUrl);
});
```

### Metadata en Conversaciones

```typescript
const conversation = await client.conversations.get({
  conversationId: "conv_123",
});

console.log("Extensiones Kapso:");
console.log("- Nombre contacto:", conversation.kapso?.contactName);
console.log("- Total mensajes:", conversation.kapso?.messagesCount);
console.log("- Último mensaje:", conversation.kapso?.lastMessageText);
console.log("- Tipo último mensaje:", conversation.kapso?.lastMessageType);
console.log("- Último inbound:", conversation.kapso?.lastInboundAt);
console.log("- Último outbound:", conversation.kapso?.lastOutboundAt);
```

---

## 📊 Comparación: Kapso vs Meta Directo

| Característica | Meta Directo | Kapso |
|----------------|--------------|-------|
| Setup inicial | ~1 hora | ~2 minutos |
| Número WhatsApp | Debes proveerlo | Incluido (US) |
| Autenticación | Access Token | API Key |
| Envío de mensajes | ✅ | ✅ |
| Templates | ✅ | ✅ |
| Media | ✅ | ✅ Mejorado |
| Flows | ✅ | ✅ |
| **Historial de mensajes** | ❌ | ✅ |
| **Conversaciones** | ❌ | ✅ |
| **Contactos** | ❌ | ✅ |
| **Historial llamadas** | ❌ | ✅ |
| Inbox | ❌ | ✅ |
| Backup automático | ❌ | ✅ |
| Multi-tenant | Manual | ✅ |
| Costo | Gratis + tarifas WhatsApp | Plan Kapso + tarifas |

---

## 📚 Documentación

Este repositorio incluye documentación completa en `/docs`:

### 1. [docs/kapso.md](./docs/kapso.md)
**Guía completa de Kapso** con:
- Introducción y conceptos
- Configuración paso a paso
- Todos los recursos explicados
- Extensiones de Kapso
- Ejemplos de implementación
- Mejores prácticas
- Comparación detallada
- Migración y deployment

### 2. [docs/kapso-implementation-guide.md](./docs/kapso-implementation-guide.md)
**Guía práctica de implementación** con:
- Setup de proyecto completo
- Arquitectura recomendada
- Servicios y estructura de código
- Sistema de webhooks
- Testing y deployment
- Monitoreo y logging

### 3. [docs/kapso-examples.md](./docs/kapso-examples.md)
**Ejemplos listos para usar** con:
- Setup básico
- Todos los tipos de mensajes
- Chatbot inteligente
- Sistema de tickets
- Notificaciones automáticas
- CRM completo
- Integración con IA (OpenAI)

### 4. [docs/flows.md](./docs/flows.md)
**Guía de WhatsApp Flows**

---

## 🔑 Variables de Entorno

```env
# Kapso
KAPSO_API_KEY=your_kapso_api_key
KAPSO_BASE_URL=https://api.kapso.ai/meta/whatsapp

# WhatsApp
PHONE_NUMBER_ID=your_phone_number_id
WABA_ID=your_waba_id

# Webhooks
WEBHOOK_VERIFY_TOKEN=your_secret_token
META_APP_SECRET=your_meta_app_secret  # opcional

# Server
PORT=3000
NODE_ENV=production
```

---

## 🎓 Ejemplos Rápidos

### Envío Básico

```typescript
// Texto
await client.messages.sendText({
  phoneNumberId: PHONE_NUMBER_ID,
  to: "+15551234567",
  body: "Hola 👋",
});

// Imagen
await client.messages.sendImage({
  phoneNumberId: PHONE_NUMBER_ID,
  to: "+15551234567",
  image: {
    link: "https://example.com/image.jpg",
    caption: "Mira esto",
  },
});

// Botones
await client.messages.sendInteractiveButtons({
  phoneNumberId: PHONE_NUMBER_ID,
  to: "+15551234567",
  bodyText: "Selecciona una opción",
  buttons: [
    { id: "option1", title: "Opción 1" },
    { id: "option2", title: "Opción 2" },
  ],
});
```

### Query (Solo Kapso)

```typescript
// Conversaciones activas
const conversations = await client.conversations.list({
  phoneNumberId: PHONE_NUMBER_ID,
  status: "active",
});

// Historial de mensajes
const messages = await client.messages.query({
  phoneNumberId: PHONE_NUMBER_ID,
  direction: "inbound",
  limit: 50,
});

// Contactos
const contacts = await client.contacts.list({
  phoneNumberId: PHONE_NUMBER_ID,
  customerId: "CUST-001",
});
```

---

## ⚡ Ventajas de Usar Kapso

### 1. **Desarrollo Rápido**
- Setup en minutos, no horas
- Número incluido
- Sin configuración compleja de Meta

### 2. **Funcionalidades Empresariales**
- Historial completo de conversaciones
- Gestión de contactos con metadata
- Inbox para equipos
- Analytics built-in

### 3. **Multi-tenant**
- Diseñado para SaaS
- Onboarding de clientes simplificado
- Aislamiento de datos

### 4. **Backup y Seguridad**
- Backup automático a Supabase
- No pierdes mensajes
- Compliance facilitado

### 5. **Webhooks Avanzados**
- Eventos adicionales (ej: conversación inactiva)
- Normalización automática
- Formato consistente

---

## 🛠️ Tecnologías

- **TypeScript**: SDK completamente tipado
- **Fetch API**: Sin dependencias HTTP pesadas
- **CamelCase**: API idiomática en TypeScript
- **Edge-ready**: Compatible con Vercel Edge, Cloudflare Workers, etc.

---

## 🔗 Enlaces Útiles

- **Documentación Oficial**: [https://docs.kapso.ai/](https://docs.kapso.ai/)
- **GitHub**: Este repositorio
- **NPM Package**: `@kapso/whatsapp-cloud-api`
- **Kapso Platform**: [https://kapso.ai/](https://kapso.ai/)
- **Meta WhatsApp Docs**: [https://developers.facebook.com/docs/whatsapp](https://developers.facebook.com/docs/whatsapp)

---

## 🤝 Soporte

Si necesitas ayuda:

1. Revisa la [documentación completa](./docs/kapso.md)
2. Consulta los [ejemplos prácticos](./docs/kapso-examples.md)
3. Abre un issue en GitHub
4. Contacta a Kapso: [https://kapso.ai/](https://kapso.ai/)

---

## 📝 Licencia

MIT

---

## 🎯 Próximos Pasos

1. **Lee la documentación**:
   - [Guía completa de Kapso](./docs/kapso.md)
   - [Guía de implementación](./docs/kapso-implementation-guide.md)
   - [Ejemplos](./docs/kapso-examples.md)

2. **Obtén tus credenciales**:
   - Regístrate en [kapso.ai](https://kapso.ai)
   - Obtén tu API Key
   - Provisiona un número

3. **Implementa tu solución**:
   - Usa los ejemplos como base
   - Adapta según tus necesidades
   - Deploy a producción

---

**¡Empieza a construir con Kapso hoy! 🚀**
