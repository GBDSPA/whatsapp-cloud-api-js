# Ejemplos Prácticos de Kapso

Ejemplos listos para usar con Kapso WhatsApp Cloud API.

## Índice

1. [Setup Básico](#setup-básico)
2. [Envío de Mensajes](#envío-de-mensajes)
3. [Chatbot Inteligente](#chatbot-inteligente)
4. [Sistema de Tickets](#sistema-de-tickets)
5. [Notificaciones Automáticas](#notificaciones-automáticas)
6. [CRM Básico](#crm-básico)
7. [Webhooks y Eventos](#webhooks-y-eventos)
8. [Integración con IA](#integración-con-ia)

---

## Setup Básico

### Ejemplo Mínimo

```typescript
import { WhatsAppClient } from "@kapso/whatsapp-cloud-api";

// Configurar cliente
const client = new WhatsAppClient({
  baseUrl: "https://api.kapso.ai/meta/whatsapp",
  kapsoApiKey: process.env.KAPSO_API_KEY!,
});

const PHONE_NUMBER_ID = process.env.PHONE_NUMBER_ID!;

// Enviar primer mensaje
async function sendHello() {
  const result = await client.messages.sendText({
    phoneNumberId: PHONE_NUMBER_ID,
    to: "+15551234567",
    body: "¡Hola desde Kapso! 👋",
  });

  console.log("Mensaje enviado:", result.messages[0].id);
}

sendHello();
```

---

## Envío de Mensajes

### 1. Menú con Botones

```typescript
async function sendMainMenu(to: string) {
  await client.messages.sendInteractiveButtons({
    phoneNumberId: PHONE_NUMBER_ID,
    to,
    header: {
      type: "text",
      text: "Menú Principal",
    },
    bodyText: "¿Qué te gustaría hacer hoy?",
    footerText: "Selecciona una opción",
    buttons: [
      { id: "ver_productos", title: "🛍️ Ver Productos" },
      { id: "mis_pedidos", title: "📦 Mis Pedidos" },
      { id: "soporte", title: "💬 Soporte" },
    ],
  });
}
```

### 2. Lista Desplegable de Productos

```typescript
async function sendProductList(to: string) {
  await client.messages.sendInteractiveList({
    phoneNumberId: PHONE_NUMBER_ID,
    to,
    bodyText: "Selecciona un producto de nuestro catálogo",
    buttonText: "Ver Catálogo",
    sections: [
      {
        title: "Electrónicos",
        rows: [
          {
            id: "prod_laptop",
            title: "Laptop HP",
            description: "$899 - Intel i7, 16GB RAM",
          },
          {
            id: "prod_phone",
            title: "iPhone 15",
            description: "$999 - 128GB",
          },
        ],
      },
      {
        title: "Accesorios",
        rows: [
          {
            id: "prod_mouse",
            title: "Mouse Logitech",
            description: "$29 - Inalámbrico",
          },
          {
            id: "prod_keyboard",
            title: "Teclado Mecánico",
            description: "$89 - RGB",
          },
        ],
      },
    ],
  });
}
```

### 3. Confirmación con Imagen

```typescript
async function sendOrderConfirmation(to: string, orderId: string) {
  await client.messages.sendImage({
    phoneNumberId: PHONE_NUMBER_ID,
    to,
    image: {
      link: "https://example.com/order-confirmation.png",
      caption: `✅ Pedido confirmado\n\nNúmero de orden: ${orderId}\nEstado: En proceso\n\nGracias por tu compra!`,
    },
  });
}
```

### 4. Ubicación de Tienda

```typescript
async function sendStoreLocation(to: string) {
  await client.messages.sendLocation({
    phoneNumberId: PHONE_NUMBER_ID,
    to,
    location: {
      latitude: -33.4489,
      longitude: -70.6693,
      name: "Nuestra Tienda",
      address: "Av. Providencia 123, Santiago, Chile",
    },
  });

  // Seguir con mensaje de horarios
  await client.messages.sendText({
    phoneNumberId: PHONE_NUMBER_ID,
    to,
    body: "📍 Horarios:\nLunes a Viernes: 9:00 - 19:00\nSábados: 10:00 - 14:00\nDomingos: Cerrado",
  });
}
```

---

## Chatbot Inteligente

### Bot con Estados de Conversación

```typescript
import { buildKapsoMessageFields } from "@kapso/whatsapp-cloud-api";

interface ConversationState {
  step: "initial" | "awaiting_name" | "awaiting_email" | "awaiting_issue" | "completed";
  data: {
    name?: string;
    email?: string;
    issue?: string;
  };
}

class SupportBot {
  private states = new Map<string, ConversationState>();

  async handleMessage(from: string, messageText: string) {
    let state = this.states.get(from) || {
      step: "initial",
      data: {},
    };

    switch (state.step) {
      case "initial":
        await client.messages.sendText({
          phoneNumberId: PHONE_NUMBER_ID,
          to: from,
          body: "¡Hola! Soy tu asistente de soporte.\n\n¿Cuál es tu nombre?",
        });
        state.step = "awaiting_name";
        break;

      case "awaiting_name":
        state.data.name = messageText;
        await client.messages.sendText({
          phoneNumberId: PHONE_NUMBER_ID,
          to: from,
          body: `Perfecto ${messageText}! 😊\n\n¿Cuál es tu email?`,
        });
        state.step = "awaiting_email";
        break;

      case "awaiting_email":
        if (!this.isValidEmail(messageText)) {
          await client.messages.sendText({
            phoneNumberId: PHONE_NUMBER_ID,
            to: from,
            body: "Email inválido. Por favor ingresa un email válido:",
          });
          return;
        }
        state.data.email = messageText;
        await client.messages.sendInteractiveButtons({
          phoneNumberId: PHONE_NUMBER_ID,
          to: from,
          bodyText: "¿Qué tipo de problema tienes?",
          buttons: [
            { id: "technical", title: "Técnico" },
            { id: "billing", title: "Facturación" },
            { id: "other", title: "Otro" },
          ],
        });
        state.step = "awaiting_issue";
        break;

      case "awaiting_issue":
        state.data.issue = messageText;
        await this.createTicket(state.data);
        await client.messages.sendText({
          phoneNumberId: PHONE_NUMBER_ID,
          to: from,
          body: `✅ Ticket creado!\n\nNombre: ${state.data.name}\nEmail: ${state.data.email}\nProblema: ${state.data.issue}\n\nUn agente te contactará pronto.`,
        });
        state.step = "completed";
        this.states.delete(from); // Limpiar estado
        break;
    }

    this.states.set(from, state);
  }

  private isValidEmail(email: string): boolean {
    return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
  }

  private async createTicket(data: any) {
    console.log("Ticket creado:", data);
    // Aquí guardarías en tu base de datos
  }
}

// Uso
const bot = new SupportBot();

// En tu webhook handler:
async function handleIncomingMessage(message: any) {
  if (message.type === "text" && message.from) {
    await bot.handleMessage(message.from, message.text.body);
  }
}
```

---

## Sistema de Tickets

```typescript
import { buildKapsoMessageFields } from "@kapso/whatsapp-cloud-api";

interface Ticket {
  id: string;
  conversationId: string;
  customerPhone: string;
  customerName: string;
  status: "open" | "in_progress" | "resolved" | "closed";
  priority: "low" | "medium" | "high";
  assignedTo?: string;
  createdAt: string;
  updatedAt: string;
}

class TicketSystem {
  /**
   * Crear ticket desde conversación
   */
  async createTicket(conversationId: string): Promise<Ticket> {
    const conversation = await client.conversations.get({ conversationId });

    const ticket: Ticket = {
      id: `TKT-${Date.now()}`,
      conversationId,
      customerPhone: conversation.phoneNumber!,
      customerName: conversation.kapso?.contactName || "Desconocido",
      status: "open",
      priority: "medium",
      createdAt: new Date().toISOString(),
      updatedAt: new Date().toISOString(),
    };

    // Actualizar metadata de conversación
    await client.conversations.updateStatus({
      conversationId,
      metadata: {
        ticketId: ticket.id,
        ticketStatus: ticket.status,
      },
    });

    // Notificar al cliente
    await client.messages.sendText({
      phoneNumberId: PHONE_NUMBER_ID,
      to: ticket.customerPhone,
      body: `✅ Ticket creado: ${ticket.id}\n\nEstado: Abierto\nTe contactaremos pronto.`,
    });

    return ticket;
  }

  /**
   * Asignar ticket a agente
   */
  async assignTicket(ticketId: string, agentId: string, agentName: string) {
    // Buscar conversación por ticketId
    const conversations = await client.conversations.list({
      phoneNumberId: PHONE_NUMBER_ID,
      limit: 1000,
    });

    const conversation = conversations.data.find(
      (c) => c.metadata?.ticketId === ticketId
    );

    if (!conversation) {
      throw new Error("Conversación no encontrada");
    }

    // Actualizar asignación
    await client.conversations.updateStatus({
      conversationId: conversation.id,
      metadata: {
        ...conversation.metadata,
        assignedTo: agentId,
        assignedToName: agentName,
        ticketStatus: "in_progress",
      },
    });

    // Notificar al cliente
    await client.messages.sendText({
      phoneNumberId: PHONE_NUMBER_ID,
      to: conversation.phoneNumber!,
      body: `🔔 Tu ticket ${ticketId} ha sido asignado a ${agentName}`,
    });
  }

  /**
   * Resolver ticket
   */
  async resolveTicket(ticketId: string, resolution: string) {
    const conversations = await client.conversations.list({
      phoneNumberId: PHONE_NUMBER_ID,
      limit: 1000,
    });

    const conversation = conversations.data.find(
      (c) => c.metadata?.ticketId === ticketId
    );

    if (!conversation) {
      throw new Error("Conversación no encontrada");
    }

    await client.conversations.updateStatus({
      conversationId: conversation.id,
      status: "ended",
      metadata: {
        ...conversation.metadata,
        ticketStatus: "resolved",
        resolution,
        resolvedAt: new Date().toISOString(),
      },
    });

    // Solicitar feedback
    await client.messages.sendInteractiveButtons({
      phoneNumberId: PHONE_NUMBER_ID,
      to: conversation.phoneNumber!,
      bodyText: `✅ Tu ticket ${ticketId} ha sido resuelto.\n\nResolución: ${resolution}\n\n¿Cómo fue tu experiencia?`,
      buttons: [
        { id: "rating_5", title: "⭐⭐⭐⭐⭐" },
        { id: "rating_3", title: "⭐⭐⭐" },
        { id: "rating_1", title: "⭐" },
      ],
    });
  }

  /**
   * Obtener tickets abiertos
   */
  async getOpenTickets() {
    const conversations = await client.conversations.list({
      phoneNumberId: PHONE_NUMBER_ID,
      status: "active",
      limit: 1000,
    });

    return conversations.data
      .filter((c) => c.metadata?.ticketId)
      .map((c) => ({
        id: c.metadata.ticketId,
        conversationId: c.id,
        customerPhone: c.phoneNumber,
        customerName: c.kapso?.contactName,
        status: c.metadata.ticketStatus,
        assignedTo: c.metadata.assignedToName,
        createdAt: c.metadata.createdAt,
      }));
  }

  /**
   * Dashboard de métricas
   */
  async getTicketMetrics() {
    const conversations = await client.conversations.list({
      phoneNumberId: PHONE_NUMBER_ID,
      limit: 1000,
    });

    const tickets = conversations.data.filter((c) => c.metadata?.ticketId);

    const open = tickets.filter((t) => t.metadata?.ticketStatus === "open");
    const inProgress = tickets.filter(
      (t) => t.metadata?.ticketStatus === "in_progress"
    );
    const resolved = tickets.filter(
      (t) => t.metadata?.ticketStatus === "resolved"
    );

    return {
      total: tickets.length,
      open: open.length,
      inProgress: inProgress.length,
      resolved: resolved.length,
      avgResolutionTime: this.calculateAvgResolutionTime(resolved),
    };
  }

  private calculateAvgResolutionTime(resolved: any[]) {
    // Implementar cálculo de tiempo promedio
    return "2.5 hours"; // placeholder
  }
}

// Uso
const ticketSystem = new TicketSystem();

// Crear ticket
const ticket = await ticketSystem.createTicket("conv_123");

// Asignar a agente
await ticketSystem.assignTicket("TKT-123", "agent_1", "Juan Pérez");

// Resolver
await ticketSystem.resolveTicket("TKT-123", "Problema resuelto mediante reset");

// Ver métricas
const metrics = await ticketSystem.getTicketMetrics();
console.log("Métricas:", metrics);
```

---

## Notificaciones Automáticas

### Sistema de Recordatorios

```typescript
import { buildTemplateSendPayload } from "@kapso/whatsapp-cloud-api";

class ReminderSystem {
  /**
   * Recordatorio de cita
   */
  async sendAppointmentReminder(
    to: string,
    appointmentData: {
      date: string;
      time: string;
      location: string;
      doctorName?: string;
    }
  ) {
    await client.messages.sendInteractiveButtons({
      phoneNumberId: PHONE_NUMBER_ID,
      to,
      bodyText: `📅 Recordatorio de Cita\n\nFecha: ${appointmentData.date}\nHora: ${appointmentData.time}\nLugar: ${appointmentData.location}${appointmentData.doctorName ? `\nDoctor: ${appointmentData.doctorName}` : ""}`,
      footerText: "Por favor confirma tu asistencia",
      buttons: [
        { id: "confirm", title: "✅ Confirmar" },
        { id: "reschedule", title: "📅 Reprogramar" },
        { id: "cancel", title: "❌ Cancelar" },
      ],
    });
  }

  /**
   * Notificación de pago pendiente
   */
  async sendPaymentReminder(
    to: string,
    paymentData: {
      invoiceId: string;
      amount: number;
      dueDate: string;
    }
  ) {
    await client.messages.sendText({
      phoneNumberId: PHONE_NUMBER_ID,
      to,
      body: `💰 Recordatorio de Pago\n\nFactura: ${paymentData.invoiceId}\nMonto: $${paymentData.amount}\nVence: ${paymentData.dueDate}\n\nPor favor realiza tu pago antes de la fecha de vencimiento.`,
    });

    // Enviar botón de pago
    await client.messages.sendInteractiveCtaUrl({
      phoneNumberId: PHONE_NUMBER_ID,
      to,
      bodyText: "Puedes pagar en línea ahora",
      parameters: {
        displayText: "Pagar Ahora",
        url: `https://tu-sitio.com/pay/${paymentData.invoiceId}`,
      },
    });
  }

  /**
   * Actualización de pedido
   */
  async sendOrderUpdate(
    to: string,
    orderData: {
      orderId: string;
      status: string;
      trackingUrl?: string;
    }
  ) {
    let emoji = "📦";
    let message = "";

    switch (orderData.status) {
      case "confirmed":
        emoji = "✅";
        message = "Tu pedido ha sido confirmado";
        break;
      case "shipped":
        emoji = "🚚";
        message = "Tu pedido está en camino";
        break;
      case "delivered":
        emoji = "🎉";
        message = "Tu pedido ha sido entregado";
        break;
    }

    await client.messages.sendText({
      phoneNumberId: PHONE_NUMBER_ID,
      to,
      body: `${emoji} Actualización de Pedido\n\nPedido: ${orderData.orderId}\nEstado: ${message}`,
    });

    if (orderData.trackingUrl) {
      await client.messages.sendInteractiveCtaUrl({
        phoneNumberId: PHONE_NUMBER_ID,
        to,
        bodyText: "Rastrea tu pedido",
        parameters: {
          displayText: "Ver Seguimiento",
          url: orderData.trackingUrl,
        },
      });
    }
  }

  /**
   * Promociones automáticas
   */
  async sendPromotion(to: string, promoCode: string, discount: number) {
    await client.messages.sendImage({
      phoneNumberId: PHONE_NUMBER_ID,
      to,
      image: {
        link: "https://tu-sitio.com/promo-banner.jpg",
        caption: `🎉 ¡Oferta Especial!\n\n${discount}% de descuento en toda la tienda\n\nCódigo: ${promoCode}\nVálido hasta: ${new Date(Date.now() + 7 * 24 * 60 * 60 * 1000).toLocaleDateString()}`,
      },
    });

    await client.messages.sendInteractiveCtaUrl({
      phoneNumberId: PHONE_NUMBER_ID,
      to,
      bodyText: "No te pierdas esta oferta",
      parameters: {
        displayText: "Comprar Ahora",
        url: `https://tu-sitio.com?promo=${promoCode}`,
      },
    });
  }
}

// Uso
const reminders = new ReminderSystem();

// Recordatorio de cita
await reminders.sendAppointmentReminder("+15551234567", {
  date: "2025-11-20",
  time: "10:00 AM",
  location: "Clínica ABC, Piso 3",
  doctorName: "Dr. García",
});

// Recordatorio de pago
await reminders.sendPaymentReminder("+15551234567", {
  invoiceId: "INV-2025-001",
  amount: 150,
  dueDate: "2025-11-25",
});

// Actualización de pedido
await reminders.sendOrderUpdate("+15551234567", {
  orderId: "ORD-123",
  status: "shipped",
  trackingUrl: "https://tracking.com/ORD-123",
});
```

---

## CRM Básico

```typescript
import { buildKapsoMessageFields } from "@kapso/whatsapp-cloud-api";

class SimpleCRM {
  /**
   * Crear perfil de cliente
   */
  async createCustomerProfile(
    waId: string,
    data: {
      name: string;
      email: string;
      customerId: string;
      tags?: string[];
      metadata?: Record<string, any>;
    }
  ) {
    await client.contacts.update({
      phoneNumberId: PHONE_NUMBER_ID,
      waId,
      displayName: data.name,
      metadata: {
        email: data.email,
        customerId: data.customerId,
        tags: data.tags || [],
        createdAt: new Date().toISOString(),
        ...data.metadata,
      },
    });

    // Mensaje de bienvenida
    await client.messages.sendText({
      phoneNumberId: PHONE_NUMBER_ID,
      to: waId,
      body: `¡Bienvenido ${data.name}! 🎉\n\nGracias por unirte a nosotros. Estamos aquí para ayudarte.`,
    });
  }

  /**
   * Registrar compra
   */
  async recordPurchase(
    waId: string,
    purchase: {
      orderId: string;
      amount: number;
      items: string[];
    }
  ) {
    const contact = await client.contacts.get({
      phoneNumberId: PHONE_NUMBER_ID,
      waId,
    });

    const purchases = contact.metadata?.purchases || [];
    purchases.push({
      ...purchase,
      date: new Date().toISOString(),
    });

    const totalSpent = purchases.reduce(
      (sum: number, p: any) => sum + p.amount,
      0
    );

    await client.contacts.update({
      phoneNumberId: PHONE_NUMBER_ID,
      waId,
      metadata: {
        ...contact.metadata,
        purchases,
        totalPurchases: purchases.length,
        lifetimeValue: totalSpent,
        lastPurchase: new Date().toISOString(),
      },
    });

    // Promocionar a VIP si gasta más de $500
    if (totalSpent >= 500) {
      await this.promoteToVIP(waId);
    }
  }

  /**
   * Promover a VIP
   */
  async promoteToVIP(waId: string) {
    const contact = await client.contacts.get({
      phoneNumberId: PHONE_NUMBER_ID,
      waId,
    });

    const tags = contact.metadata?.tags || [];
    if (!tags.includes("vip")) {
      tags.push("vip");

      await client.contacts.update({
        phoneNumberId: PHONE_NUMBER_ID,
        waId,
        metadata: {
          ...contact.metadata,
          tags,
          vipSince: new Date().toISOString(),
        },
      });

      // Notificar
      await client.messages.sendText({
        phoneNumberId: PHONE_NUMBER_ID,
        to: waId,
        body: "🌟 ¡Felicidades!\n\nHas sido promovido a cliente VIP. Ahora tienes acceso a beneficios exclusivos.",
      });
    }
  }

  /**
   * Obtener historial del cliente
   */
  async getCustomerHistory(customerId: string) {
    // Buscar contacto
    const contacts = await client.contacts.list({
      phoneNumberId: PHONE_NUMBER_ID,
      customerId,
    });

    if (contacts.data.length === 0) {
      return null;
    }

    const contact = contacts.data[0];

    // Buscar conversaciones
    const allConversations = await client.conversations.list({
      phoneNumberId: PHONE_NUMBER_ID,
      limit: 1000,
    });

    const customerConversations = allConversations.data.filter(
      (c) => c.phoneNumber === contact.waId
    );

    // Obtener mensajes
    let totalMessages = 0;
    for (const conv of customerConversations) {
      const messages = await client.messages.listByConversation({
        phoneNumberId: PHONE_NUMBER_ID,
        conversationId: conv.id,
      });
      totalMessages += messages.data.length;
    }

    return {
      contact: {
        name: contact.displayName,
        waId: contact.waId,
        email: contact.metadata?.email,
        tags: contact.metadata?.tags,
        vipStatus: contact.metadata?.tags?.includes("vip"),
      },
      activity: {
        totalConversations: customerConversations.length,
        totalMessages,
        lastContact: customerConversations[0]?.lastActiveAt,
      },
      purchases: {
        total: contact.metadata?.totalPurchases || 0,
        lifetimeValue: contact.metadata?.lifetimeValue || 0,
        lastPurchase: contact.metadata?.lastPurchase,
        items: contact.metadata?.purchases || [],
      },
    };
  }

  /**
   * Segmentar clientes
   */
  async segmentCustomers() {
    const contacts = await client.contacts.list({
      phoneNumberId: PHONE_NUMBER_ID,
      limit: 1000,
    });

    const segments = {
      vip: [] as any[],
      active: [] as any[],
      inactive: [] as any[],
      newCustomers: [] as any[],
    };

    const now = Date.now();
    const thirtyDaysAgo = now - 30 * 24 * 60 * 60 * 1000;

    for (const contact of contacts.data) {
      // VIP
      if (contact.metadata?.tags?.includes("vip")) {
        segments.vip.push(contact);
      }

      // Nuevos (creados hace menos de 7 días)
      const createdAt = new Date(contact.metadata?.createdAt).getTime();
      if (createdAt > now - 7 * 24 * 60 * 60 * 1000) {
        segments.newCustomers.push(contact);
      }

      // Activos/Inactivos (última compra)
      const lastPurchase = contact.metadata?.lastPurchase
        ? new Date(contact.metadata.lastPurchase).getTime()
        : 0;

      if (lastPurchase > thirtyDaysAgo) {
        segments.active.push(contact);
      } else if (lastPurchase > 0) {
        segments.inactive.push(contact);
      }
    }

    return segments;
  }

  /**
   * Campaña de re-engagement
   */
  async reengagementCampaign() {
    const segments = await this.segmentCustomers();

    // Enviar a clientes inactivos
    for (const contact of segments.inactive) {
      await client.messages.sendText({
        phoneNumberId: PHONE_NUMBER_ID,
        to: contact.waId,
        body: `¡Hola ${contact.displayName}! 👋\n\nTe extrañamos. Tenemos nuevos productos que pueden interesarte.\n\nUsa el código WELCOME15 para 15% de descuento.`,
      });

      // Esperar 1 segundo entre mensajes
      await new Promise((resolve) => setTimeout(resolve, 1000));
    }
  }
}

// Uso
const crm = new SimpleCRM();

// Crear perfil
await crm.createCustomerProfile("15551234567", {
  name: "María González",
  email: "maria@example.com",
  customerId: "CUST-001",
  tags: ["premium"],
});

// Registrar compra
await crm.recordPurchase("15551234567", {
  orderId: "ORD-123",
  amount: 250,
  items: ["Laptop", "Mouse"],
});

// Ver historial
const history = await crm.getCustomerHistory("CUST-001");
console.log("Historial:", history);

// Segmentar
const segments = await crm.segmentCustomers();
console.log("VIPs:", segments.vip.length);

// Campaña
await crm.reengagementCampaign();
```

---

## Webhooks y Eventos

### Servidor Express Completo

```typescript
import express from "express";
import { normalizeWebhook } from "@kapso/whatsapp-cloud-api/server";

const app = express();

// Middleware para raw body (necesario para verificar firma)
app.use(
  "/webhook",
  express.raw({ type: "application/json" }),
  (req, res, next) => {
    req.rawBody = req.body;
    req.body = JSON.parse(req.body.toString());
    next();
  }
);

app.use(express.json());

// Verificación de webhook (GET)
app.get("/webhook", (req, res) => {
  const mode = req.query["hub.mode"];
  const token = req.query["hub.verify_token"];
  const challenge = req.query["hub.challenge"];

  if (mode === "subscribe" && token === process.env.WEBHOOK_VERIFY_TOKEN) {
    console.log("✅ Webhook verified");
    res.status(200).send(challenge);
  } else {
    res.sendStatus(403);
  }
});

// Recepción de eventos (POST)
app.post("/webhook", async (req, res) => {
  try {
    const events = normalizeWebhook(req.body);

    console.log("📥 Webhook received:", {
      messages: events.messages.length,
      statuses: events.statuses.length,
      calls: events.calls.length,
    });

    // Procesar mensajes
    for (const message of events.messages) {
      await handleMessage(message);
    }

    // Procesar estados
    for (const status of events.statuses) {
      await handleStatus(status);
    }

    res.sendStatus(200);
  } catch (error) {
    console.error("Error:", error);
    res.sendStatus(500);
  }
});

async function handleMessage(message: any) {
  // Ignorar mensajes salientes
  if (message.kapso?.direction === "outbound") {
    return;
  }

  console.log("💬 Message:", {
    from: message.from,
    type: message.type,
    text: message.text?.body,
  });

  // Auto-responder
  if (message.type === "text") {
    await client.messages.sendText({
      phoneNumberId: PHONE_NUMBER_ID,
      to: message.from,
      body: "Gracias por tu mensaje. Te responderemos pronto.",
    });
  }
}

async function handleStatus(status: any) {
  console.log("📊 Status:", status.status, status.id);
}

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`🚀 Server running on port ${PORT}`);
});
```

---

## Integración con IA

### Chatbot con OpenAI

```typescript
import OpenAI from "openai";

const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
});

class AIAssistant {
  private conversationHistory = new Map<
    string,
    Array<{ role: string; content: string }>
  >();

  async handleMessage(from: string, messageText: string) {
    // Obtener historial de conversación
    let history = this.conversationHistory.get(from) || [];

    // Agregar mensaje del usuario
    history.push({
      role: "user",
      content: messageText,
    });

    // Llamar a OpenAI
    const completion = await openai.chat.completions.create({
      model: "gpt-4",
      messages: [
        {
          role: "system",
          content:
            "Eres un asistente de atención al cliente amigable y profesional. Ayudas con consultas sobre productos y servicios.",
        },
        ...history,
      ],
      max_tokens: 500,
    });

    const response = completion.choices[0].message.content!;

    // Agregar respuesta al historial
    history.push({
      role: "assistant",
      content: response,
    });

    // Limitar historial a últimos 10 mensajes
    if (history.length > 10) {
      history = history.slice(-10);
    }

    this.conversationHistory.set(from, history);

    // Enviar respuesta por WhatsApp
    await client.messages.sendText({
      phoneNumberId: PHONE_NUMBER_ID,
      to: from,
      body: response,
    });
  }

  /**
   * Análisis de sentimiento
   */
  async analyzeSentiment(text: string) {
    const completion = await openai.chat.completions.create({
      model: "gpt-4",
      messages: [
        {
          role: "system",
          content:
            'Analiza el sentimiento del siguiente mensaje y responde solo con "positive", "negative", o "neutral".',
        },
        {
          role: "user",
          content: text,
        },
      ],
    });

    return completion.choices[0].message.content;
  }

  /**
   * Clasificación de intención
   */
  async classifyIntent(text: string) {
    const completion = await openai.chat.completions.create({
      model: "gpt-4",
      messages: [
        {
          role: "system",
          content:
            'Clasifica la intención del usuario en una de estas categorías: "support", "sales", "billing", "feedback", "other". Responde solo con la categoría.',
        },
        {
          role: "user",
          content: text,
        },
      ],
    });

    return completion.choices[0].message.content;
  }
}

// Uso
const aiAssistant = new AIAssistant();

// En tu webhook:
async function handleIncomingMessage(message: any) {
  if (message.type === "text") {
    // Analizar sentimiento
    const sentiment = await aiAssistant.analyzeSentiment(message.text.body);

    if (sentiment === "negative") {
      console.log("⚠️ Negative sentiment detected, escalating...");
      // Escalar a agente humano
    }

    // Responder con IA
    await aiAssistant.handleMessage(message.from, message.text.body);
  }
}
```

---

## Conclusión

Estos ejemplos cubren los casos de uso más comunes. Puedes combinarlos y adaptarlos según tus necesidades.

Para más información, consulta:
- [Documentación completa de Kapso](./kapso.md)
- [Guía de implementación](./kapso-implementation-guide.md)
- [Documentación oficial](https://docs.kapso.ai/)
