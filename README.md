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

**¿Qué es un puerto en una red?**
Es un número que identifica a qué servicio o aplicación va dirigida la comunicación dentro de un mismo servidor o computadora.

**¿Por qué una aplicación necesita un puerto?**
Porque varias aplicaciones pueden correr en la misma IP al mismo tiempo; el puerto permite que cada mensaje llegue a la aplicación correcta.

**¿Qué significan estos puertos?**
- **80** → HTTP estándar (páginas web sin cifrado)
- **443** → HTTPS (páginas web con cifrado SSL/TLS)
- **3000** → Convención común para servidores de desarrollo (React, Node, etc.)
- **5432** → PostgreSQL (base de datos relacional)

👉 Ejemplo developer:

- ¿Qué pasa cuando ejecutas:

```
npm run dev
```

Tu aplicación arranca un servidor local y se pone a escuchar en un puerto (ej. 3000). Cualquier petición que llegue a `http://localhost:3000` es recibida por ese proceso.

---
### 4. HTTP (HyperText Transfer Protocol)

**¿Qué es HTTP?**
Es el protocolo que define cómo el navegador (o cualquier cliente) y un servidor intercambian información en la web. Funciona sobre TCP.

**¿Cómo funciona una petición HTTP?**
El cliente abre conexión con el servidor, envía una solicitud con un verbo y una ruta, y el servidor responde con un código de estado y los datos solicitados.

**¿Qué significan los verbos?**
- **GET** → Pedir/leer datos (ej. cargar una lista de productos)
- **POST** → Enviar datos nuevos (ej. crear un usuario)
- **PUT** → Reemplazar un recurso existente por completo (ej. actualizar un perfil)
- **DELETE** → Eliminar un recurso (ej. borrar un comentario)

👉 Explicar flujo:

```
Frontend → Request → Backend → Response → Frontend
```

1. El **frontend** construye una petición HTTP (verbo + URL + headers + body opcional).
2. La **request** viaja por la red hasta el servidor.
3. El **backend** procesa la petición (consulta BD, aplica lógica, etc.).
4. El servidor devuelve una **response** con un código de estado (200 OK, 404 Not Found…) y los datos.
5. El **frontend** recibe la respuesta y actualiza la interfaz.

---
### 💻 5. Conexión directa con desarrollo (CRÍTICO)

**¿Qué pasa cuando haces:**

```
fetch("http://localhost:3000/api")
```

Tu navegador envía una petición HTTP GET al servidor que está corriendo en tu misma máquina (`localhost`) en el puerto `3000`. El servidor la recibe, procesa la ruta `/api` y devuelve una respuesta (generalmente JSON).

- **¿Qué protocolo se usa?** HTTP (al no ser `https://`, la comunicación no está cifrada — aceptable en desarrollo local).
- **¿Qué puerto?** 3000, explícito en la URL.
- **¿Qué tipo de comunicación?** Cliente-servidor, basada en TCP, sin estado (cada `fetch` es una petición independiente).

---

### 6. Problemas reales (debugging)

**¿Qué significan estos errores?**

- **”Port already in use”** → Otro proceso ya está escuchando en ese puerto. Tu nueva aplicación no puede ocuparlo al mismo tiempo.
- **”Connection refused”** → El servidor al que intentas conectarte no está corriendo o no está escuchando en ese puerto/IP.
- **”Timeout”** → La petición tardó demasiado sin recibir respuesta: puede ser un servidor caído, una red lenta o un firewall bloqueando el tráfico.

**¿Qué revisarías como developer?**
- `Port already in use`: ejecutar `lsof -i :3000` (o el puerto en cuestión) para ver qué proceso lo ocupa y matarlo si es necesario.
- `Connection refused`: verificar que el servidor esté corriendo, que la URL y el puerto sean correctos, y que no haya un firewall bloqueando.
- `Timeout`: comprobar conectividad de red, que el servidor no esté sobrecargado y que la ruta/endpoint exista.

---

### 7. Caso práctico real

Escenario:

> “Tu frontend no se conecta al backend”
> 

**¿Puede ser problema de puerto?**
Sí. El frontend puede estar apuntando a un puerto incorrecto (ej. `fetch("http://localhost:3001/api")` cuando el backend corre en el 3000). Verificar que la URL del `fetch` coincida con el puerto donde escucha el backend.

**¿Puede ser problema de protocolo?**
Sí. Si el backend sirve HTTPS pero el frontend hace peticiones HTTP (o viceversa), la conexión fallará o el navegador la bloqueará. También puede ser un problema de CORS: el servidor no permite peticiones desde el origen del frontend.

**¿Puede ser problema de red?**
Sí. Si frontend y backend corren en máquinas distintas (o contenedores), puede haber un firewall, una configuración de red o un proxy que bloquee la comunicación. En local, verificar que ambos servicios estén levantados y accesibles.

---

### 8. Analogía obligatoria

Crear analogía:

| Concepto | Analogía |
| --- | --- |
| TCP | Una llamada telefónica: primero marcas, esperas que atiendan, hablan, y al final se despiden. Cada mensaje llega confirmado. |
| UDP | Mandar un volante por la calle: lo lanzas y no sabes si alguien lo recogió. Rápido, pero sin garantía. |
| Puerto | El número de departamento en un edificio: la dirección (IP) te lleva al edificio, el puerto te lleva a la puerta correcta. |
| HTTP | El idioma acordado entre cliente y servidor: ambos saben que un "GET" es pedir algo y un "200" significa que todo salió bien. |

👉 Ejemplo esperado:

- TCP = llamada telefónica (confirmación)
- UDP = mensaje sin confirmación
- Puerto = número de departamento
- HTTP = idioma de comunicación

---

## BONUS

**¿Qué es HTTPS?**
Es HTTP con una capa de cifrado (TLS/SSL). Todo lo que viaja entre cliente y servidor va encriptado, por lo que nadie en la red puede leer ni modificar los datos. Es obligatorio en producción para proteger contraseñas, tokens y datos sensibles.

**¿Qué es REST?**
Es un estilo de arquitectura para diseñar APIs. Define convenciones sobre cómo usar HTTP: cada recurso tiene su propia URL, se usan los verbos HTTP según la acción (GET para leer, POST para crear, etc.) y las respuestas suelen ser JSON. Una API que sigue estas reglas se llama "RESTful".

**¿Qué es un endpoint?**
Es una URL específica de una API que expone una funcionalidad concreta. Por ejemplo, `GET /api/users` es el endpoint para obtener la lista de usuarios, y `POST /api/users` es el endpoint para crear uno nuevo.
