# WhatsApp Flows en Kapso

## Índice
1. [¿Qué son WhatsApp Flows?](#qué-son-whatsapp-flows)
2. [Arquitectura de Flows](#arquitectura-de-flows)
3. [Authoring Flow JSON](#authoring-flow-json)
4. [Deploy y Management](#deploy-y-management)
5. [Data Endpoint](#data-endpoint)
6. [Componentes Disponibles](#componentes-disponibles)
7. [Best Practices](#best-practices)
8. [Casos de Uso](#casos-de-uso)

---

## ¿Qué son WhatsApp Flows?

**WhatsApp Flows** son experiencias interactivas complejas que se ejecutan dentro de WhatsApp, permitiendo a los usuarios completar tareas multi-paso sin salir de la aplicación.

### Características Principales

- **Formularios complejos**: Recolección de datos estructurados
- **Navegación multi-pantalla**: Flujos de varios pasos
- **Validación**: Validación de input en tiempo real
- **Media Upload**: PhotoPicker y DocumentPicker
- **Personalización**: Contenido dinámico basado en datos del usuario
- **Encriptación**: End-to-end encrypted

### Ventajas vs Mensajes Interactivos

| Feature | Interactive Messages | Flows |
|---------|---------------------|-------|
| **Pasos** | 1 paso (botones/lista) | Multi-paso |
| **Inputs** | Botones predefinidos | Text, números, fecha, etc. |
| **Validación** | No | Sí, en tiempo real |
| **Media** | Solo envío | Upload bidireccional |
| **UX** | En chat | Pantalla completa |
| **Complejidad** | Simple | Compleja |

### Casos de Uso Ideales

✅ **Buenos usos**:
- Formularios de registro
- Encuestas de satisfacción (CSAT)
- Recolección de documentos (KYC)
- Configuración de cuenta
- Pedidos personalizados
- Actualización de perfil

❌ **Malos usos**:
- Simple sí/no (usa botones)
- Lista de opciones (usa list message)
- Contenido estático (usa text/media)

---

## Arquitectura de Flows

### Componentes del Sistema

```
┌─────────────────────────────────────────────────────────────┐
│                    AUTHORING & DEPLOY                       │
│                                                             │
│  Developer → Flow JSON (camelCase)                         │
│       ↓                                                     │
│  SDK → Normalize to Meta format                            │
│       ↓                                                     │
│  Upload → Meta Graph API                                   │
│       ↓                                                     │
│  Publish → Flow goes live                                  │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                    RUNTIME EXECUTION                        │
│                                                             │
│  User clicks Flow button in WhatsApp                       │
│       ↓                                                     │
│  WhatsApp loads Flow (encrypted)                           │
│       ↓                                                     │
│  User interacts (fills forms, uploads, etc.)               │
│       ↓                                                     │
│  On data exchange → Data Endpoint callback                 │
│       ↓                                                     │
│  Your server processes & responds                          │
│       ↓                                                     │
│  Flow continues or completes                               │
│       ↓                                                     │
│  Completion data → Webhook                                 │
└─────────────────────────────────────────────────────────────┘
```

### Flow Lifecycle

1. **Create**: Crear Flow con nombre y categoría
2. **Update Asset**: Subir/actualizar Flow JSON
3. **Validate**: Meta valida estructura y contenido
4. **Publish**: Publicar Flow para uso
5. **Send**: Enviar Flow message a usuarios
6. **Execute**: Usuario interactúa
7. **Complete**: Usuario completa o cancela
8. **Webhook**: Datos de completion llegan

---

## Authoring Flow JSON

### Estructura Básica

```typescript
{
  version: "7.2",  // Versión de Flow JSON
  dataApiVersion: "3.0",  // Versión de Data API
  routingModel: {
    // Configuración de routing (opcional)
  },
  screens: [
    {
      id: "SCREEN_ID",
      title: "Screen Title",
      terminal: false,  // true si es pantalla final
      data: {},  // Datos iniciales
      layout: {
        type: "SingleColumnLayout",
        children: [
          // Componentes aquí
        ]
      }
    }
  ]
}
```

### Ejemplo: CSAT Simple

```typescript
const csatFlow = {
  version: "7.2",
  screens: [
    {
      id: "CSAT",
      title: "Customer Satisfaction",
      terminal: true,
      layout: {
        type: "SingleColumnLayout",
        children: [
          {
            type: "TextHeading",
            text: "How was your experience?"
          },
          {
            type: "RadioButtonsGroup",
            name: "rating",
            label: "Please rate us",
            required: true,
            dataSource: [
              { id: "excellent", title: "😍 Excellent" },
              { id: "good", title: "😊 Good" },
              { id: "okay", title: "😐 Okay" },
              { id: "poor", title: "😞 Poor" }
            ]
          },
          {
            type: "TextArea",
            name: "feedback",
            label: "Additional feedback (optional)",
            required: false,
            minChars: 0,
            maxChars: 500
          },
          {
            type: "Footer",
            label: "Submit",
            onClickAction: {
              name: "complete",
              payload: {
                rating: "${form.rating}",
                feedback: "${form.feedback}"
              }
            }
          }
        ]
      }
    }
  ]
};
```

### Ejemplo: Multi-Step Form

```typescript
const registrationFlow = {
  version: "7.2",
  dataApiVersion: "3.0",
  screens: [
    // Screen 1: Personal Info
    {
      id: "PERSONAL_INFO",
      title: "Personal Information",
      terminal: false,
      data: {},
      layout: {
        type: "SingleColumnLayout",
        children: [
          {
            type: "TextInput",
            name: "firstName",
            label: "First Name",
            required: true,
            inputType: "text"
          },
          {
            type: "TextInput",
            name: "lastName",
            label: "Last Name",
            required: true,
            inputType: "text"
          },
          {
            type: "DatePicker",
            name: "birthDate",
            label: "Date of Birth",
            required: true,
            minDate: "1900-01-01",
            maxDate: "2010-01-01"
          },
          {
            type: "Footer",
            label: "Next",
            onClickAction: {
              name: "navigate",
              next: {
                type: "screen",
                name: "CONTACT_INFO"
              },
              payload: {
                firstName: "${form.firstName}",
                lastName: "${form.lastName}",
                birthDate: "${form.birthDate}"
              }
            }
          }
        ]
      }
    },

    // Screen 2: Contact Info
    {
      id: "CONTACT_INFO",
      title: "Contact Information",
      terminal: false,
      data: {
        firstName: ""  // Will be populated from previous screen
      },
      layout: {
        type: "SingleColumnLayout",
        children: [
          {
            type: "TextHeading",
            text: "Hello ${data.firstName}!"
          },
          {
            type: "TextInput",
            name: "email",
            label: "Email",
            required: true,
            inputType: "email"
          },
          {
            type: "TextInput",
            name: "phone",
            label: "Phone Number",
            required: true,
            inputType: "phone"
          },
          {
            type: "Footer",
            label: "Submit",
            onClickAction: {
              name: "data_exchange",
              payload: {
                email: "${form.email}",
                phone: "${form.phone}"
              }
            }
          }
        ]
      }
    },

    // Screen 3: Confirmation
    {
      id: "CONFIRMATION",
      title: "Thank You!",
      terminal: true,
      data: {
        confirmationNumber: ""
      },
      layout: {
        type: "SingleColumnLayout",
        children: [
          {
            type: "TextHeading",
            text: "Registration Complete!"
          },
          {
            type: "TextBody",
            text: "Confirmation #: ${data.confirmationNumber}"
          },
          {
            type: "Footer",
            label: "Done",
            onClickAction: {
              name: "complete",
              payload: {}
            }
          }
        ]
      }
    }
  ]
};
```

### Ejemplo: Photo Upload

```typescript
const photoUploadFlow = {
  version: "7.2",
  dataApiVersion: "3.0",
  screens: [
    {
      id: "UPLOAD_PHOTOS",
      title: "Upload Photos",
      terminal: true,
      layout: {
        type: "SingleColumnLayout",
        children: [
          {
            type: "TextHeading",
            text: "Upload your documents"
          },
          {
            type: "PhotoPicker",
            name: "photos",
            label: "Select photos",
            description: "Upload front and back of your ID",
            minUploadedPhotos: 2,
            maxUploadedPhotos: 2,
            maxFileSizeKb: 10240  // 10 MB
          },
          {
            type: "Footer",
            label: "Submit",
            onClickAction: {
              name: "data_exchange",
              payload: {
                photos: "${form.photos}"
              }
            }
          }
        ]
      }
    }
  ]
};
```

---

## Deploy y Management

### Deploy Automático (Recomendado)

```typescript
import { WhatsAppClient } from '@kapso/whatsapp-cloud-api';
import flowJson from './flows/csat.flow';

const client = new WhatsAppClient({
  accessToken: process.env.WHATSAPP_TOKEN!
});

// Deploy idempotente: solo actualiza si el JSON cambió
const result = await client.flows.deploy(flowJson, {
  wabaId: process.env.WABA_ID!,
  name: 'csat-flow',
  publish: true,  // Publicar automáticamente
  preview: true   // Generar preview URL
});

console.log('Flow ID:', result.flowId);
console.log('Preview URL:', result.previewUrl);
console.log('Status:', result.status);
console.log('Validation errors:', result.validationErrors);
```

**Características del deploy**:
- ✅ Idempotente: detecta si JSON cambió vía content hash
- ✅ Skip upload si no hay cambios
- ✅ Validación automática
- ✅ Opción de auto-publish
- ✅ Preview URL generation

### Deploy Manual (Granular Control)

```typescript
// 1. Crear Flow
const flow = await client.flows.create({
  wabaId: process.env.WABA_ID!,
  name: 'Customer Survey',
  categories: ['SURVEY']
});

console.log('Flow ID:', flow.id);

// 2. Upload Flow JSON
await client.flows.updateAsset({
  flowId: flow.id,
  json: flowJson
});

// 3. Publicar
await client.flows.publish({
  flowId: flow.id
});

// 4. Generar Preview
const preview = await client.flows.preview({
  flowId: flow.id,
  interactive: true,
  params: {
    flowAction: 'navigate',
    flowActionPayload: {
      screen: 'WELCOME',
      data: {}
    }
  }
});

console.log('Preview URL:', preview.previewUrl);
```

### Listar Flows

```typescript
const flows = await client.flows.list({
  wabaId: process.env.WABA_ID!,
  limit: 20
});

for (const flow of flows.data) {
  console.log(`${flow.name} (${flow.id}): ${flow.status}`);
}
```

### Obtener Flow

```typescript
const flow = await client.flows.get({
  flowId: '123456789'
});

console.log('Name:', flow.name);
console.log('Status:', flow.status);
console.log('Validation errors:', flow.validationErrors);
```

### Enviar Flow Message

```typescript
import { FlowInteractiveInput } from '@kapso/whatsapp-cloud-api';

const message: FlowInteractiveInput = {
  phoneNumberId: process.env.PHONE_NUMBER_ID!,
  to: '+15551234567',
  bodyText: 'We value your feedback! Please take our quick survey.',
  footerText: 'Takes less than 1 minute',
  parameters: {
    flowId: '123456789',
    flowCta: 'Start Survey',
    flowToken: `survey-${Date.now()}`,  // Unique token per session
    flowAction: 'navigate',
    flowActionPayload: {
      screen: 'WELCOME',
      data: {
        customerName: 'John Doe',
        orderId: 'ORD-12345'
      }
    }
  }
};

await client.messages.sendInteractiveFlow(message);
```

**Flow Actions**:
- `navigate`: Abre Flow, usuario navega dentro
- `data_exchange`: Abre Flow, intercambia datos, regresa a WhatsApp

---

## Data Endpoint

### ¿Qué es el Data Endpoint?

Endpoint en tu servidor que recibe callbacks de WhatsApp cuando:
- Usuario inicia el Flow (`INIT`)
- Usuario navega entre pantallas (`data_exchange` action)
- Usuario completa el Flow (`COMPLETE`)

### Setup

```typescript
import express from 'express';
import { receiveFlowEvent, respondToFlow } from '@kapso/whatsapp-cloud-api/server';

const app = express();
const PHONE_NUMBER_ID = process.env.PHONE_NUMBER_ID!;
const FLOW_PRIVATE_KEY = process.env.FLOW_PRIVATE_KEY_PEM!;

app.post('/flows/data-endpoint',
  express.raw({ type: '*/*' }),
  async (req, res) => {
    try {
      // 1. Decrypt and normalize payload
      const ctx = await receiveFlowEvent({
        rawBody: req.body as Buffer,
        phoneNumberId: PHONE_NUMBER_ID,
        getPrivateKey: async () => FLOW_PRIVATE_KEY
      });

      // 2. Handle different actions
      let responseData = {};

      if (ctx.action === 'INIT') {
        // Flow iniciado
        responseData = await handleFlowInit(ctx);
      }

      else if (ctx.action === 'data_exchange') {
        // Usuario navegó a nueva pantalla
        responseData = await handleDataExchange(ctx);
      }

      else if (ctx.action === 'COMPLETE') {
        // Usuario completó el Flow
        await handleFlowComplete(ctx);
      }

      // 3. Send response
      const reply = respondToFlow({
        screen: ctx.screen,
        data: responseData
      });

      res.status(reply.status)
         .set(reply.headers)
         .send(reply.body);

    } catch (error) {
      console.error('Flow endpoint error:', error);

      // Error handling
      if (error instanceof Error && 'status' in error) {
        const flowError = error as any;
        return res.status(flowError.status)
                  .set(flowError.headers)
                  .send(flowError.body);
      }

      res.status(500).send({ error: 'Internal error' });
    }
  }
);

async function handleFlowInit(ctx: any) {
  console.log('Flow initiated by:', ctx.flowToken);

  // Retornar datos iniciales para el Flow
  return {
    customerName: 'John Doe',
    orderId: 'ORD-12345'
  };
}

async function handleDataExchange(ctx: any) {
  console.log('Data exchange on screen:', ctx.screen);
  console.log('Form data:', ctx.form);

  // Ejemplo: validar email
  if (ctx.screen === 'CONTACT_INFO') {
    const { email, phone } = ctx.form;

    // Validar email
    if (!email.includes('@')) {
      throw new Error('Invalid email');
    }

    // Guardar en DB
    const confirmationNumber = await saveRegistration({
      email,
      phone
    });

    // Retornar datos para siguiente pantalla
    return {
      confirmationNumber
    };
  }

  return {};
}

async function handleFlowComplete(ctx: any) {
  console.log('Flow completed');
  console.log('Final data:', ctx.form);

  // Procesar datos finales
  const { rating, feedback } = ctx.form;

  await saveFeedback({
    rating,
    feedback,
    userId: ctx.flowToken
  });

  // Opcional: enviar mensaje de confirmación
  await client.messages.sendText({
    phoneNumberId: PHONE_NUMBER_ID,
    to: ctx.from,  // Usuario que completó el Flow
    body: 'Thank you for your feedback!'
  });
}

app.listen(3000);
```

### Context Object

```typescript
interface FlowEventContext {
  version: string;
  action: 'INIT' | 'data_exchange' | 'COMPLETE';
  screen: string;
  flowToken: string;

  // Form data (camelCased)
  form: Record<string, any>;

  // User info
  from: string;  // WhatsApp ID

  // Raw decrypted payload
  raw: any;
}
```

### Response Format

```typescript
const reply = respondToFlow({
  screen: 'NEXT_SCREEN',  // Screen ID para navegar
  data: {
    // Datos para poblar la pantalla
    userName: 'John',
    balance: 100.50
  }
});

// reply contiene:
{
  status: 200,
  headers: { 'Content-Type': 'application/json' },
  body: '{"version":"3.0","screen":"NEXT_SCREEN","data":{...}}'
}
```

### Error Handling

```typescript
// 421: Decryption error
// 432: Invalid signature/HMAC
// 427: Invalid flow token
// 400: Validation error

try {
  const ctx = await receiveFlowEvent({...});
} catch (error) {
  if (error.status === 421) {
    console.error('Decryption failed - check private key');
  } else if (error.status === 432) {
    console.error('Invalid signature - request may be spoofed');
  }

  // Re-throw para enviar error response correcto
  throw error;
}
```

### Media Handling

**PhotoPicker/DocumentPicker**:

```typescript
async function handleDataExchange(ctx: any) {
  if (ctx.screen === 'UPLOAD_SCREEN') {
    const { photos } = ctx.form;

    // photos es array de descriptores
    for (const photo of photos) {
      const mediaBytes = await downloadFlowMedia({
        cdnUrl: photo.cdnUrl,
        encryptionMetadata: photo.encryptionMetadata
      });

      // Guardar en S3, validar, etc.
      await uploadToS3(mediaBytes, `user-uploads/${ctx.flowToken}/${photo.id}.jpg`);
    }

    return {
      uploadedCount: photos.length
    };
  }
}
```

---

## Componentes Disponibles

### Layout

#### SingleColumnLayout
```typescript
{
  type: "SingleColumnLayout",
  children: [/* components */]
}
```

### Text Components

#### TextHeading
```typescript
{
  type: "TextHeading",
  text: "Welcome!",
  visible: true  // opcional, default: true
}
```

#### TextSubheading
```typescript
{
  type: "TextSubheading",
  text: "Please fill out the form below"
}
```

#### TextBody
```typescript
{
  type: "TextBody",
  text: "Your order ${data.orderId} is ready for pickup."
}
```

#### TextCaption
```typescript
{
  type: "TextCaption",
  text: "* Required field"
}
```

### Input Components

#### TextInput
```typescript
{
  type: "TextInput",
  name: "email",
  label: "Email Address",
  required: true,
  inputType: "email",  // text, email, number, password, passcode, phone
  helperText: "We'll never share your email",
  minChars: 5,
  maxChars: 100
}
```

#### TextArea
```typescript
{
  type: "TextArea",
  name: "comments",
  label: "Additional Comments",
  required: false,
  maxChars: 500,
  minChars: 0
}
```

#### CheckboxGroup
```typescript
{
  type: "CheckboxGroup",
  name: "interests",
  label: "Select your interests",
  required: false,
  minSelectedItems: 1,
  maxSelectedItems: 3,
  dataSource: [
    { id: "tech", title: "Technology", description: "Latest tech news" },
    { id: "sports", title: "Sports" },
    { id: "music", title: "Music" }
  ]
}
```

#### RadioButtonsGroup
```typescript
{
  type: "RadioButtonsGroup",
  name: "size",
  label: "Select Size",
  required: true,
  dataSource: [
    { id: "s", title: "Small" },
    { id: "m", title: "Medium" },
    { id: "l", title: "Large" }
  ]
}
```

#### Dropdown
```typescript
{
  type: "Dropdown",
  name: "country",
  label: "Country",
  required: true,
  dataSource: [
    { id: "us", title: "United States" },
    { id: "ca", title: "Canada" },
    { id: "mx", title: "Mexico" }
  ]
}
```

#### DatePicker
```typescript
{
  type: "DatePicker",
  name: "appointmentDate",
  label: "Select Date",
  required: true,
  minDate: "2024-01-01",
  maxDate: "2024-12-31",
  unavailableDates: ["2024-07-04", "2024-12-25"]  // Holidays
}
```

#### OptIn
```typescript
{
  type: "OptIn",
  name: "terms",
  label: "I agree to the Terms and Conditions",
  required: true,
  onFlowTermsAndConditions: true  // Muestra link a términos
}
```

### Media Components

#### PhotoPicker
```typescript
{
  type: "PhotoPicker",
  name: "photos",
  label: "Upload Photos",
  description: "Select up to 3 photos",
  required: true,
  minUploadedPhotos: 1,
  maxUploadedPhotos: 3,
  maxFileSizeKb: 10240  // 10 MB
}
```

#### DocumentPicker
```typescript
{
  type: "DocumentPicker",
  name: "documents",
  label: "Upload Documents",
  description: "PDF files only",
  required: true,
  minUploadedDocuments: 1,
  maxUploadedDocuments: 5,
  maxFileSizeKb: 20480  // 20 MB
}
```

#### Image
```typescript
{
  type: "Image",
  src: "https://example.com/banner.jpg",
  width: 300,
  height: 200,
  scaleType: "cover",  // cover, contain
  aspectRatio: 1.5
}
```

### Action Components

#### Footer
```typescript
{
  type: "Footer",
  label: "Continue",
  enabled: "${form.email != ''}",  // Conditional enable
  onClickAction: {
    name: "navigate",
    next: {
      type: "screen",
      name: "NEXT_SCREEN"
    },
    payload: {
      email: "${form.email}"
    }
  }
}
```

**Footer Actions**:
- `navigate`: Ir a otra pantalla
- `data_exchange`: Callback a Data Endpoint
- `complete`: Terminar Flow

### Dynamic Content

**Variables disponibles**:
- `${data.*}`: Datos pasados desde Data Endpoint
- `${form.*}`: Valores del formulario actual
- `${screen}`: ID de pantalla actual

**Ejemplos**:
```typescript
{
  type: "TextBody",
  text: "Hello ${data.userName}!"  // Dinámico desde data
}

{
  type: "Footer",
  label: "Submit",
  enabled: "${form.email != '' && form.phone != ''}"  // Conditional
}
```

---

## Best Practices

### 1. Flow Design

**Keep it short**:
- Máximo 5-7 pantallas
- Cada pantalla: 1 objetivo claro
- Progress indicators para multi-step

**Mobile-first**:
- Textos concisos
- Labels descriptivos
- Helper text cuando sea necesario

**Validation**:
- Usa `required` apropiadamente
- `minChars`/`maxChars` para text inputs
- `minDate`/`maxDate` para dates
- `enabled` conditional para Footer

### 2. Data Management

**Flow Token**:
```typescript
// Incluye info útil en el token
const flowToken = `${userId}-${sessionId}-${timestamp}`;

await client.messages.sendInteractiveFlow({
  parameters: {
    flowToken,
    // ...
  }
});
```

**State Management**:
```typescript
// Usa Data Endpoint para estado persistente
async function handleDataExchange(ctx: any) {
  // Cargar estado desde DB
  const state = await loadState(ctx.flowToken);

  // Actualizar con nuevos datos
  const updated = { ...state, ...ctx.form };
  await saveState(ctx.flowToken, updated);

  // Retornar para siguiente pantalla
  return updated;
}
```

### 3. Error Handling

```typescript
async function handleDataExchange(ctx: any) {
  try {
    // Validaciones custom
    if (ctx.form.age < 18) {
      // Retornar a la misma pantalla con error
      return {
        error: 'Must be 18 or older',
        ...ctx.form  // Preservar datos ingresados
      };
    }

    // Procesar...

  } catch (error) {
    console.error('Data exchange error:', error);

    // Retornar pantalla de error
    return {
      screen: 'ERROR_SCREEN',
      data: {
        errorMessage: 'Something went wrong. Please try again.'
      }
    };
  }
}
```

### 4. Performance

**Timeout**: Data Endpoint debe responder en <10 segundos

```typescript
async function handleDataExchange(ctx: any) {
  // ✅ Procesamiento rápido
  const data = await quickValidation(ctx.form);
  return data;

  // ❌ Operaciones lentas
  // await sendEmail(ctx.form.email);  // Hacer async después
}

// Mejor:
async function handleFlowComplete(ctx: any) {
  // Responder rápido
  const reply = respondToFlow({ screen: ctx.screen, data: {} });

  // Procesar async
  setImmediate(async () => {
    await sendEmail(ctx.form.email);
    await updateCRM(ctx.form);
  });

  return reply;
}
```

### 5. Security

**Validar siempre**:
```typescript
async function handleDataExchange(ctx: any) {
  // Validar signature (SDK lo hace automáticamente)
  // Validar flowToken
  if (!await isValidFlowToken(ctx.flowToken)) {
    throw new Error('Invalid flow token');
  }

  // Sanitizar inputs
  const sanitized = {
    email: sanitizeEmail(ctx.form.email),
    phone: sanitizePhone(ctx.form.phone)
  };

  // Procesar datos sanitizados
}
```

### 6. Testing

**Local testing**:
```bash
# Usar ngrok para exponer Data Endpoint
ngrok http 3000

# Configurar URL en Flow deployment
# https://abc123.ngrok.io/flows/data-endpoint
```

**Preview URL**:
```typescript
const result = await client.flows.deploy(flowJson, {
  wabaId: WABA_ID,
  name: 'test-flow',
  preview: true
});

console.log('Test here:', result.previewUrl);
```

---

## Casos de Uso

### 1. CSAT Survey

Ver ejemplo completo en [Authoring Flow JSON](#authoring-flow-json)

### 2. Lead Capture

```typescript
const leadCaptureFlow = {
  version: "7.2",
  screens: [
    {
      id: "CAPTURE",
      title: "Get a Quote",
      terminal: true,
      layout: {
        type: "SingleColumnLayout",
        children: [
          {
            type: "TextInput",
            name: "name",
            label: "Full Name",
            required: true
          },
          {
            type: "TextInput",
            name: "email",
            label: "Email",
            required: true,
            inputType: "email"
          },
          {
            type: "TextInput",
            name: "company",
            label: "Company",
            required: false
          },
          {
            type: "Dropdown",
            name: "industry",
            label: "Industry",
            required: true,
            dataSource: [
              { id: "tech", title: "Technology" },
              { id: "finance", title: "Finance" },
              { id: "retail", title: "Retail" },
              { id: "other", title: "Other" }
            ]
          },
          {
            type: "Footer",
            label: "Get Quote",
            onClickAction: {
              name: "complete",
              payload: {
                name: "${form.name}",
                email: "${form.email}",
                company: "${form.company}",
                industry: "${form.industry}"
              }
            }
          }
        ]
      }
    }
  ]
};
```

### 3. Appointment Booking

```typescript
const appointmentFlow = {
  version: "7.2",
  dataApiVersion: "3.0",
  screens: [
    {
      id: "SELECT_DATE",
      title: "Book Appointment",
      terminal: false,
      layout: {
        type: "SingleColumnLayout",
        children: [
          {
            type: "DatePicker",
            name: "date",
            label: "Select Date",
            required: true,
            minDate: "${data.minDate}",
            maxDate: "${data.maxDate}",
            unavailableDates: "${data.bookedDates}"
          },
          {
            type: "Footer",
            label: "Next",
            onClickAction: {
              name: "data_exchange",
              payload: { date: "${form.date}" }
            }
          }
        ]
      }
    },
    {
      id: "SELECT_TIME",
      title: "Select Time",
      terminal: false,
      data: {
        availableSlots: []
      },
      layout: {
        type: "SingleColumnLayout",
        children: [
          {
            type: "RadioButtonsGroup",
            name: "timeSlot",
            label: "Available Times",
            required: true,
            dataSource: "${data.availableSlots}"
          },
          {
            type: "Footer",
            label: "Confirm",
            onClickAction: {
              name: "data_exchange",
              payload: { timeSlot: "${form.timeSlot}" }
            }
          }
        ]
      }
    },
    {
      id: "CONFIRMATION",
      title: "Confirmed!",
      terminal: true,
      data: {
        confirmationCode: ""
      },
      layout: {
        type: "SingleColumnLayout",
        children: [
          {
            type: "TextHeading",
            text: "Appointment Confirmed"
          },
          {
            type: "TextBody",
            text: "Confirmation: ${data.confirmationCode}"
          },
          {
            type: "Footer",
            label: "Done",
            onClickAction: {
              name: "complete",
              payload: {}
            }
          }
        ]
      }
    }
  ]
};

// Data Endpoint
async function handleDataExchange(ctx: any) {
  if (ctx.screen === 'SELECT_DATE') {
    // Cargar slots disponibles para la fecha seleccionada
    const slots = await getAvailableSlots(ctx.form.date);

    return {
      availableSlots: slots.map(s => ({
        id: s.id,
        title: s.time
      }))
    };
  }

  if (ctx.screen === 'SELECT_TIME') {
    // Crear appointment
    const confirmation = await createAppointment({
      date: ctx.data.date,
      timeSlot: ctx.form.timeSlot,
      userId: ctx.flowToken
    });

    return {
      confirmationCode: confirmation.code
    };
  }
}
```

### 4. KYC Document Upload

```typescript
const kycFlow = {
  version: "7.2",
  dataApiVersion: "3.0",
  screens: [
    {
      id: "UPLOAD_ID",
      title: "Identity Verification",
      terminal: true,
      layout: {
        type: "SingleColumnLayout",
        children: [
          {
            type: "TextHeading",
            text: "Upload ID Document"
          },
          {
            type: "TextBody",
            text: "Please upload front and back of your ID"
          },
          {
            type: "PhotoPicker",
            name: "idPhotos",
            label: "ID Photos",
            description: "2 photos required",
            required: true,
            minUploadedPhotos: 2,
            maxUploadedPhotos: 2,
            maxFileSizeKb: 10240
          },
          {
            type: "TextInput",
            name: "idNumber",
            label: "ID Number",
            required: true,
            inputType: "text"
          },
          {
            type: "Footer",
            label: "Submit",
            onClickAction: {
              name: "data_exchange",
              payload: {
                idPhotos: "${form.idPhotos}",
                idNumber: "${form.idNumber}"
              }
            }
          }
        ]
      }
    }
  ]
};

// Data Endpoint
async function handleDataExchange(ctx: any) {
  const { idPhotos, idNumber } = ctx.form;

  // Download and process photos
  for (let i = 0; i < idPhotos.length; i++) {
    const photo = idPhotos[i];
    const bytes = await downloadFlowMedia({
      cdnUrl: photo.cdnUrl,
      encryptionMetadata: photo.encryptionMetadata
    });

    // Upload to secure storage
    await uploadToS3(
      bytes,
      `kyc/${ctx.flowToken}/id-${i}.jpg`
    );

    // Optional: OCR validation
    const extractedId = await runOCR(bytes);
    if (extractedId !== idNumber) {
      throw new Error('ID number mismatch');
    }
  }

  // Update user status
  await updateUserKYC(ctx.flowToken, {
    status: 'pending_review',
    submittedAt: new Date()
  });

  return {};
}
```

---

## Recursos Adicionales

- **Meta Docs**: [Flow JSON Reference](https://developers.facebook.com/docs/whatsapp/flows/reference/flowjson)
- **Kapso SDK**: `@kapso/whatsapp-cloud-api`
- **Examples**: Ver `docs/flows.md` en el repositorio
