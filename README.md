# AWS Learning Day · Chatbot de Guía Escolar 🎃

Interfaz web del **Agente de IA guía escolar** que construís en el **Paso 2** del workshop. Es un sitio **estático** (HTML + CSS + JavaScript, sin build ni dependencias) que se conecta a tu **Agente de Amazon Bedrock** a través de una **función Lambda** y te deja chatear con él.

---

## ¿Qué hace?

1. Te muestra una pantalla de conexión donde pegás **dos datos** que salen de CloudFormation:
   - **API Endpoint** → la URL de la función Lambda (`https://xxxx.lambda-url.us-west-2.on.aws/`)
   - **Agent ID** → el identificador de tu Agente de Bedrock
2. Una vez conectado, abre un **chat** donde escribís preguntas.
3. Cada mensaje se envía a la Lambda, que invoca al Agente de Bedrock y devuelve la respuesta de la IA al chat.

> Es la "cara visible" del agente: vos escribís, el navegador llama a la Lambda, la Lambda habla con Bedrock y la respuesta vuelve a la pantalla.

---

## Estructura

```
aws_learning_day_chatbot/
├── index.html   Estructura de la página (panel de conexión + chat)
├── style.css    Estilos
└── app.js       Lógica: conexión, envío de mensajes y llamada a la Lambda
```

No usa frameworks ni `npm install`: se abre directo en el navegador o se despliega tal cual.

---

## Cómo funciona (flujo)

```
Vos (navegador)  →  fetch POST  →  Lambda URL  →  Amazon Bedrock Agent
       ↑                                                   │
       └──────────────  respuesta del agente  ─────────────┘
```

Cuando enviás un mensaje, `app.js` hace un `POST` al **API Endpoint** con este cuerpo:

```json
{
  "agentId": "TU_AGENT_ID",
  "agentAliasId": "TSTALIASID",
  "sessionId": "session-...",
  "input": "tu pregunta"
}
```

Y espera una respuesta con este formato:

```json
{ "response": "texto de la respuesta del agente" }
```

Detalles:

- **`agentAliasId`** usa el alias de prueba `TSTALIASID` (el que crea Bedrock por defecto).
- Se genera un **`sessionId` nuevo en cada mensaje**.
- Si la Lambda responde con error, se muestra el mensaje (`{ "error": "..." }`).

---

## Cómo usarlo

1. Abrí el sitio (local o desplegado en Amplify).
2. Pegá el **API Endpoint** y el **Agent ID** (los obtenés en la pestaña **Salidas** de tu pila de CloudFormation).
3. Hacé clic en **Conectar** y empezá a chatear. Por ejemplo:
   - "¿Qué se aprende en la tecnicatura en Programación?"
   - "¿Qué salidas laborales hay al egresar?"

### Probar localmente

Al ser estático, alcanza con abrir `index.html` en el navegador. Para evitar problemas, podés servirlo con un servidor simple:

```bash
# con Python
python3 -m http.server 8000
# luego abrí http://localhost:8000
```

> La Lambda tiene que permitir CORS para que el navegador pueda llamarla (la plantilla del workshop ya lo configura).

---

## Cómo desplegarlo (AWS Amplify)

1. Comprimí esta carpeta en un `.zip`.
2. En la consola de **AWS Amplify** → **Desplegar app** → **Desplegar sin Git**.
3. Subí el `.zip` y **Guardar y desplegar**.
4. Abrí la URL que te da Amplify (queda con HTTPS automático).

---

## Conexión automática por URL 🔗

El sitio acepta los datos por **parámetros de URL**, así no hace falta cargarlos a mano. Útil para compartir por enlace o **código QR**:

```
https://tu-sitio.amplifyapp.com/?endpoint=URL_DE_LA_LAMBDA&agentId=TU_AGENT_ID
```

Si vienen los dos parámetros, **se conecta solo**. Además, los últimos valores usados quedan guardados en el navegador (`localStorage`).

---

## Personalización rápida

- **Textos y emojis**: editá `index.html` (título, subtítulo, avatares 🎃/👻).
- **Colores y estilos**: editá `style.css`.
- **Mensaje de bienvenida**: en `app.js`, función `handleConnect()`.

---

Parte del **AWS Learning Day · Resistencia, Chaco** · by [roxs.dev](https://roxs.dev)
