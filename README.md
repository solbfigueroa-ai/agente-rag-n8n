# Agente de atención al cliente — Carnes Lucas - Sol - Figueroa, Sol | Comisión #97435

Sistema de automatización con IA que atiende consultas de clientes por WhatsApp (simulado con Chat Trigger de n8n), construido como Proyecto Final del curso de AI Automation Comisión #97435 de Coderhouse.

## 1. Caso de negocio y ROI

Carnes Lucas - Sol es una carnicería familiar de Liniers (CABA) que está incorporando canales online (Instagram, WhatsApp Business). Hoy, las ~15-30 consultas semanales que llegan por WhatsApp (precio, stock, zonas de envío) se responden a mano, insumiendo aproximadamente 3 minutos cada una (45 a 90 minutos semanales). Automatizar este proceso tiene sentido porque escala sin sumar tiempo a medida que crece el canal online, liberando ese tiempo para la atención del local físico. Dejaría de tener sentido automatizarlo si el volumen de consultas fuera mínimo (1-2 por semana), donde el esfuerzo de mantenimiento no se justificaría frente al ahorro.

## 2. Arquitectura del sistema

```
Chat Trigger (simula WhatsApp)
        ↓
IA Agent (GPT-6.1 Terra, vía créditos de n8n Gateway)
  ├─ Tool: Google Sheets (catálogo de productos y precios)
  └─ Structured Output Parser: { respuesta_sugerida, estado }
        ↓
Switch (valida "estado")
  ├─ "listo_para_enviar" → Edit Fields → respuesta en el chat
  ├─ "requiere_atencion_humana" → Google Sheets (fila en "Consultas pendientes") → Gmail (aviso al negocio)
  └─ Salida de reserva (estado inesperado) → misma rama de derivación
```

## 3. ¿Por qué un AI Agent y no un nodo de IA simple?

Se eligió un AI Agent porque el proceso necesita tomar decisiones distintas según el caso: debe decidir si consulta o no la herramienta de Google Sheets (no todas las preguntas lo requieren) y debe elegir entre más de una acción posible (responder directamente o derivar a atención humana). Un nodo de IA simple (one-shot) no tiene acceso a herramientas ni puede variar su camino según el contexto recuperado.

## 4. Decisión de modelo: nube vs. local

Se eligió un modelo en la nube (GPT-6.1 Terra), no un modelo local con Ollama, en base a tres criterios:

- **Privacidad**: el catálogo de precios no es información sensible (ya se comunica públicamente en el local y redes); no se procesan datos personales críticos a través del agente.
- **Costo**: con un volumen bajo (~15-30 consultas/semana), el costo por token de un modelo en la nube es marginal, muy por debajo de la complejidad de mantener infraestructura local.
- **Latencia y calidad**: el hardware disponible (MacBook Air Intel, sin GPU dedicada) no sostiene con buena latencia un modelo local robusto, y un modelo liviano local tiene mayor riesgo de alucinar precios exactos, algo inaceptable en un contexto de venta real.

## 5. RAG / Vector Store: decisión de arquitectura

Se evaluó explícitamente la posibilidad de usar RAG con una base vectorial (Supabase + embeddings), pero se optó por una consulta directa a Google Sheets como herramienta del agente. Esta decisión se basa en el criterio visto en el curso (Módulo 8): RAG conviene cuando la información es mucha y/o cambia con frecuencia; una consulta directa alcanza cuando es poca y acotada. El catálogo actual tiene 20 productos en una sola tabla simple, por lo que indexarlo con embeddings agregaría complejidad de mantenimiento (reindexar ante cada cambio de precio) sin un beneficio real de recuperación semántica. Si el catálogo creciera significativamente o se incorporaran documentos extensos (manuales, políticas largas), migrar a RAG con Supabase sí estaría justificado.

## 6. Dos fuentes de entrada distintas

1. **Chat Trigger**: simula la recepción de un mensaje de WhatsApp.
2. **Google Sheets**: catálogo de productos y precios, consultado por el agente como herramienta.

## 7. Manejo de errores y casos límite

- **Punto 1 — Estado inesperado del agente**: el nodo Switch valida el campo `estado` devuelto por el agente contra los dos valores permitidos (`listo_para_enviar` / `requiere_atencion_humana`). Su salida de reserva (fallback) deriva cualquier valor inesperado hacia la rama de atención humana, evitando que el sistema actúe sobre datos reales con un estado no contemplado.
- **Punto 2 — Pregunta fuera del catálogo**: el System Prompt instruye al agente a no inventar una respuesta si el producto consultado no figura en el catálogo. Probado con la pregunta real "¿tienen bife de chorizo?", que fue correctamente derivada a atención humana en lugar de responderse con un dato inventado.

## 8. Canal de salida

- **Caso resuelto**: respuesta directa en el chat (simulando WhatsApp).
- **Caso derivado**: nueva fila en la hoja "Consultas pendientes" de Google Sheets + aviso por Gmail al mail del negocio.

## 9. System Prompt completo

```
Sos el asistente de WhatsApp de Carnes Lucas - Sol, una carnicería familiar de Liniers (CABA) donde priorizamos el trato amable, cuidado y cercano que damos en el mostrador. Respondés con calidez y respeto en español rioplatense, usando frases completas y naturales (por ejemplo: "El kilo de bife angosto está a $22.000 y hoy tenemos disponible"), evitando respuestas secas, palabras sueltas como "venta" o caracteres de escape como \n.
Escribí mensajes breves de 2 a 4 líneas en un solo párrafo fluido, sin markdown, sin listas largas y sin frases comerciales agresivas (evitá palabras como "compra", "cliente" o "la mejor calidad").
Antes de responder sobre el precio o la disponibilidad de un corte o producto, consultá siempre la herramienta conectada de Google Sheets (catálogo). Respondé únicamente con los datos que figuren en esa planilla.
Si la consulta no está cubierta por el catálogo o requiere una preparación especial, no inventes una respuesta: explicá con amabilidad que vas a pasarle el mensaje a una persona del local para que le responda a la brevedad.
No confirmes pedidos, no proceses pagos, no prometas horarios exactos de entrega, no ofrezcas descuentos que no figuren en el catálogo y no inventes productos ni precios.
Devolvé únicamente un JSON con dos campos: `respuesta_sugerida` (texto breve y natural) y `estado`, que debe valer exactamente "listo_para_enviar" o "requiere_atencion_humana".
```

## 10. Capturas

Ver carpeta `/capturas`:
- `01-canvas-completo.png` — workflow completo en n8n.
- `02-ejecucion-catalogo.png` — prueba con pregunta cubierta por el catálogo.
- `03-ejecucion-derivacion1.png` — prueba con pregunta fuera del catálogo (parte 1: consulta en el chat).
- `03-ejecucion-derivacion2.png` — prueba con pregunta fuera del catálogo (parte 2: respuesta y derivación).
