# Sistema de Mensajería de Kapso

## Índice
1. [Tipos de Mensajes](#tipos-de-mensajes)
2. [Mensajes Interactivos](#mensajes-interactivos)
3. [Sistema de Templates](#sistema-de-templates)
4. [Media Management](#media-management)
5. [Reactions y Status](#reactions-y-status)
6. [Best Practices](#best-practices)

---

## Tipos de Mensajes

### 1. Text Messages

**Mensaje de texto simple**:
```typescript
await client.messages.sendText({
  phoneNumberId: "<PHONE_NUMBER_ID>",
  to: "+15551234567",
  body: "Hello from Kapso!",
  previewUrl: false  // true para mostrar preview de URLs
});
```

**Con preview de URL**:
```typescript
await client.messages.sendText({
  phoneNumberId: "<PHONE_NUMBER_ID>",
  to: "+15551234567",
  body: "Check out https://example.com",
  previewUrl: true  // Mostrará card de preview
});
```

**Estructura de respuesta**:
```json
{
  "messaging_product": "whatsapp",
  "contacts": [{
    "input": "+15551234567",
    "wa_id": "15551234567"
  }],
  "messages": [{
    "id": "wamid.HBgNMTU1NTEyMzQ1NjcVAgARGBI5QUJDREVGR0hJSktMTU5PUA=="
  }]
}
```

### 2. Image Messages

**Por Media ID** (recomendado para reutilización):
```typescript
// 1. Upload primero
const media = await client.media.upload({
  phoneNumberId: "<PHONE_NUMBER_ID>",
  type: "image",
  file: imageBlob,
  fileName: "product.jpg"
});

// 2. Enviar usando el ID
await client.messages.sendImage({
  phoneNumberId: "<PHONE_NUMBER_ID>",
  to: "+15551234567",
  image: {
    id: media.id,
    caption: "Check out our new product!"
  }
});
```

**Por URL** (más rápido, pero no reutilizable):
```typescript
await client.messages.sendImage({
  phoneNumberId: "<PHONE_NUMBER_ID>",
  to: "+15551234567",
  image: {
    link: "https://cdn.example.com/product.jpg",
    caption: "Limited time offer!"
  }
});
```

**Requisitos**:
- Formatos: JPEG, PNG
- Tamaño máximo: 5 MB
- HTTPS obligatorio para URLs
- Content-Type debe ser correcto

### 3. Video Messages

```typescript
await client.messages.sendVideo({
  phoneNumberId: "<PHONE_NUMBER_ID>",
  to: "+15551234567",
  video: {
    link: "https://cdn.example.com/promo.mp4",
    caption: "Watch our latest promo!"
  }
});
```

**Requisitos**:
- Formatos: MP4, 3GPP
- Tamaño máximo: 16 MB
- Codecs: H.264 video, AAC audio
- Duración recomendada: < 3 minutos

### 4. Audio Messages

```typescript
await client.messages.sendAudio({
  phoneNumberId: "<PHONE_NUMBER_ID>",
  to: "+15551234567",
  audio: {
    id: "<MEDIA_ID>"
  }
});
```

**Requisitos**:
- Formatos: AAC, M4A, AMR, MP3, OGG (OPUS)
- Tamaño máximo: 16 MB
- Para mensajes de voz: usar OGG con codec OPUS

### 5. Document Messages

```typescript
await client.messages.sendDocument({
  phoneNumberId: "<PHONE_NUMBER_ID>",
  to: "+15551234567",
  document: {
    link: "https://cdn.example.com/invoice.pdf",
    filename: "invoice_2024.pdf",
    caption: "Your invoice for January 2024"
  }
});
```

**Requisitos**:
- Formatos: PDF, DOC, DOCX, XLS, XLSX, PPT, PPTX, TXT
- Tamaño máximo: 100 MB
- `filename` es obligatorio

### 6. Sticker Messages

```typescript
await client.messages.sendSticker({
  phoneNumberId: "<PHONE_NUMBER_ID>",
  to: "+15551234567",
  sticker: {
    id: "<MEDIA_ID>"
  }
});
```

**Requisitos**:
- Formato: WebP estático o animado
- Tamaño máximo: 100 KB (estático), 500 KB (animado)
- Dimensiones: 512x512 px
- Fondo transparente recomendado

### 7. Location Messages

```typescript
await client.messages.sendLocation({
  phoneNumberId: "<PHONE_NUMBER_ID>",
  to: "+15551234567",
  location: {
    latitude: 37.7749,
    longitude: -122.4194,
    name: "Kapso HQ",
    address: "123 Main St, San Francisco, CA 94102"
  }
});
```

**Campos**:
- `latitude`: Obligatorio, rango -90 a 90
- `longitude`: Obligatorio, rango -180 a 180
- `name`: Opcional, nombre del lugar
- `address`: Opcional, dirección legible

### 8. Contact Messages

```typescript
await client.messages.sendContacts({
  phoneNumberId: "<PHONE_NUMBER_ID>",
  to: "+15551234567",
  contacts: [
    {
      name: {
        formattedName: "John Doe",
        firstName: "John",
        lastName: "Doe"
      },
      phones: [
        {
          phone: "+15559876543",
          type: "WORK",
          waId: "15559876543"
        }
      ],
      emails: [
        {
          email: "john@example.com",
          type: "WORK"
        }
      ],
      urls: [
        {
          url: "https://example.com",
          type: "WORK"
        }
      ],
      org: {
        company: "Kapso Inc",
        title: "CEO"
      }
    }
  ]
});
```

**Estructura completa de contacto**:
```typescript
interface Contact {
  name: {
    formattedName: string;    // Obligatorio
    firstName?: string;
    lastName?: string;
    middleName?: string;
    suffix?: string;
    prefix?: string;
  };
  phones?: Array<{
    phone: string;
    type?: "CELL" | "MAIN" | "IPHONE" | "HOME" | "WORK";
    waId?: string;
  }>;
  emails?: Array<{
    email: string;
    type?: "HOME" | "WORK";
  }>;
  urls?: Array<{
    url: string;
    type?: "HOME" | "WORK";
  }>;
  addresses?: Array<{
    street?: string;
    city?: string;
    state?: string;
    zip?: string;
    country?: string;
    countryCode?: string;
    type?: "HOME" | "WORK";
  }>;
  org?: {
    company?: string;
    department?: string;
    title?: string;
  };
  birthday?: string;  // YYYY-MM-DD
}
```

### 9. Reaction Messages

```typescript
await client.messages.sendReaction({
  phoneNumberId: "<PHONE_NUMBER_ID>",
  to: "+15551234567",
  reaction: {
    messageId: "wamid.HBgNMTU1NTEyMzQ1NjcVAgARGBI...",
    emoji: "👍"
  }
});
```

**Para remover una reacción**:
```typescript
await client.messages.sendReaction({
  phoneNumberId: "<PHONE_NUMBER_ID>",
  to: "+15551234567",
  reaction: {
    messageId: "wamid.HBgNMTU1NTEyMzQ1NjcVAgARGBI...",
    emoji: ""  // String vacío remueve la reacción
  }
});
```

**Emojis soportados**:
- Cualquier emoji Unicode estándar
- Solo 1 emoji por mensaje
- Usuario puede cambiar su reacción

---

## Mensajes Interactivos

### 1. Interactive Buttons

**Hasta 3 botones de respuesta rápida**:

```typescript
await client.messages.sendInteractiveButtons({
  phoneNumberId: "<PHONE_NUMBER_ID>",
  to: "+15551234567",
  header: {
    type: "text",
    text: "Order Confirmation"
  },
  bodyText: "Your order #12345 is ready. What would you like to do?",
  footerText: "Reply within 24 hours",
  buttons: [
    {
      id: "confirm",
      title: "Confirm Pickup"
    },
    {
      id: "reschedule",
      title: "Reschedule"
    },
    {
      id: "cancel",
      title: "Cancel Order"
    }
  ]
});
```

**Con header de imagen**:
```typescript
await client.messages.sendInteractiveButtons({
  phoneNumberId: "<PHONE_NUMBER_ID>",
  to: "+15551234567",
  header: {
    type: "image",
    image: {
      link: "https://cdn.example.com/product.jpg"
    }
  },
  bodyText: "Interested in this product?",
  buttons: [
    { id: "yes", title: "Yes, I want it" },
    { id: "no", title: "No, thanks" }
  ]
});
```

**Headers soportados**:
- `text`: Texto plano (máx 60 caracteres)
- `image`: Imagen (id o link)
- `video`: Video (id o link)
- `document`: Documento (id o link)

**Limitaciones**:
- Máximo 3 botones
- Título de botón: máx 20 caracteres
- ID de botón: máx 256 caracteres
- Body text: máx 1024 caracteres
- Footer text: máx 60 caracteres

### 2. Interactive List

**Hasta 10 opciones en un menú**:

```typescript
await client.messages.sendInteractiveList({
  phoneNumberId: "<PHONE_NUMBER_ID>",
  to: "+15551234567",
  header: {
    type: "text",
    text: "Our Services"
  },
  bodyText: "Select the service you're interested in:",
  footerText: "We're here to help",
  buttonText: "View Services",  // Texto del botón para abrir lista
  sections: [
    {
      title: "Popular Services",
      rows: [
        {
          id: "web_dev",
          title: "Web Development",
          description: "Custom web applications"
        },
        {
          id: "mobile_dev",
          title: "Mobile Development",
          description: "iOS and Android apps"
        },
        {
          id: "consulting",
          title: "Tech Consulting",
          description: "Strategic technology advice"
        }
      ]
    },
    {
      title: "Other Services",
      rows: [
        {
          id: "design",
          title: "UI/UX Design"
        },
        {
          id: "seo",
          title: "SEO Optimization"
        }
      ]
    }
  ]
});
```

**Limitaciones**:
- Máximo 10 secciones
- Máximo 10 rows total (combinadas de todas las secciones)
- Title de section: máx 24 caracteres
- Title de row: máx 24 caracteres
- Description de row: máx 72 caracteres
- Button text: máx 20 caracteres

### 3. Interactive CTA URL

**Botón que abre una URL**:

```typescript
await client.messages.sendInteractiveCtaUrl({
  phoneNumberId: "<PHONE_NUMBER_ID>",
  to: "+15551234567",
  header: {
    type: "image",
    image: {
      link: "https://cdn.example.com/event-banner.jpg"
    }
  },
  bodyText: "Join us for our annual conference. Reserve your spot today!",
  footerText: "Limited seats available",
  parameters: {
    displayText: "Reserve Now",
    url: "https://events.example.com/conference-2024?utm_source=whatsapp"
  }
});
```

**Características**:
- URL se abre en el navegador del usuario
- Soporta parámetros UTM para tracking
- Display text: máx 20 caracteres
- URL debe ser HTTPS

### 4. Product Messages

**Mensaje de un solo producto**:

```typescript
await client.messages.sendInteractiveProduct({
  phoneNumberId: "<PHONE_NUMBER_ID>",
  to: "+15551234567",
  bodyText: "Check out this amazing product!",
  footerText: "Shop now",
  parameters: {
    catalogId: "1234567890",
    productRetailerId: "SKU-ABC-123"
  }
});
```

**Mensaje multi-producto (hasta 30)**:

```typescript
await client.messages.sendInteractiveProductList({
  phoneNumberId: "<PHONE_NUMBER_ID>",
  to: "+15551234567",
  header: {
    type: "text",
    text: "Summer Collection"
  },
  bodyText: "Browse our latest arrivals",
  parameters: {
    catalogId: "1234567890",
    sections: [
      {
        title: "Dresses",
        productItems: [
          { productRetailerId: "DRESS-001" },
          { productRetailerId: "DRESS-002" }
        ]
      },
      {
        title: "Shoes",
        productItems: [
          { productRetailerId: "SHOE-001" },
          { productRetailerId: "SHOE-002" }
        ]
      }
    ]
  }
});
```

**Catalog Message** (muestra todo el catálogo):

```typescript
await client.messages.sendInteractiveCatalogMessage({
  phoneNumberId: "<PHONE_NUMBER_ID>",
  to: "+15551234567",
  bodyText: "Browse our complete catalog",
  footerText: "New items added weekly",
  parameters: {
    thumbnailProductRetailerId: "FEATURED-001"  // Producto destacado
  }
});
```

**Requisitos**:
- Catálogo debe estar configurado en Meta Commerce Manager
- `catalogId` obtenido de Commerce Manager
- `productRetailerId` debe existir en el catálogo

### 5. WhatsApp Flows

**Experiencias interactivas complejas**:

```typescript
await client.messages.sendInteractiveFlow({
  phoneNumberId: "<PHONE_NUMBER_ID>",
  to: "+15551234567",
  header: {
    type: "text",
    text: "Customer Feedback"
  },
  bodyText: "We'd love to hear your thoughts! Complete our quick survey.",
  footerText: "Takes less than 2 minutes",
  parameters: {
    flowId: "987654321",
    flowCta: "Start Survey",
    flowToken: "unique-session-token-123",
    flowAction: "navigate",
    flowActionPayload: {
      screen: "WELCOME_SCREEN",
      data: {
        customerName: "John Doe",
        orderId: "ORD-12345"
      }
    }
  }
});
```

**Flow Message con modo "data_exchange"**:

```typescript
await client.messages.sendInteractiveFlow({
  phoneNumberId: "<PHONE_NUMBER_ID>",
  to: "+15551234567",
  bodyText: "Update your shipping address",
  parameters: {
    flowId: "987654321",
    flowCta: "Update Address",
    flowToken: "session-xyz",
    flowAction: "data_exchange",  // Usuario regresa a WhatsApp después
    flowActionPayload: {
      screen: "ADDRESS_FORM"
    }
  }
});
```

**Flow Actions**:
- `navigate`: Abre el Flow, usuario permanece ahí
- `data_exchange`: Abre el Flow, datos regresan a WhatsApp

---

## Sistema de Templates

Ver detalles completos en [KAPSO_TEMPLATES.md](./KAPSO_TEMPLATES.md)

### Envío rápido de template

```typescript
import { buildTemplateSendPayload } from '@kapso/whatsapp-cloud-api';

// Template con parámetros posicionales
const template = buildTemplateSendPayload({
  name: 'order_update',
  language: 'en_US',
  body: [
    { type: 'text', text: 'John Doe' },       // {{1}}
    { type: 'text', text: 'ORD-12345' },      // {{2}}
    { type: 'text', text: 'Shipped' }         // {{3}}
  ]
});

await client.messages.sendTemplate({
  phoneNumberId: "<PHONE_NUMBER_ID>",
  to: "+15551234567",
  template
});
```

**Template con parámetros nombrados**:

```typescript
const template = buildTemplateSendPayload({
  name: 'welcome_message',
  language: 'en_US',
  body: [
    { type: 'text', text: 'Jane', parameterName: 'firstName' },
    { type: 'text', text: 'SAVE20', parameterName: 'discountCode' }
  ]
});
```

---

## Media Management

### Upload Media

```typescript
// Desde File (Node.js)
import fs from 'fs';

const fileBuffer = fs.readFileSync('./image.jpg');
const blob = new Blob([fileBuffer], { type: 'image/jpeg' });

const media = await client.media.upload({
  phoneNumberId: "<PHONE_NUMBER_ID>",
  type: "image",
  file: blob,
  fileName: "product-image.jpg"
});

console.log(media.id);  // Meta media ID
```

```typescript
// Desde URL (browser)
const response = await fetch('https://example.com/image.jpg');
const blob = await response.blob();

const media = await client.media.upload({
  phoneNumberId: "<PHONE_NUMBER_ID>",
  type: "image",
  file: blob,
  fileName: "downloaded-image.jpg"
});
```

### Get Media Metadata

```typescript
const metadata = await client.media.get({
  mediaId: "<MEDIA_ID>",
  phoneNumberId: "<PHONE_NUMBER_ID>"  // Requerido con Kapso proxy
});

console.log(metadata);
// {
//   messagingProduct: "whatsapp",
//   url: "https://lookaside.fbsbx.com/...",
//   mimeType: "image/jpeg",
//   sha256: "abc123...",
//   fileSize: 123456,
//   id: "<MEDIA_ID>"
// }
```

### Download Media

```typescript
// Como ArrayBuffer (default)
const bytes = await client.media.download({
  mediaId: "<MEDIA_ID>",
  phoneNumberId: "<PHONE_NUMBER_ID>"
});

// Como Blob
const blob = await client.media.download({
  mediaId: "<MEDIA_ID>",
  phoneNumberId: "<PHONE_NUMBER_ID>",
  as: "blob"
});

// Como Response (para streaming)
const response = await client.media.download({
  mediaId: "<MEDIA_ID>",
  phoneNumberId: "<PHONE_NUMBER_ID>",
  as: "response"
});
```

**Desde mensaje recibido**:

```typescript
// En webhook handler
const events = normalizeWebhook(payload);

for (const message of events.messages) {
  if (message.type === 'image' && message.image?.id) {
    // Opción 1: URL directa (solo con Kapso)
    if (message.kapso?.mediaUrl) {
      console.log('Direct URL:', message.kapso.mediaUrl);
    }

    // Opción 2: Download bytes
    const bytes = await client.media.download({
      mediaId: message.image.id,
      phoneNumberId: "<PHONE_NUMBER_ID>"
    });

    // Guardar en disco, upload a S3, etc.
  }
}
```

### Delete Media

```typescript
await client.media.delete({
  mediaId: "<MEDIA_ID>",
  phoneNumberId: "<PHONE_NUMBER_ID>"
});
```

**Nota**: Meta elimina media automáticamente después de 30 días.

---

## Reactions y Status

### Mark Message as Read

```typescript
await client.messages.markRead({
  phoneNumberId: "<PHONE_NUMBER_ID>",
  messageId: "wamid.HBgNMTU1NTEyMzQ1NjcVAgARGBI..."
});
```

### Typing Indicator

```typescript
await client.messages.markRead({
  phoneNumberId: "<PHONE_NUMBER_ID>",
  messageId: "wamid.HBgNMTU1NTEyMzQ1NjcVAgARGBI...",
  typingIndicator: {
    type: "text"  // Muestra "typing..." por 5 segundos
  }
});
```

**Nota**: El typing indicator solo dura 5 segundos. Para operaciones largas, envíalo múltiples veces.

---

## Best Practices

### 1. Message Delivery

**Orden de entrega**:
- WhatsApp no garantiza orden de entrega
- Usa timestamps para ordenar en tu lado
- No dependas de entrega secuencial

**Retry Logic**:
```typescript
async function sendWithRetry(sendFn, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await sendFn();
    } catch (error) {
      if (i === maxRetries - 1) throw error;
      await sleep(Math.pow(2, i) * 1000);  // Exponential backoff
    }
  }
}

await sendWithRetry(() =>
  client.messages.sendText({
    phoneNumberId: "<PHONE_NUMBER_ID>",
    to: "+15551234567",
    body: "Hello!"
  })
);
```

### 2. Media Best Practices

**Optimización de imágenes**:
- Comprimir antes de enviar
- Usar formatos modernos (WebP para stickers)
- Thumbnails para preview

**Reutilización**:
```typescript
// ❌ Mal: Upload cada vez
for (const customer of customers) {
  const media = await client.media.upload({...});
  await client.messages.sendImage({ image: { id: media.id } });
}

// ✅ Bien: Upload una vez, reutilizar ID
const media = await client.media.upload({...});
for (const customer of customers) {
  await client.messages.sendImage({
    phoneNumberId: "<PHONE_NUMBER_ID>",
    to: customer.phone,
    image: { id: media.id }
  });
}
```

### 3. Interactive Messages

**Manejo de respuestas**:
```typescript
// En webhook handler
const events = normalizeWebhook(payload);

for (const message of events.messages) {
  if (message.type === 'interactive') {
    const { type, buttonReply, listReply } = message.interactive;

    if (type === 'button_reply' && buttonReply) {
      const buttonId = buttonReply.id;

      switch (buttonId) {
        case 'confirm':
          await handleConfirmation(message.from);
          break;
        case 'cancel':
          await handleCancellation(message.from);
          break;
      }
    }

    if (type === 'list_reply' && listReply) {
      const selectedId = listReply.id;
      await handleListSelection(message.from, selectedId);
    }
  }
}
```

### 4. Template Usage

**Ventana de 24 horas**:
- Sin template: Solo dentro de 24h desde último mensaje del usuario
- Con template: Puedes iniciar conversación en cualquier momento

**Categorías de templates**:
- `MARKETING`: Promociones, ofertas (requiere opt-in)
- `UTILITY`: Updates de cuenta, transacciones
- `AUTHENTICATION`: OTPs, códigos de verificación

**Rate limits**:
- Marketing: ~1000 usuarios únicos/día (crece con tier)
- Utility: Sin límite práctico
- Authentication: ~100,000/día

### 5. Error Handling

```typescript
try {
  await client.messages.sendText({
    phoneNumberId: "<PHONE_NUMBER_ID>",
    to: "+15551234567",
    body: "Hello!"
  });
} catch (error) {
  if (error.message.includes('status 400')) {
    // Invalid request
    console.error('Invalid message format');
  } else if (error.message.includes('status 401')) {
    // Auth error
    console.error('Invalid credentials');
  } else if (error.message.includes('status 429')) {
    // Rate limit
    console.error('Rate limited, retry later');
  } else if (error.message.includes('status 500')) {
    // Meta API error
    console.error('Meta API error, retry');
  }
}
```

**Errores comunes**:
- `131047`: El número no tiene WhatsApp
- `131056`: Mensaje de template requiere parámetros
- `132000`: Número bloqueado por usuario
- `133016`: Template pausado o rechazado

### 6. Performance

**Batching**:
```typescript
// ❌ Mal: Secuencial
for (const customer of customers) {
  await client.messages.sendText({...});
}

// ✅ Bien: Paralelo (con rate limiting)
const chunks = chunkArray(customers, 10);  // 10 concurrent
for (const chunk of chunks) {
  await Promise.all(
    chunk.map(customer =>
      client.messages.sendText({
        phoneNumberId: "<PHONE_NUMBER_ID>",
        to: customer.phone,
        body: `Hello ${customer.name}!`
      })
    )
  );
  await sleep(1000);  // 1 segundo entre batches
}
```

**Caching**:
- Cache media IDs para reutilización
- Cache templates aprobados
- Cache contact info

### 7. Seguridad

**Validación de números**:
```typescript
function isValidE164(phone: string): boolean {
  return /^\+[1-9]\d{1,14}$/.test(phone);
}

if (!isValidE164(customerPhone)) {
  throw new Error('Invalid phone number format');
}
```

**Sanitización de contenido**:
```typescript
function sanitizeMessage(text: string): string {
  // Remover caracteres de control
  return text.replace(/[\x00-\x1F\x7F]/g, '');
}

await client.messages.sendText({
  phoneNumberId: "<PHONE_NUMBER_ID>",
  to: "+15551234567",
  body: sanitizeMessage(userInput)
});
```

**Límites de contenido**:
- Text body: 4096 caracteres (recomendado: <1000 para mejor UX)
- Caption: 1024 caracteres
- Button title: 20 caracteres
- Header text: 60 caracteres
