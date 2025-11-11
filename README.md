# 📧 Tutorial: Google Forms + Gemini API 2.5-Flash

## 🎯 ¿Qué vamos a crear?

Un formulario de Google Forms que recibe preguntas de usuarios y automáticamente envía respuestas generadas por la API de Gemini 2.5-Flash por correo electrónico, con un formato profesional y atractivo.

---

## 📋 Requisitos Previos

- Una cuenta de Gmail/Google
- Acceso a internet
- 10-15 minutos de tu tiempo

---

## 🚀 Paso 1: Crear el Formulario de Google Forms

### 1.1 Acceder a Google Forms
1. Ve a: **https://forms.google.com**
2. Haz clic en el botón **+ En blanco** (ícono con un signo más)

### 1.2 Configurar el Formulario
1. **Título del formulario**: Escribe un título como "Consultas con IA" o el nombre que prefieras
2. **Descripción** (opcional): "Envía tu pregunta y recibirás una respuesta automática en tu correo"

### 1.3 Crear el Primer Campo: Correo Electrónico
1. En la primera pregunta, escribe: **"Correo Electrónico"**
2. En el menú desplegable de la derecha, selecciona: **"Respuesta corta"**
3. Haz clic en los tres puntos (⋮) en la esquina inferior derecha de la pregunta
4. Selecciona **"Validación de respuestas"**
5. En el primer desplegable, selecciona: **"Texto"**
6. En el segundo desplegable, selecciona: **"Dirección de correo electrónico"**
7. Activa el interruptor **"Obligatorio"** (parte inferior derecha de la pregunta)

### 1.4 Crear el Segundo Campo: Pregunta
1. Haz clic en el botón **+** (Agregar pregunta) en el menú lateral derecho
2. Escribe en el título: **"¿Cuál es tu pregunta?"**
3. En el menú desplegable, selecciona: **"Párrafo"**
4. Activa el interruptor **"Obligatorio"**

### 1.5 Verificar el Orden
⚠️ **MUY IMPORTANTE**: El orden DEBE ser:
1. **Primera pregunta**: Correo Electrónico
2. **Segunda pregunta**: Pregunta del usuario

Si no están en este orden, arrastra las preguntas para reordenarlas.

---

## 🔑 Paso 2: Obtener la API Key de Gemini

### 2.1 Acceder a Google AI Studio
1. Ve a: **https://aistudio.google.com/app/apikey**
2. Inicia sesión con tu cuenta de Google si es necesario

### 2.2 Crear la API Key
1. Haz clic en el botón **"Create API Key"** o **"Crear clave de API"**
2. Selecciona un proyecto existente o crea uno nuevo:
   - Si no tienes proyectos, haz clic en **"Create API key in new project"**
3. **Copia la API Key** que se genera y guárdala en un lugar seguro (la necesitarás pronto)

⚠️ **IMPORTANTE**: No compartas esta clave con nadie. Es personal y privada.

---

## ⚙️ Paso 3: Configurar Apps Script

### 3.1 Abrir el Editor de Apps Script
1. En tu formulario de Google Forms, haz clic en los **tres puntos** (⋮) en la esquina superior derecha
2. Selecciona **"Editor de secuencias de comandos"** o **"Script editor"**
3. Se abrirá una nueva pestaña con el editor de Google Apps Script

### 3.2 Preparar el Editor
1. Verás un archivo llamado `Code.gs` con algo de código por defecto
2. **Selecciona TODO el código** (Ctrl+A) y **bórralo**

### 3.3 Copiar el Código
Copia el siguiente código y pégalo en el editor:

```javascript
/**
 * Se ejecuta automáticamente al enviarse el formulario.
 * Envía la respuesta de Gemini como un correo HTML profesional.
 * NOTA IMPORTANTE: Debes tener un formulario con dos campos:
 * 1. Correo electrónico
 * 2. Pregunta
 * @param {Object} e El evento de envío del formulario.
 */
function onFormSubmit(e) {
  const formResponse = e.response;
  const items = formResponse.getItemResponses();

  // 1. Obtiene los datos del formulario
  // Asegúrate de que el orden de los campos sea:
  // items[0]: Correo electrónico
  // items[1]: Pregunta
  const email = items[0].getResponse();    // Primer campo: Correo
  const question = items[1].getResponse(); // Segundo campo: Pregunta

  // 2. Llama a la API de Gemini para obtener la respuesta
  const answer = callGeminiAPI(question);

  // 3. Define el contenido del correo HTML
  const subject = "✅ Respuesta a tu pregunta: " + question.substring(0, 40) + "...";

  // Estilo CSS incrustado para la tabla y el correo
  const htmlBody = `
    <html>
      <body style="font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; line-height: 1.6; color: #333; margin: 0; padding: 0;">
        <div style="max-width: 650px; margin: 20px auto; border: 1px solid #e0e0e0; border-radius: 12px; overflow: hidden; box-shadow: 0 4px 12px rgba(0,0,0,0.05);">
          
          <div style="background-color: #4A90E2; color: white; padding: 20px 30px; text-align: center; border-top-left-radius: 12px; border-top-right-radius: 12px;">
            <h2 style="margin: 0; font-size: 24px;">¡Consulta Recibida y Respondida! 🚀</h2>
            <p style="margin: 5px 0 0; font-size: 16px;">Aquí tienes la información que solicitaste.</p>
          </div>
          
          <div style="padding: 30px; background-color: #ffffff;">
            <p style="font-size: 16px;">Hola,</p>
            <p style="font-size: 16px;">Gracias por contactarnos. A continuación, puedes ver tu pregunta y la respuesta que hemos preparado para ti:</p>

            <table style="width: 100%; border-collapse: separate; border-spacing: 0; margin: 25px 0; border: 1px solid #e0e0e0; border-radius: 8px;">
              
              <tr>
                <td style="padding: 15px; background-color: #f0f8ff; border-bottom: 1px solid #e0e0e0; border-top-left-radius: 8px; border-top-right-radius: 8px; width: 25%; font-weight: bold; color: #4A90E2;">
                  <span role="img" aria-label="Pregunta">❓</span> Tu Pregunta:
                </td>
                <td style="padding: 15px; background-color: #f0f8ff; border-bottom: 1px solid #e0e0e0; width: 75%; color: #333;">
                  ${question}
                </td>
              </tr>
              
              <tr>
                <td style="padding: 15px; background-color: #ffffff; border-bottom: none; border-bottom-left-radius: 8px; width: 25%; font-weight: bold; color: #E94E77;">
                  <span role="img" aria-label="Respuesta">💬</span> Nuestra Respuesta:
                </td>
                <td style="padding: 15px; background-color: #ffffff; border-bottom: none; border-bottom-right-radius: 8px; width: 75%; color: #333; white-space: pre-wrap;">
                  ${answer}
                </td>
              </tr>
              
            </table>
            <p style="font-size: 16px;">Esperamos que esta información te sea útil. Si tienes más preguntas, no dudes en volver a contactarnos.</p>
            
            <p style="margin-top: 30px; font-size: 15px; color: #555;">
              Saludos cordiales,<br>
              <strong style="color: #333;">[Tu Nombre o el Nombre de tu Empresa]</strong> 
              <br>Equipo de Soporte
            </p>
          </div>
          
          <div style="background-color: #f9f9f9; padding: 15px 30px; font-size: 12px; color: #999; text-align: center; border-bottom-left-radius: 12px; border-bottom-right-radius: 12px;">
            Este es un correo automático. Por favor, no respondas a este mensaje.
          </div>
          
        </div>
      </body>
    </html>
  `;

  // 4. Envía el correo usando htmlBody
  MailApp.sendEmail({
    to: email,
    subject: subject,
    htmlBody: htmlBody // Usa htmlBody para el formato
  });
}

/**
 * Llama a la API de Gemini para obtener una respuesta a la pregunta.
 * @param {string} questionText La pregunta del usuario.
 * @returns {string} La respuesta generada por Gemini o un mensaje de error.
 */
function callGeminiAPI(questionText) {
  // 🚨 REEMPLAZA ESTO con tu API Key válida de Google AI Studio/Generative AI 🚨
  const apiKey = "TU_API_KEY_AQUI"; 
  const model = "gemini-2.5-flash"; 
  const url = `https://generativelanguage.googleapis.com/v1beta/models/${model}:generateContent?key=${apiKey}`;

  // PROMPT MODIFICADO: Instruye a Gemini a responder en español con un tono humano y sin formato
  const prompt = `Eres un asistente que responde a las preguntas de los usuarios por correo electrónico. 
                  Tu objetivo es que la respuesta parezca escrita directamente por el dueño de la cuenta. 
                  Responde a la pregunta en español. Utiliza un tono amigable, profesional y conversacional. 
                  No uses asteriscos, negritas markdown, encabezados ni listas. 
                  Responde directamente y con un formato de texto plano y natural.`;

  const payload = {
    contents: [{ parts: [{ text: `${prompt}\n\nPregunta del usuario: ${questionText}` }] }]
  };

  const options = {
    method: "post",
    contentType: "application/json",
    payload: JSON.stringify(payload),
    muteHttpExceptions: true
  };

  try {
    const response = UrlFetchApp.fetch(url, options);
    const json = JSON.parse(response.getContentText());

    if (json.candidates && json.candidates.length > 0 && json.candidates[0].content && json.candidates[0].content.parts) {
      // Elimina espacios extra y posibles caracteres de formato que hayan quedado
      return json.candidates[0].content.parts[0].text.trim(); 
    } else {
      // Manejo de errores de contenido, etc.
      Logger.log("Error en la respuesta de Gemini: " + JSON.stringify(json));
      return "Lo sentimos, no pudimos generar una respuesta en este momento. Por favor, inténtalo de nuevo más tarde.";
    }
  } catch (error) {
    // Manejo de errores de red o clave API
    Logger.log("Error al llamar a la API de Gemini: " + error.toString());
    return "Lo sentimos, ha ocurrido un error de conexión. Por favor, revisa tu clave API.";
  }
}
```

---

## 🔧 Paso 4: Personalizar el Código

### 4.1 Agregar tu API Key
1. Busca la línea que dice:
   ```javascript
   const apiKey = "TU_API_KEY_AQUI";
   ```
2. Reemplaza `TU_API_KEY_AQUI` con la API Key que copiaste en el **Paso 2**
3. Debe quedar así (ejemplo):
   ```javascript
   const apiKey = "AIzaSyDxxxxxxxxxxxxxxxxxxxxxxxxxxx";
   ```

### 4.2 Personalizar el Nombre del Remitente
1. Busca la línea que dice:
   ```javascript
   <strong style="color: #333;">[Tu Nombre o el Nombre de tu Empresa]</strong>
   ```
2. Reemplaza `[Tu Nombre o el Nombre de tu Empresa]` con tu nombre real o el nombre de tu empresa
3. Ejemplo:
   ```javascript
   <strong style="color: #333;">Juan Pérez</strong>
   ```
   o
   ```javascript
   <strong style="color: #333;">Acme Solutions</strong>
   ```

### 4.3 Personalizar el Prompt (Opcional)
Si quieres cambiar cómo responde Gemini, busca esta sección:

```javascript
const prompt = `Eres un asistente que responde a las preguntas de los usuarios por correo electrónico. 
                Tu objetivo es que la respuesta parezca escrita directamente por el dueño de la cuenta. 
                Responde a la pregunta en español. Utiliza un tono amigable, profesional y conversacional. 
                No uses asteriscos, negritas markdown, encabezados ni listas. 
                Responde directamente y con un formato de texto plano y natural.`;
```

**Ejemplos de modificación:**

- **Para un tono más formal:**
  ```javascript
  const prompt = `Eres un asistente profesional que responde consultas técnicas. 
                  Responde en español con un tono formal y preciso. 
                  No uses formato markdown. Usa texto plano y natural.`;
  ```

- **Para un experto en un área específica:**
  ```javascript
  const prompt = `Eres un experto en marketing digital que responde preguntas de clientes. 
                  Responde en español de manera clara y práctica. 
                  No uses formato markdown. Usa texto plano y conversacional.`;
  ```

- **Para un tono más casual:**
  ```javascript
  const prompt = `Eres un asistente amigable y cercano. 
                  Responde en español con un tono relajado pero útil. 
                  No uses formato markdown. Responde de forma natural y directa.`;
  ```

### 4.4 Guardar los Cambios
1. Haz clic en el ícono de **💾 Guardar** (o presiona `Ctrl+S`)
2. La primera vez te pedirá nombrar el proyecto. Escribe un nombre como "Formulario Gemini" y haz clic en **Aceptar**

---

## 🎯 Paso 5: Configurar el Trigger (Activador)

### 5.1 Crear el Trigger
1. En el editor de Apps Script, haz clic en el ícono de **⏰ reloj** (Activadores) en el menú lateral izquierdo
2. Haz clic en **+ Agregar activador** (botón azul en la esquina inferior derecha)

### 5.2 Configurar el Trigger
Configura el activador con estos valores:

- **Elige qué función ejecutar**: `onFormSubmit`
- **Elige qué implementación se ejecutará**: `Head`
- **Selecciona origen del evento**: `Formulario`
- **Selecciona tipo de evento**: `Al enviar el formulario`
- **Notificaciones de errores**: Selecciona tu preferencia (recomendado: "Notificarme inmediatamente")

### 5.3 Autorizar el Script
1. Haz clic en **Guardar**
2. Aparecerá una ventana de permisos. Haz clic en **Revisar permisos**
3. Selecciona tu cuenta de Google
4. Verás una advertencia que dice "Google no verificó esta app". Haz clic en **Avanzado**
5. Haz clic en **Ir a [nombre del proyecto] (no seguro)**
6. Revisa los permisos y haz clic en **Permitir**

⚠️ Esta advertencia es normal porque es tu propio script. Google muestra esto para scripts personalizados.

---

## ✅ Paso 6: Probar el Formulario

### 6.1 Obtener el Enlace del Formulario
1. Regresa a la pestaña de tu formulario de Google Forms
2. Haz clic en el botón **Enviar** (esquina superior derecha)
3. Haz clic en el ícono de **🔗 enlace**
4. Copia el enlace del formulario

### 6.2 Realizar una Prueba
1. Abre una ventana de incógnito o usa el enlace en otro navegador
2. Completa el formulario:
   - **Correo electrónico**: Usa tu propio correo
   - **Pregunta**: Escribe algo como "¿Qué es la inteligencia artificial?"
3. Haz clic en **Enviar**

### 6.3 Verificar el Correo
1. Revisa tu bandeja de entrada (puede tardar 1-2 minutos)
2. Busca también en la carpeta de **Spam** o **Promociones**
3. Deberías recibir un correo con:
   - Asunto: "✅ Respuesta a tu pregunta: ¿Qué es la inteligencia..."
   - Formato profesional con tabla
   - La pregunta que hiciste
   - La respuesta generada por Gemini

---

## 🎨 Paso 7: Personalizar el Diseño del Correo (Opcional)

Si quieres cambiar los colores o el estilo del correo, aquí están los elementos clave:

### Cambiar el Color del Encabezado
Busca esta línea:
```javascript
<div style="background-color: #4A90E2; color: white; padding: 20px 30px; ...
```
Cambia `#4A90E2` por otro color. Ejemplos:
- Verde: `#28a745`
- Morado: `#6f42c1`
- Naranja: `#fd7e14`
- Rojo: `#dc3545`

### Cambiar el Título del Encabezado
Busca:
```javascript
<h2 style="margin: 0; font-size: 24px;">¡Consulta Recibida y Respondida! 🚀</h2>
```
Cambia el texto por el que prefieras.

### Cambiar el Asunto del Correo
Busca:
```javascript
const subject = "✅ Respuesta a tu pregunta: " + question.substring(0, 40) + "...";
```
Modifica el texto entre comillas.

---

## 🔍 Solución de Problemas

### ❌ No me llega el correo
1. **Verifica la carpeta de Spam**
2. **Revisa que el trigger esté activo**: Ve a Apps Script > Activadores y verifica que aparezca
3. **Verifica los registros**: En Apps Script, ve a **Ejecuciones** (menú lateral izquierdo) y revisa si hay errores

### ❌ Error: "API Key inválida"
1. Verifica que copiaste correctamente la API Key (sin espacios adicionales)
2. Asegúrate de que la API Key esté activa en Google AI Studio
3. Verifica que hayas guardado el archivo después de pegar la clave

### ❌ El correo llega pero sin respuesta de Gemini
1. Revisa los registros en Apps Script > Ejecuciones
2. Verifica que tu API Key tenga cuota disponible en: https://aistudio.google.com/app/apikey
3. Asegúrate de que el modelo sea exactamente `gemini-2.5-flash`

### ❌ Error: "No se puede leer la propiedad 'getResponse'"
1. Verifica que el formulario tenga exactamente 2 campos
2. Verifica que estén en el orden correcto: primero correo, después pregunta
3. Asegúrate de que ambos campos sean obligatorios

---

## 📊 Paso 8: Ver las Respuestas (Opcional)

Si quieres ver un historial de todas las preguntas enviadas:

1. En tu formulario de Google Forms, haz clic en la pestaña **Respuestas**
2. Haz clic en el ícono de **hojas de cálculo** (crear hoja de cálculo)
3. Se creará una hoja de Google Sheets con todas las respuestas

---

## 🎉 ¡Listo!

Ahora tienes un formulario completamente funcional que:
- ✅ Recibe preguntas de usuarios
- ✅ Usa Gemini 2.5-Flash para generar respuestas inteligentes
- ✅ Envía correos automáticos con formato profesional
- ✅ Parece que las respuestas fueron escritas por ti

---

## 💡 Ideas de Uso

- **Soporte al cliente**: Responde preguntas frecuentes automáticamente
- **Educación**: Crea un tutor virtual para estudiantes
- **Consultas profesionales**: Ofrece asesoramiento inicial automatizado
- **FAQ interactivo**: Convierte tus preguntas frecuentes en un sistema inteligente
- **Eventos**: Responde preguntas de participantes antes/después de eventos

---

## 📝 Notas Importantes

- **Límites de cuota**: La API de Gemini tiene límites gratuitos. Revisa tu uso en Google AI Studio
- **Privacidad**: Las preguntas se envían a la API de Gemini. No uses para información sensible
- **Costos**: La versión gratuita tiene límites. Revisa los precios en caso de alto volumen
- **Idioma**: El prompt está configurado en español, pero puedes modificarlo para otros idiomas
- **Respaldo de correo**: Los correos se envían desde tu cuenta de Gmail. Asegúrate de no exceder los límites diarios (500 correos/día)

---

## 🆘 ¿Necesitas Ayuda?

Si encuentras problemas:

1. **Revisa los registros**: Apps Script > Ejecuciones
2. **Verifica los permisos**: Apps Script > Activadores
3. **Prueba la API Key**: Ve a Google AI Studio y genera una nueva si es necesario
4. **Orden de campos**: Asegúrate de que el correo sea el primer campo y la pregunta el segundo

---

## 📚 Recursos Adicionales

- **Google AI Studio**: https://aistudio.google.com
- **Documentación de Gemini API**: https://ai.google.dev/docs
- **Google Apps Script**: https://developers.google.com/apps-script
- **Google Forms**: https://support.google.com/docs/topic/9055404

---

## 📜 Licencia

Este tutorial es de uso libre. Puedes modificarlo, compartirlo y adaptarlo a tus necesidades.

---

**¡Disfruta tu formulario inteligente con Gemini! 🚀✨**
