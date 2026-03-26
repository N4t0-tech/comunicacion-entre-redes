### 1. Conceptos base

Completar tabla:

| Concepto | Definición simple | Nivel técnico breve | Ejemplo real |
| --- | --- | --- | --- |
| TCP | Protocolo de comunicación que garantiza que los datos lleguen completos y en orden | Establece conexión previa (handshake), controla errores y reenvía paquetes perdidos | Cargar una página web, enviar un formulario |
| UDP | Protocolo de comunicación que envía datos sin verificar si llegaron correctamente | No establece conexión, no hay confirmación de entrega, más liviano y veloz | Videollamadas, streaming, juegos en línea |
| Puerto | Número que identifica a qué aplicación dentro de un servidor va dirigida la comunicación | Valor de 0 a 65535, permite que varios servicios corran en una misma IP | Puerto 3000 para tu app React, 5432 para PostgreSQL |
| HTTP | Protocolo que define cómo se comunican navegadores y servidores en la web | Funciona sobre TCP, usa verbos (GET, POST…) y códigos de estado (200, 404…) | Tu navegador pide una página y el servidor la devuelve |

👉 Reglas:

- Máximo 3 líneas por celda
- Debe ser entendible para alguien sin experiencia

---

### ⚙️ 2. TCP vs UDP (diferencia clave)

Responder:

- ¿Cuál es la principal diferencia entre TCP y UDP?
- ¿Cuál es más confiable? ¿por qué?
- ¿Cuál es más rápido? ¿por qué?

**¿Cuál es la principal diferencia entre TCP y UDP?**
TCP garantiza que los datos lleguen completos y en orden; UDP los envía sin verificar si llegaron.

**¿Cuál es más confiable?**
TCP, porque confirma la entrega de cada paquete y reenvía los que se pierden.

**¿Cuál es más rápido?**
UDP, porque no espera confirmaciones ni establece conexión previa, lo que reduce la latencia.

👉 Completar:

| Protocolo | Característica clave | Uso típico |
| --- | --- | --- |
| TCP | Entrega garantizada y ordenada | Navegación web, correo, transferencia de archivos |
| UDP | Entrega rápida sin confirmación | Streaming, videollamadas, juegos en línea |

---

### 3. Puertos (clave en desarrollo)

Responder:

- ¿Qué es un puerto en una red?
- ¿Por qué una aplicación necesita un puerto?
- ¿Qué significan estos puertos?
    - 80
    - 443
    - 3000
    - 5432

👉 Ejemplo developer:

- ¿Qué pasa cuando ejecutas:

```
npm run dev
```

---
### 4. HTTP (HyperText Transfer Protocol)

Responder:

- ¿Qué es HTTP?
- ¿Cómo funciona una petición HTTP?
- ¿Qué significan:
    - GET
    - POST
    - PUT
    - DELETE

👉 Explicar flujo:

```
Frontend → Request → Backend → Response → Frontend
```

---
### 💻 5. Conexión directa con desarrollo (CRÍTICO)

Responder:

- ¿Qué pasa cuando haces:

```
fetch("http://localhost:3000/api")
```

- ¿Qué protocolo se usa?
- ¿Qué puerto?
- ¿Qué tipo de comunicación?

---

### 6. Problemas reales (debugging)

Responder:

- ¿Qué significa:
    - “Port already in use”?
    - “Connection refused”?
    - “Timeout”?
- ¿Qué revisarías como developer?

---

### 7. Caso práctico real

Escenario:

> “Tu frontend no se conecta al backend”
> 

Responder:

- ¿Puede ser problema de puerto?
- ¿Puede ser problema de protocolo?
- ¿Puede ser problema de red?

---

### 8. Analogía obligatoria

Crear analogía:

| Concepto | Analogía |
| --- | --- |
| TCP |  |
| UDP |  |
| Puerto |  |
| HTTP |  |

👉 Ejemplo esperado:

- TCP = llamada telefónica (confirmación)
- UDP = mensaje sin confirmación
- Puerto = número de departamento
- HTTP = idioma de comunicación

---

## BONUS

Responder:

- ¿Qué es HTTPS?
- ¿Qué es REST?
- ¿Qué es un endpoint?
