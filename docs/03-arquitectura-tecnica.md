# 🏗️ Arquitectura Técnica

**Documento:** 03 - Arquitectura Técnica
**Fecha:** 06 de Noviembre, 2025

[← Volver al índice](../README.md) | [← Soluciones con IA](./02-soluciones-ia.md) | [Código de Programas →](./04-codigo-programas.md)

---

## Stack Tecnológico Completo

```
┌─────────────────────────────────────────────────────────────┐
│                   CAPA DE PRESENTACIÓN                      │
├─────────────────────────────────────────────────────────────┤
│  Frontend:                                                  │
│  • Web App: Next.js 14 + React + TypeScript                │
│  • Mobile: React Native / Flutter                          │
│  • Admin Panel: React Admin                                │
│                                                             │
│  Canales de Comunicación:                                   │
│  • WhatsApp Business API                                    │
│  • Telegram Bot                                             │
│  • Widget de Chat Web (embebible)                          │
│  • Instagram/Facebook Messenger                            │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                    CAPA DE IA                               │
├─────────────────────────────────────────────────────────────┤
│  • Claude API 3.5 Sonnet (Anthropic)                       │
│    - Conversaciones naturales                               │
│    - Generación de itinerarios                              │
│    - Análisis de sentimiento                                │
│    - Traducciones contextuales                              │
│                                                             │
│  • Claude Code SDK                                          │
│    - Automatizaciones complejas                             │
│    - Scripts de mantenimiento                               │
│    - Integración de datos                                   │
│                                                             │
│  • MCP (Model Context Protocol) Servers                    │
│    - Servidor de Reservaciones                              │
│    - Servidor de Contenido Turístico                       │
│    - Servidor de Clima y Alertas                           │
│                                                             │
│  • Vector Database: Pinecone / Weaviate                    │
│    - Embeddings de contenido turístico                     │
│    - Búsqueda semántica                                     │
│    - RAG (Retrieval Augmented Generation)                  │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                    CAPA DE SERVICIOS                        │
├─────────────────────────────────────────────────────────────┤
│  Backend:                                                   │
│  • API REST: Node.js (Express) / Python (FastAPI)         │
│  • GraphQL para queries complejas                          │
│  • WebSockets para notificaciones en tiempo real          │
│                                                             │
│  Microservicios:                                            │
│  • Auth Service (JWT + OAuth2)                             │
│  • Booking Service (reservaciones)                         │
│  • Payment Service (Stripe/MercadoPago)                    │
│  • Notification Service (email/SMS/push)                   │
│  • Analytics Service                                        │
│  • Content Service                                          │
│                                                             │
│  Integraciones Externas:                                    │
│  • Google Maps API                                          │
│  • OpenWeather API                                          │
│  • Payment Gateways                                         │
│  • Email Service (SendGrid/Mailgun)                        │
│  • SMS Service (Twilio)                                     │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                    CAPA DE DATOS                            │
├─────────────────────────────────────────────────────────────┤
│  Bases de Datos:                                            │
│  • PostgreSQL (datos estructurados)                         │
│    - Usuarios, reservaciones, transacciones                │
│  • MongoDB (contenido flexible)                             │
│    - Atractivos turísticos, reseñas, itinerarios          │
│  • Redis (cache y sesiones)                                 │
│    - Cache de consultas frecuentes                         │
│    - Gestión de sesiones                                    │
│    - Cola de trabajos (Bull Queue)                         │
│                                                             │
│  Almacenamiento:                                            │
│  • AWS S3 / Cloudflare R2                                   │
│    - Imágenes, videos, documentos                          │
│  • CDN (Cloudflare)                                         │
│    - Entrega rápida de contenido estático                  │
└─────────────────────────────────────────────────────────────┘
```

## Flujo de Datos - Ejemplo

**Usuario pregunta: "¿Qué hacer mañana en San Cristóbal?"**

```
1. Usuario → WhatsApp Business API
2. Webhook → Backend API
3. Backend analiza:
   - Intención: búsqueda de actividades
   - Contexto temporal: mañana
   - Ubicación: San Cristóbal
4. Backend consulta:
   a) OpenWeather API → Clima mañana
   b) MongoDB → Eventos programados
   c) Vector DB → Atractivos relevantes
5. Backend → Claude API con contexto completo
6. Claude genera respuesta personalizada
7. Backend → WhatsApp API → Usuario
```

**Tiempo total:** 2-5 segundos

---

[Siguiente: Código de Programas →](./04-codigo-programas.md)

[← Volver al índice](../README.md)
