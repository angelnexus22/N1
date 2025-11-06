# 💻 Código de Programas

**Documento:** 04 - Código de Programas
**Fecha:** 06 de Noviembre, 2025

[← Volver al índice](../README.md)

---

## Programa 1: SanCris AI Assistant

**Archivo:** `sancris_assistant.py`

Ver código completo en el documento principal: [investigacion-turismo-sancristobal-ia.md](../investigacion-turismo-sancristobal-ia.md#51-programa-1-asistente-virtual-sancris-ai)

### Características principales:

```python
class SanCrisAssistant:
    """Asistente turístico powered by Claude API"""
    
    def __init__(self):
        self.client = Anthropic()
        self.model = "claude-3-5-sonnet-20241022"
        
    def chat(self, message, language='es', context=None):
        """Procesa mensaje y genera respuesta"""
        # Implementación completa en documento principal
        
    def generate_itinerary(self, days, interests, budget):
        """Genera itinerario personalizado"""
        # Implementación completa en documento principal
```

---

## Programa 2: Sistema de Reservaciones MCP

**Archivo:** `booking_mcp_server.py`

Ver código completo en: [investigacion-turismo-sancristobal-ia.md](../investigacion-turismo-sancristobal-ia.md#52-programa-2-sistema-de-reservaciones-con-mcp)

### Características principales:

```python
class BookingMCPServer:
    """MCP Server para gestión de reservaciones"""
    
    async def check_hotel_availability(self, hotel_id, check_in, check_out):
        """Verifica disponibilidad en tiempo real"""
        
    async def create_booking(self, booking_data):
        """Crea reservación y envía confirmación"""
```

---

## Programa 3: WhatsApp Bot

**Archivo:** `whatsapp_bot.py`

Ver código completo en: [investigacion-turismo-sancristobal-ia.md](../investigacion-turismo-sancristobal-ia.md#53-programa-3-integración-con-whatsapp)

### Características principales:

```python
@app.route('/webhook', methods=['POST'])
def whatsapp_webhook():
    """Procesa mensajes de WhatsApp"""
    incoming_msg = request.values.get('Body')
    from_number = request.values.get('From')
    
    # Procesar con Claude
    response = assistant.chat(incoming_msg)
    
    # Enviar respuesta
    send_whatsapp_message(from_number, response)
```

---

**Nota:** Los programas completos con toda la implementación están disponibles en el documento principal de investigación.

[← Volver al índice](../README.md)
