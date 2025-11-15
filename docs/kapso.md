# Guía Completa de Kapso para WhatsApp Cloud API

## Tabla de Contenidos

1. [Introducción](#introducción)
2. [¿Qué es Kapso?](#qué-es-kapso)
3. [Configuración Inicial](#configuración-inicial)
4. [Arquitectura del Sistema](#arquitectura-del-sistema)
5. [Recursos y Funcionalidades](#recursos-y-funcionalidades)
6. [Extensiones de Kapso](#extensiones-de-kapso)
7. [Ejemplos de Implementación](#ejemplos-de-implementación)
8. [Mejores Prácticas](#mejores-prácticas)
9. [Comparación: Kapso vs Meta Directo](#comparación-kapso-vs-meta-directo)
10. [Migración y Deployment](#migración-y-deployment)

---

## Introducción

Este documento proporciona una guía completa para implementar un sistema de WhatsApp Business usando Kapso, una plataforma que provee un wrapper del WhatsApp Cloud API de Meta con funcionalidades extendidas.

### Ventajas de Usar Kapso

- **Setup rápido**: ~2 minutos vs ~1 hora con Meta directo
- **Número incluido**: Obtén un número US que funciona globalmente
- **Historial completo**: Query de conversaciones, mensajes y contactos
- **Backup automático**: Integración con Supabase
- **Inbox integrado**: Interfaz para tu equipo
- **Multi-tenant**: Diseñado para onboarding de múltiples clientes
- **Webhooks avanzados**: Eventos como conversación inactiva, etc.
- **Extensiones propias**: Campos adicionales bajo la clave `kapso`

---

## ¿Qué es Kapso?

Kapso es una plataforma que provee:

1. **WhatsApp Cloud API Proxy**: Wrapper sobre la API de Meta
2. **Gestión de números**: Provisión y conexión de números WhatsApp
3. **Almacenamiento**: Base de datos para historial de mensajes, conversaciones y contactos
4. **Herramientas empresariales**: Inbox, workflows, integraciones

### Endpoint Base

```
https://api.kapso.ai/meta/whatsapp
```

### Autenticación

Kapso usa **API Key** en lugar del access token de Meta:

```typescript
const client = new WhatsAppClient({
  baseUrl: "https://api.kapso.ai/meta/whatsapp",
  kapsoApiKey: process.env.KAPSO_API_KEY!,
});
```

---

## Configuración Inicial

### 1. Instalación del SDK

```bash
npm install @kapso/whatsapp-cloud-api
```

### 2. Variables de Entorno

```env
# Kapso
KAPSO_API_KEY=your_kapso_api_key_here
KAPSO_BASE_URL=https://api.kapso.ai/meta/whatsapp

# Phone Number IDs
PHONE_NUMBER_ID=your_phone_number_id

# WABA (WhatsApp Business Account)
WABA_ID=your_waba_id
```

### 3. Crear Cliente

```typescript
import { WhatsAppClient } from "@kapso/whatsapp-cloud-api";

const client = new WhatsAppClient({
  baseUrl: process.env.KAPSO_BASE_URL!,
  kapsoApiKey: process.env.KAPSO_API_KEY!,
});
```

### 4. Verificar Conexión

```typescript
// Verificar que estás usando Kapso
console.log(client.isKapsoProxy()); // true
```

---

## Arquitectura del Sistema

### Componentes Principales

```
┌─────────────────────────────────────────────────────────────┐
│                      Tu Aplicación                           │
│  ┌──────────────────────────────────────────────────────┐   │
│  │         WhatsAppClient (@kapso/whatsapp-cloud-api)   │   │
│  └───────────────────┬──────────────────────────────────┘   │
└────────────────────┬─┴──────────────────────────────────────┘
                     │
                     ▼
         ┌───────────────────────┐
         │   Kapso API Proxy     │
         │  api.kapso.ai/meta    │
         └──────────┬────────────┘
                    │
        ┌───────────┴───────────┐
        │                       │
        ▼                       ▼
┌───────────────┐      ┌────────────────┐
│  Meta Graph   │      │  Kapso Storage │
│     API       │      │   (Messages,   │
│               │      │ Conversations, │
│               │      │   Contacts)    │
└───────────────┘      └────────────────┘
```

### Flujo de Datos

1. **Envío de Mensajes**: App → Kapso → Meta → WhatsApp
2. **Recepción**: WhatsApp → Meta → Kapso (almacena) → Webhook → App
3. **Queries**: App → Kapso Storage → App

---

## Recursos y Funcionalidades

### 1. Messages (Mensajería)

#### Envío de Mensajes (Meta + Kapso)

```typescript
// Texto simple
await client.messages.sendText({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  to: "+15551234567",
  body: "Hola desde Kapso 👋",
});

// Imagen con caption
await client.messages.sendImage({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  to: "+15551234567",
  image: {
    link: "https://example.com/image.jpg",
    caption: "Mira esta imagen",
  },
});

// Documento
await client.messages.sendDocument({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  to: "+15551234567",
  document: {
    link: "https://example.com/invoice.pdf",
    filename: "invoice.pdf",
    caption: "Tu factura del mes",
  },
});

// Video
await client.messages.sendVideo({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  to: "+15551234567",
  video: {
    link: "https://example.com/video.mp4",
    caption: "Tutorial",
  },
});

// Audio
await client.messages.sendAudio({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  to: "+15551234567",
  audio: { link: "https://example.com/audio.mp3" },
});

// Ubicación
await client.messages.sendLocation({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  to: "+15551234567",
  location: {
    latitude: -33.45,
    longitude: -70.66,
    name: "Santiago",
    address: "Chile",
  },
});

// Contactos
await client.messages.sendContacts({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  to: "+15551234567",
  contacts: [
    {
      name: { formattedName: "Juan Pérez" },
      phones: [{ phone: "+15559876543", type: "WORK" }],
      emails: [{ email: "juan@example.com", type: "WORK" }],
    },
  ],
});

// Reacción
await client.messages.sendReaction({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  to: "+15551234567",
  reaction: {
    messageId: "wamid.xxxxx",
    emoji: "👍",
  },
});
```

#### Mensajes Interactivos

```typescript
// Botones
await client.messages.sendInteractiveButtons({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  to: "+15551234567",
  header: {
    type: "image",
    image: { link: "https://example.com/banner.png" },
  },
  bodyText: "¿Confirmas tu pedido?",
  footerText: "Presiona una opción",
  buttons: [
    { id: "confirm", title: "✅ Confirmar" },
    { id: "cancel", title: "❌ Cancelar" },
  ],
});

// Lista desplegable
await client.messages.sendInteractiveList({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  to: "+15551234567",
  bodyText: "Selecciona un producto",
  buttonText: "Ver opciones",
  sections: [
    {
      title: "Productos",
      rows: [
        { id: "prod1", title: "Producto 1", description: "Descripción 1" },
        { id: "prod2", title: "Producto 2", description: "Descripción 2" },
      ],
    },
  ],
});

// CTA URL
await client.messages.sendInteractiveCtaUrl({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  to: "+15551234567",
  bodyText: "Visita nuestro sitio web",
  parameters: {
    displayText: "Ir al sitio",
    url: "https://example.com?utm_source=whatsapp",
  },
});

// Catálogo
await client.messages.sendInteractiveCatalogMessage({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  to: "+15551234567",
  bodyText: "Explora nuestro catálogo",
  parameters: {
    thumbnailProductRetailerId: "SKU-123",
  },
});
```

#### Templates

```typescript
import { buildTemplateSendPayload } from "@kapso/whatsapp-cloud-api";

// Construir payload de template
const template = buildTemplateSendPayload({
  name: "order_confirmation",
  language: "es",
  body: [
    { type: "text", text: "Juan", parameterName: "customerName" },
    { type: "text", text: "ORD-123", parameterName: "orderId" },
  ],
});

// Enviar template
await client.messages.sendTemplate({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  to: "+15551234567",
  template,
});
```

#### Marcar como Leído

```typescript
await client.messages.markRead({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  messageId: "wamid.xxxxx",
  typingIndicator: { type: "text" }, // opcional
});
```

#### Historial de Mensajes (SOLO KAPSO)

```typescript
import { buildKapsoMessageFields } from "@kapso/whatsapp-cloud-api";

// Query general con filtros
const messages = await client.messages.query({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  direction: "inbound", // "inbound" | "outbound"
  since: "2025-01-01T00:00:00Z",
  until: "2025-12-31T23:59:59Z",
  limit: 50,
  fields: buildKapsoMessageFields("media_url", "content", "flow_response"),
});

console.log("Total mensajes:", messages.data.length);
console.log("Cursor siguiente:", messages.paging.cursors.after);

// Mensajes de una conversación específica
const conversationMessages = await client.messages.listByConversation({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  conversationId: "conv_xxxxx",
  limit: 100,
  fields: buildKapsoMessageFields("media_url", "contact_name"),
});

// Paginación
if (messages.paging.cursors.after) {
  const nextPage = await client.messages.query({
    phoneNumberId: process.env.PHONE_NUMBER_ID!,
    after: messages.paging.cursors.after,
  });
}
```

### 2. Conversations (SOLO KAPSO)

```typescript
// Listar conversaciones
const conversations = await client.conversations.list({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  status: "active", // "active" | "ended" | "all"
  limit: 50,
});

// Obtener conversación específica
const conversation = await client.conversations.get({
  conversationId: conversations.data[0].id,
});

console.log("Estado:", conversation.status);
console.log("Última actividad:", conversation.lastActiveAt);
console.log("Nombre contacto:", conversation.kapso?.contactName);
console.log("Total mensajes:", conversation.kapso?.messagesCount);

// Actualizar estado de conversación
await client.conversations.updateStatus({
  conversationId: conversation.id,
  status: "ended",
});

// Agregar metadata personalizada
await client.conversations.updateStatus({
  conversationId: conversation.id,
  metadata: {
    assignedTo: "agent_123",
    priority: "high",
    tags: ["soporte", "urgente"],
  },
});
```

### 3. Contacts (SOLO KAPSO)

```typescript
// Listar contactos
const contacts = await client.contacts.list({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  limit: 100,
});

// Filtrar por customerId
const customerContacts = await client.contacts.list({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  customerId: "customer_123",
});

// Obtener contacto específico
const contact = await client.contacts.get({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  waId: "15551234567",
});

console.log("Nombre de perfil:", contact.profileName);
console.log("Nombre mostrado:", contact.displayName);
console.log("Customer ID:", contact.customerId);

// Actualizar contacto
await client.contacts.update({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  waId: contact.waId,
  displayName: "Juan Pérez VIP",
  metadata: {
    tags: ["vip", "premium"],
    source: "referral",
    lifetimeValue: 5000,
    lastPurchase: "2025-01-15",
  },
});
```

### 4. Calls (Llamadas)

#### Gestión de Llamadas (Meta + Kapso)

```typescript
// Iniciar llamada
const callResponse = await client.calls.connect({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  to: "+15551234567",
});

console.log("Call ID:", callResponse.calls?.[0]?.id);

// Pre-aceptar (ring)
await client.calls.preAccept({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  callId: "wacid.xxxxx",
});

// Aceptar llamada
await client.calls.accept({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  callId: "wacid.xxxxx",
});

// Rechazar llamada
await client.calls.reject({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  callId: "wacid.xxxxx",
});

// Terminar llamada
await client.calls.terminate({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  callId: "wacid.xxxxx",
});
```

#### Permisos de Llamadas

```typescript
const permissions = await client.calls.permissions.get({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
});

console.log("Estado:", permissions.permission.status);
console.log("Acciones permitidas:", permissions.actions);
```

#### Historial de Llamadas (SOLO KAPSO)

```typescript
// Listar llamadas
const calls = await client.calls.list({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  direction: "INBOUND", // "INBOUND" | "OUTBOUND"
  limit: 20,
});

calls.data.forEach((call) => {
  console.log("Call ID:", call.id);
  console.log("Dirección:", call.direction);
  console.log("Estado:", call.status);
  console.log("Duración:", call.durationSeconds, "segundos");
  console.log("Inicio:", call.startedAt);
  console.log("Fin:", call.endedAt);
});

// Obtener llamada específica
const call = await client.calls.get({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  callId: "wacid.xxxxx",
});
```

### 5. Media (Multimedia)

```typescript
// Subir archivo
const imageBlob = new Blob([imageBuffer], { type: "image/png" });
const upload = await client.media.upload({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  type: "image",
  file: imageBlob,
  fileName: "photo.png",
});

console.log("Media ID:", upload.id);

// Obtener metadatos
const metadata = await client.media.get({
  mediaId: upload.id,
  phoneNumberId: process.env.PHONE_NUMBER_ID!, // requerido en Kapso
});

console.log("URL:", metadata.url);
console.log("MIME:", metadata.mimeType);
console.log("Tamaño:", metadata.fileSize);
console.log("SHA256:", metadata.sha256);

// Descargar media
const bytes = await client.media.download({
  mediaId: upload.id,
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
});

// Descargar como Blob
const blob = await client.media.download({
  mediaId: upload.id,
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  as: "blob",
});

// Eliminar media
await client.media.delete({
  mediaId: upload.id,
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
});
```

### 6. Templates (Plantillas)

#### Creación de Templates

```typescript
import { buildTemplateDefinition } from "@kapso/whatsapp-cloud-api";

// Template con parámetros nombrados (RECOMENDADO)
const templateDef = buildTemplateDefinition({
  name: "order_confirmation",
  language: "es",
  category: "UTILITY",
  parameterFormat: "NAMED",
  components: [
    {
      type: "HEADER",
      format: "TEXT",
      text: "Pedido {{order_number}}",
      example: {
        headerTextNamedParams: [
          { paramName: "order_number", example: "ORD-12345" },
        ],
      },
    },
    {
      type: "BODY",
      text: "Hola {{customer_name}}, tu pedido será enviado el {{ship_date}}.",
      example: {
        bodyTextNamedParams: [
          { paramName: "customer_name", example: "Juan" },
          { paramName: "ship_date", example: "2025-11-20" },
        ],
      },
    },
    {
      type: "FOOTER",
      text: "Gracias por tu compra",
    },
  ],
});

await client.templates.create({
  businessAccountId: process.env.WABA_ID!,
  ...templateDef,
});

// Listar templates
const templates = await client.templates.list({
  businessAccountId: process.env.WABA_ID!,
  status: "APPROVED",
  limit: 100,
});

// Eliminar template
await client.templates.delete({
  businessAccountId: process.env.WABA_ID!,
  name: "order_confirmation",
});
```

#### Envío de Templates

WhatsApp soporta dos formatos de parámetros:

##### 1. Parámetros Posicionales (Array)

Para templates con placeholders `{{1}}`, `{{2}}`, etc:

```typescript
import { buildTemplateSendPayload } from "@kapso/whatsapp-cloud-api";

const template = buildTemplateSendPayload({
  name: "welcome_message",
  language: "es",
  body: [
    { type: "text", text: "Juan Pérez" },     // {{1}}
    { type: "text", text: "Premium" },        // {{2}}
  ],
});

await client.messages.sendTemplate({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  to: "+15551234567",
  template,
});
```

##### 2. Parámetros Nombrados (Objeto) - RECOMENDADO

Para templates con placeholders `{{customer_name}}`, `{{order_id}}`, etc:

```typescript
const template = buildTemplateSendPayload({
  name: "order_confirmation",
  language: "es",
  body: [
    { type: "text", text: "Juan Pérez", parameterName: "customerName" },
    { type: "text", text: "ORD-12345", parameterName: "orderId" },
    { type: "text", text: "2025-11-25", parameterName: "shipDate" },
  ],
});

await client.messages.sendTemplate({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  to: "+15551234567",
  template,
});
```

#### Templates con Headers

WhatsApp soporta diferentes tipos de headers. **IMPORTANTE**: Los headers solo aceptan UN parámetro.

##### Header de Texto

```typescript
const template = buildTemplateSendPayload({
  name: "greeting",
  language: "es",
  header: {
    type: "text",
    text: "Juan Pérez",  // Solo 1 parámetro
  },
  body: [
    { type: "text", text: "Bienvenido" },
  ],
});
```

##### Header de Imagen

```typescript
const template = buildTemplateSendPayload({
  name: "promo_image",
  language: "es",
  header: {
    type: "image",
    image: {
      link: "https://example.com/promo.jpg",
    },
  },
  body: [
    { type: "text", text: "50% descuento" },
  ],
});
```

##### Header de Video

```typescript
const template = buildTemplateSendPayload({
  name: "product_video",
  language: "es",
  header: {
    type: "video",
    video: {
      link: "https://example.com/product.mp4",
    },
  },
  body: [
    { type: "text", text: "Nuevo producto" },
  ],
});
```

##### Header de Documento

```typescript
const template = buildTemplateSendPayload({
  name: "invoice",
  language: "es",
  header: {
    type: "document",
    document: {
      link: "https://example.com/invoice.pdf",
      filename: "factura_2025.pdf",
    },
  },
  body: [
    { type: "text", text: "Tu factura está lista" },
  ],
});
```

##### Header de Ubicación

```typescript
const template = buildTemplateSendPayload({
  name: "store_location",
  language: "es",
  header: {
    type: "location",
    location: {
      latitude: -33.4489,
      longitude: -70.6693,
      name: "Nuestra Tienda",
      address: "Av. Principal 123, Santiago",
    },
  },
  body: [
    { type: "text", text: "Te esperamos" },
  ],
});
```

#### Templates con Botones Interactivos

##### Botones de URL Dinámicos

Los parámetros se agregan al final de la URL del template:

```typescript
const template = buildTemplateSendPayload({
  name: "order_tracking",
  language: "es",
  body: [
    { type: "text", text: "Tu pedido está en camino" },
  ],
  buttons: [
    {
      type: "button",
      subType: "url",
      index: 0,  // Primer botón en el template
      parameters: [
        {
          type: "text",
          text: "ORD-123456",  // Se agrega a la URL
        },
      ],
    },
  ],
});

// Si la URL del template es: https://track.example.com/
// El usuario verá: https://track.example.com/ORD-123456
```

##### Botones Quick Reply con Payload

```typescript
const template = buildTemplateSendPayload({
  name: "appointment_confirm",
  language: "es",
  body: [
    { type: "text", text: "¿Confirmas tu cita?" },
  ],
  buttons: [
    {
      type: "button",
      subType: "quick_reply",
      index: 0,
      parameters: [
        {
          type: "payload",
          payload: "CONFIRM_YES",  // Payload personalizado
        },
      ],
    },
    {
      type: "button",
      subType: "quick_reply",
      index: 1,
      parameters: [
        {
          type: "payload",
          payload: "CONFIRM_NO",
        },
      ],
    },
  ],
});
```

##### Botones Copy Code

Para códigos promocionales copiables:

```typescript
const template = buildTemplateSendPayload({
  name: "promotion",
  language: "es",
  body: [
    { type: "text", text: "50% de descuento" },
  ],
  buttons: [
    {
      type: "button",
      subType: "copy_code",
      index: 0,
      parameters: [
        {
          type: "coupon_code",
          couponCode: "SAVE50",  // Código copiable
        },
      ],
    },
  ],
});
```

#### Template Completo Multi-Feature

Ejemplo combinando header de imagen, body con parámetros nombrados, y botones:

```typescript
const template = buildTemplateSendPayload({
  name: "order_confirmation_complete",
  language: "es",

  // Header de imagen
  header: {
    type: "image",
    image: {
      link: "https://example.com/package-icon.jpg",
    },
  },

  // Body con parámetros nombrados
  body: [
    { type: "text", text: "Juan Pérez", parameterName: "customerName" },
    { type: "text", text: "ORD-123456", parameterName: "orderId" },
    { type: "text", text: "2025-11-25", parameterName: "deliveryDate" },
  ],

  // Botones: URL para tracking + Quick Reply para ayuda
  buttons: [
    {
      type: "button",
      subType: "url",
      index: 0,
      parameters: [
        { type: "text", text: "ORD-123456" },
      ],
    },
    {
      type: "button",
      subType: "quick_reply",
      index: 1,
      parameters: [
        { type: "payload", payload: "NEED_HELP_ORDER_123456" },
      ],
    },
  ],
});

await client.messages.sendTemplate({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  to: "+15551234567",
  template,
});
```

#### Uso en Flows

En Flows de Kapso, usa variables de Flow en los parámetros:

```typescript
// En el Flow, definir acción:
{
  "action": "send_template",
  "template_params": {
    "name": "order_confirmation",
    "language": "es",
    "body_params": [
      "{{customer_name}}",      // Variable del Flow
      "{{order_id}}",
      "{{delivery_date}}"
    ],
    "header_type": "image",
    "header_params": "{{order_image_url}}",
    "button_url_params": {
      "0": "{{order_id}}"
    }
  }
}
```

#### Mejores Prácticas para Templates

1. **Usa parámetros nombrados**: Más legibles y mantenibles
2. **Headers simples**: Solo 1 parámetro por header
3. **URLs cortas**: Para botones URL, usa URLs base cortas
4. **Valida antes**: Asegúrate de que el template esté APPROVED
5. **Maneja errores**: Templates pueden ser rechazados por Meta
6. **Test en sandbox**: Prueba templates antes de producción

#### Categorías de Templates

```typescript
// MARKETING - Promociones, ofertas
category: "MARKETING"

// UTILITY - Confirmaciones, recordatorios, actualizaciones
category: "UTILITY"

// AUTHENTICATION - Códigos OTP, verificación
category: "AUTHENTICATION"
```

### 7. Phone Numbers (Números de Teléfono)

```typescript
// Solicitar código de verificación
await client.phoneNumbers.requestCode({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  codeMethod: "SMS", // "SMS" | "VOICE"
  language: "es",
});

// Verificar código
await client.phoneNumbers.verifyCode({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  code: "123456",
});

// Registrar número
await client.phoneNumbers.register({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  pin: "000111", // 2-step verification PIN
});

// Configuración del número
await client.phoneNumbers.settings.update({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  fallbackLanguage: "es",
});

// Obtener configuración
const settings = await client.phoneNumbers.settings.get({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
});

console.log("Idioma fallback:", settings.fallbackLanguage);
console.log("Configuración calling:", settings.calling);

// Actualizar perfil empresarial
await client.phoneNumbers.businessProfile.update({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  about: "Soporte técnico 24/7",
  description: "Empresa de tecnología líder",
  email: "soporte@example.com",
  websites: ["https://example.com", "https://blog.example.com"],
  address: "Av. Principal 123, Santiago, Chile",
  vertical: "PROF_SERVICES",
});

// Obtener perfil
const profile = await client.phoneNumbers.businessProfile.get({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  fields: ["about", "address", "description", "email", "websites", "vertical"],
});
```

### 8. Flows (Flujos Interactivos)

Ver [docs/flows.md](./flows.md) para guía completa.

```typescript
// Deploy idempotente
const flowResult = await client.flows.deploy(flowJson, {
  wabaId: process.env.WABA_ID!,
  name: "feedback-flow",
  publish: true,
  preview: true,
});

console.log("Flow ID:", flowResult.flowId);
console.log("Preview URL:", flowResult.previewUrl);

// Enviar Flow
await client.messages.sendInteractiveFlow({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  to: "+15551234567",
  bodyText: "Completa este formulario",
  parameters: {
    flowId: flowResult.flowId,
    flowCta: "Abrir formulario",
    flowToken: "token_123",
    flowAction: "navigate",
    flowActionPayload: { screen: "START" },
  },
});
```

---

## Extensiones de Kapso

Kapso agrega campos extras bajo la clave `kapso`. Usa el parámetro `fields` para controlar qué se incluye.

### Campos Disponibles

```typescript
export const KAPSO_MESSAGE_FIELDS = [
  "direction",           // "inbound" | "outbound"
  "status",             // Estado del mensaje
  "processing_status",  // Estado de procesamiento
  "phone_number",       // Número asociado
  "has_media",          // Boolean: tiene media adjunto
  "media_data",         // Metadata del media
  "media_url",          // URL directa del media (SSR-friendly)
  "whatsapp_conversation_id",
  "contact_name",       // Nombre del contacto
  "message_type_data",  // Data específica del tipo
  "content",            // Contenido original (payload completo)
  "flow_response",      // Respuesta de Flow
  "flow_token",         // Token del Flow
  "flow_name",          // Nombre del Flow
  "order_text"          // Texto del pedido
] as const;
```

### Uso

```typescript
import { buildKapsoFields, buildKapsoMessageFields } from "@kapso/whatsapp-cloud-api";

// Todos los campos por defecto
const messages = await client.messages.query({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  fields: buildKapsoFields(), // "kapso(direction,status,...)"
});

// Campos específicos
const messagesWithMedia = await client.messages.query({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  fields: buildKapsoMessageFields("media_url", "has_media"),
});

// Sin campos Kapso
const cleanMessages = await client.messages.query({
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  fields: "kapso()",
});

// Acceder a campos Kapso
messages.data.forEach((msg) => {
  console.log("Dirección:", msg.kapso?.direction);
  console.log("Contacto:", msg.kapso?.contactName);
  console.log("Media URL:", msg.kapso?.mediaUrl);
  console.log("Contenido original:", msg.kapso?.content);
});
```

---

## Ejemplos de Implementación

### Sistema de Soporte Completo

```typescript
import { WhatsAppClient, buildKapsoMessageFields } from "@kapso/whatsapp-cloud-api";

class WhatsAppSupportSystem {
  private client: WhatsAppClient;
  private phoneNumberId: string;

  constructor() {
    this.client = new WhatsAppClient({
      baseUrl: process.env.KAPSO_BASE_URL!,
      kapsoApiKey: process.env.KAPSO_API_KEY!,
    });
    this.phoneNumberId = process.env.PHONE_NUMBER_ID!;
  }

  // Obtener conversaciones activas
  async getActiveConversations() {
    return await this.client.conversations.list({
      phoneNumberId: this.phoneNumberId,
      status: "active",
      limit: 100,
    });
  }

  // Obtener historial de una conversación
  async getConversationHistory(conversationId: string) {
    const messages = await this.client.messages.listByConversation({
      phoneNumberId: this.phoneNumberId,
      conversationId,
      fields: buildKapsoMessageFields("media_url", "contact_name", "content"),
    });

    return messages.data.map((msg) => ({
      id: msg.id,
      type: msg.type,
      timestamp: msg.timestamp,
      direction: msg.kapso?.direction,
      sender: msg.from,
      recipient: msg.to,
      text: msg.text?.body,
      image: msg.kapso?.mediaUrl || msg.image?.link,
      contactName: msg.kapso?.contactName,
    }));
  }

  // Asignar conversación a agente
  async assignToAgent(conversationId: string, agentId: string) {
    await this.client.conversations.updateStatus({
      conversationId,
      metadata: {
        assignedTo: agentId,
        assignedAt: new Date().toISOString(),
      },
    });
  }

  // Cerrar ticket
  async closeTicket(conversationId: string, resolution: string) {
    await this.client.conversations.updateStatus({
      conversationId,
      status: "ended",
      metadata: {
        closedAt: new Date().toISOString(),
        resolution,
      },
    });
  }

  // Enviar respuesta
  async sendResponse(to: string, message: string) {
    return await this.client.messages.sendText({
      phoneNumberId: this.phoneNumberId,
      to,
      body: message,
    });
  }

  // Obtener métricas
  async getMetrics(since: string, until: string) {
    const messages = await this.client.messages.query({
      phoneNumberId: this.phoneNumberId,
      since,
      until,
      fields: buildKapsoMessageFields("direction"),
    });

    const inbound = messages.data.filter(
      (m) => m.kapso?.direction === "inbound"
    ).length;
    const outbound = messages.data.filter(
      (m) => m.kapso?.direction === "outbound"
    ).length;

    return { inbound, outbound, total: messages.data.length };
  }
}

// Uso
const support = new WhatsAppSupportSystem();

// Ver tickets activos
const active = await support.getActiveConversations();
console.log(`Tickets activos: ${active.data.length}`);

// Ver historial
const history = await support.getConversationHistory(active.data[0].id);
console.log("Mensajes:", history);

// Asignar a agente
await support.assignToAgent(active.data[0].id, "agent_123");

// Responder
await support.sendResponse("+15551234567", "Gracias por contactarnos");

// Cerrar ticket
await support.closeTicket(active.data[0].id, "Resuelto satisfactoriamente");

// Métricas del día
const metrics = await support.getMetrics(
  new Date().toISOString().split("T")[0] + "T00:00:00Z",
  new Date().toISOString()
);
console.log("Métricas:", metrics);
```

### Sistema de Notificaciones

```typescript
class NotificationService {
  private client: WhatsAppClient;
  private phoneNumberId: string;

  constructor() {
    this.client = new WhatsAppClient({
      baseUrl: process.env.KAPSO_BASE_URL!,
      kapsoApiKey: process.env.KAPSO_API_KEY!,
    });
    this.phoneNumberId = process.env.PHONE_NUMBER_ID!;
  }

  // Notificación de pedido
  async notifyOrder(customerPhone: string, orderData: any) {
    const template = buildTemplateSendPayload({
      name: "order_confirmation",
      language: "es",
      body: [
        { type: "text", text: orderData.customerName },
        { type: "text", text: orderData.orderId },
        { type: "text", text: orderData.total },
      ],
    });

    return await this.client.messages.sendTemplate({
      phoneNumberId: this.phoneNumberId,
      to: customerPhone,
      template,
    });
  }

  // Recordatorio con botones
  async sendReminder(customerPhone: string, appointmentDate: string) {
    return await this.client.messages.sendInteractiveButtons({
      phoneNumberId: this.phoneNumberId,
      to: customerPhone,
      bodyText: `Tienes una cita programada para el ${appointmentDate}`,
      buttons: [
        { id: "confirm", title: "✅ Confirmar" },
        { id: "reschedule", title: "📅 Reprogramar" },
        { id: "cancel", title: "❌ Cancelar" },
      ],
    });
  }

  // Envío masivo
  async sendBulkNotification(customers: string[], message: string) {
    const results = await Promise.allSettled(
      customers.map((phone) =>
        this.client.messages.sendText({
          phoneNumberId: this.phoneNumberId,
          to: phone,
          body: message,
        })
      )
    );

    const succeeded = results.filter((r) => r.status === "fulfilled").length;
    const failed = results.filter((r) => r.status === "rejected").length;

    return { succeeded, failed, total: customers.length };
  }
}
```

### Sistema de CRM

```typescript
class WhatsAppCRM {
  private client: WhatsAppClient;
  private phoneNumberId: string;

  constructor() {
    this.client = new WhatsAppClient({
      baseUrl: process.env.KAPSO_BASE_URL!,
      kapsoApiKey: process.env.KAPSO_API_KEY!,
    });
    this.phoneNumberId = process.env.PHONE_NUMBER_ID!;
  }

  // Crear/actualizar contacto con metadata
  async upsertCustomer(waId: string, customerData: any) {
    await this.client.contacts.update({
      phoneNumberId: this.phoneNumberId,
      waId,
      displayName: customerData.name,
      metadata: {
        customerId: customerData.id,
        email: customerData.email,
        segment: customerData.segment,
        lifetimeValue: customerData.ltv,
        tags: customerData.tags,
        source: customerData.source,
        lastPurchase: customerData.lastPurchaseDate,
        totalPurchases: customerData.purchaseCount,
      },
    });
  }

  // Obtener clientes VIP
  async getVIPCustomers() {
    const allContacts = await this.client.contacts.list({
      phoneNumberId: this.phoneNumberId,
      limit: 1000,
    });

    return allContacts.data.filter(
      (contact) => contact.metadata?.tags?.includes("vip")
    );
  }

  // Obtener conversaciones por customerId
  async getCustomerConversations(customerId: string) {
    // Primero buscar el contacto
    const contacts = await this.client.contacts.list({
      phoneNumberId: this.phoneNumberId,
      customerId,
    });

    if (contacts.data.length === 0) return [];

    const waId = contacts.data[0].waId;

    // Buscar conversaciones
    const allConversations = await this.client.conversations.list({
      phoneNumberId: this.phoneNumberId,
      limit: 1000,
    });

    return allConversations.data.filter(
      (conv) => conv.phoneNumber === waId
    );
  }

  // Analytics de cliente
  async getCustomerAnalytics(customerId: string) {
    const conversations = await this.getCustomerConversations(customerId);

    let totalMessages = 0;
    for (const conv of conversations) {
      const messages = await this.client.messages.listByConversation({
        phoneNumberId: this.phoneNumberId,
        conversationId: conv.id,
      });
      totalMessages += messages.data.length;
    }

    return {
      totalConversations: conversations.length,
      totalMessages,
      lastContact: conversations[0]?.lastActiveAt,
    };
  }
}
```

---

## Mejores Prácticas

### 1. Manejo de Errores

```typescript
try {
  await client.messages.sendText({
    phoneNumberId: process.env.PHONE_NUMBER_ID!,
    to: "+15551234567",
    body: "Hola",
  });
} catch (error) {
  if (error instanceof Error) {
    console.error("Error enviando mensaje:", error.message);

    // Parsear error de Meta
    if (error.message.includes("status 400")) {
      const match = error.message.match(/\{.*\}/);
      if (match) {
        const graphError = JSON.parse(match[0]);
        console.error("Código:", graphError.error?.code);
        console.error("Tipo:", graphError.error?.type);
        console.error("Mensaje:", graphError.error?.message);
      }
    }
  }
}
```

### 2. Rate Limiting

```typescript
// Implementar cola con límite de tasa
import pQueue from "p-queue";

const queue = new pQueue({
  concurrency: 10, // 10 mensajes en paralelo
  interval: 1000, // por segundo
  intervalCap: 20, // máximo 20 por segundo
});

async function sendBulkMessages(recipients: string[], message: string) {
  const tasks = recipients.map((to) =>
    queue.add(() =>
      client.messages.sendText({
        phoneNumberId: process.env.PHONE_NUMBER_ID!,
        to,
        body: message,
      })
    )
  );

  return await Promise.allSettled(tasks);
}
```

### 3. Reintentos con Backoff

```typescript
async function sendWithRetry(to: string, message: string, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await client.messages.sendText({
        phoneNumberId: process.env.PHONE_NUMBER_ID!,
        to,
        body: message,
      });
    } catch (error) {
      if (i === maxRetries - 1) throw error;

      // Esperar con backoff exponencial
      await new Promise((resolve) =>
        setTimeout(resolve, Math.pow(2, i) * 1000)
      );
    }
  }
}
```

### 4. Caching de Datos

```typescript
import NodeCache from "node-cache";

const cache = new NodeCache({ stdTTL: 300 }); // 5 minutos

async function getConversationsWithCache(phoneNumberId: string) {
  const cacheKey = `conversations:${phoneNumberId}`;
  const cached = cache.get(cacheKey);

  if (cached) {
    return cached;
  }

  const conversations = await client.conversations.list({
    phoneNumberId,
    limit: 100,
  });

  cache.set(cacheKey, conversations);
  return conversations;
}
```

### 5. Validación de Números

```typescript
function validatePhoneNumber(phone: string): boolean {
  // Formato E.164: +[country code][number]
  const e164Regex = /^\+[1-9]\d{1,14}$/;
  return e164Regex.test(phone);
}

// Usar antes de enviar
if (!validatePhoneNumber(customerPhone)) {
  throw new Error("Número de teléfono inválido");
}
```

### 6. Logging y Monitoreo

```typescript
import winston from "winston";

const logger = winston.createLogger({
  level: "info",
  format: winston.format.json(),
  transports: [
    new winston.transports.File({ filename: "whatsapp.log" }),
  ],
});

async function sendMessage(to: string, body: string) {
  const startTime = Date.now();

  try {
    const result = await client.messages.sendText({
      phoneNumberId: process.env.PHONE_NUMBER_ID!,
      to,
      body,
    });

    logger.info("Message sent", {
      to,
      messageId: result.messages[0].id,
      duration: Date.now() - startTime,
    });

    return result;
  } catch (error) {
    logger.error("Message failed", {
      to,
      error: error instanceof Error ? error.message : "Unknown error",
      duration: Date.now() - startTime,
    });
    throw error;
  }
}
```

---

## Comparación: Kapso vs Meta Directo

| Característica | Meta Directo | Kapso Proxy |
|----------------|--------------|-------------|
| **Setup inicial** | ~1 hora (crear app Meta, tokens, WABA) | ~2 minutos (crear cuenta Kapso) |
| **Número WhatsApp** | Debes proveer tu propio número | Kapso provisiona número US |
| **Autenticación** | Access Token (Meta) | API Key (Kapso) |
| **Envío de mensajes** | ✅ | ✅ |
| **Templates** | ✅ | ✅ |
| **Media upload/download** | ✅ | ✅ (con mejoras) |
| **Flows** | ✅ | ✅ |
| **Phone Numbers config** | ✅ | ✅ |
| **Historial de mensajes** | ❌ | ✅ Solo Kapso |
| **Conversaciones** | ❌ | ✅ Solo Kapso |
| **Gestión de contactos** | ❌ | ✅ Solo Kapso |
| **Historial de llamadas** | ❌ | ✅ Solo Kapso |
| **Inbox** | ❌ | ✅ Incluido |
| **Backup automático** | ❌ | ✅ A Supabase |
| **Multi-tenant** | Manual | ✅ Built-in |
| **Webhooks avanzados** | Básicos | ✅ Extendidos |
| **Extensiones propias** | ❌ | ✅ Campo `kapso` |
| **Costo** | Gratis (tarifas WhatsApp) | Plan Kapso + tarifas WhatsApp |

### Cuándo Usar Cada Uno

**Usa Meta Directo cuando:**
- Solo necesitas envío de mensajes básico
- Tienes tu propio número WhatsApp Business verificado
- No necesitas historial o gestión de conversaciones
- Quieres control total del hosting

**Usa Kapso cuando:**
- Necesitas setup rápido
- Quieres historial completo de mensajes/conversaciones
- Necesitas gestión de contactos
- Quieres inbox integrado
- Necesitas multi-tenant (SaaS)
- Quieres backup automático

---

## Migración y Deployment

### Migrar de Meta a Kapso

```typescript
// Antes (Meta directo)
const oldClient = new WhatsAppClient({
  accessToken: process.env.WHATSAPP_TOKEN!,
});

// Después (Kapso)
const newClient = new WhatsAppClient({
  baseUrl: "https://api.kapso.ai/meta/whatsapp",
  kapsoApiKey: process.env.KAPSO_API_KEY!,
});

// Verificar features disponibles
if (newClient.isKapsoProxy()) {
  // Ahora puedes usar:
  await newClient.conversations.list({ phoneNumberId: "..." });
  await newClient.messages.query({ phoneNumberId: "..." });
  await newClient.contacts.list({ phoneNumberId: "..." });
}
```

### Migrar de Kapso a Meta

```typescript
// Simplemente cambiar la configuración
const client = new WhatsAppClient({
  accessToken: process.env.WHATSAPP_TOKEN!, // ya no kapsoApiKey
  // no baseUrl = usa Meta directo
});

// NOTA: Perderás acceso a:
// - client.conversations.*
// - client.messages.query() / listByConversation()
// - client.contacts.*
// - client.calls.list() / get()
```

### Variables de Entorno para Multi-entorno

```typescript
// config.ts
export const config = {
  useKapso: process.env.USE_KAPSO === "true",
  kapsoApiKey: process.env.KAPSO_API_KEY,
  metaToken: process.env.META_ACCESS_TOKEN,
  baseUrl: process.env.USE_KAPSO === "true"
    ? "https://api.kapso.ai/meta/whatsapp"
    : undefined,
};

// client.ts
import { config } from "./config";

export const client = new WhatsAppClient({
  baseUrl: config.baseUrl,
  kapsoApiKey: config.kapsoApiKey,
  accessToken: config.metaToken,
});
```

### Docker Deployment

```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .

ENV NODE_ENV=production
ENV USE_KAPSO=true

EXPOSE 3000

CMD ["node", "dist/index.js"]
```

```yaml
# docker-compose.yml
version: '3.8'

services:
  whatsapp-service:
    build: .
    environment:
      - KAPSO_API_KEY=${KAPSO_API_KEY}
      - PHONE_NUMBER_ID=${PHONE_NUMBER_ID}
      - WABA_ID=${WABA_ID}
      - USE_KAPSO=true
    ports:
      - "3000:3000"
    restart: unless-stopped
```

---

## Recursos Adicionales

### Documentación Oficial

- [Kapso Docs](https://docs.kapso.ai/)
- [Meta WhatsApp Business API](https://developers.facebook.com/docs/whatsapp)
- [Flows Reference](./flows.md)

### Soporte

- GitHub Issues: [github.com/anthropics/whatsapp-cloud-api-js](https://github.com/anthropics/whatsapp-cloud-api-js)
- Kapso Support: [kapso.ai](https://kapso.ai/)

### Changelog

Ver [package.json](../package.json) para versión actual del SDK.

---

## Conclusión

Kapso proporciona una capa de funcionalidades avanzadas sobre el WhatsApp Cloud API de Meta, ideal para aplicaciones que necesitan:

- Historial persistente de mensajes
- Gestión de conversaciones
- Directorio de contactos
- Setup rápido sin complejidad de Meta
- Inbox integrado para equipos

El SDK `@kapso/whatsapp-cloud-api` soporta tanto Meta directo como Kapso proxy, permitiendo flexibilidad según tus necesidades.

¡Empieza a construir tu integración de WhatsApp hoy! 🚀
