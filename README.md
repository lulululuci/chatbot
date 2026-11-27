# Tutor de Wollok

Chatbot educativo para acompañar a estudiantes de Wollok. Usa documentación local como contexto, Ollama para generar respuestas y PostgreSQL para registrar las consultas.

## Requisitos

- Windows 10/11.
- Node.js 24.x.
- pnpm 11.20.x (versión declarada por el backend).
- PostgreSQL 17.
- Ollama.

## Preparar el proyecto en una computadora nueva

### 1. Clonar el repositorio

```powershell
git clone https://github.com/lulululuci/chatbot.git
cd chatbot
git switch frontend-wollok
```

### 2. Configurar PostgreSQL

1. Iniciar PostgreSQL.
2. Crear una base de datos llamada `wollok_chatbot` desde pgAdmin.
3. Abrir esa base de datos en pgAdmin y ejecutar el contenido de `init.sql`.

Alternativa con herramientas de consola (desde la raíz del repositorio):

```powershell
createdb -U postgres wollok_chatbot
psql -U postgres -d wollok_chatbot -f init.sql
```

### 3. Configurar las variables del backend

Desde la raíz del repositorio:

```powershell
Copy-Item backend/.env.example backend/.env
```

Editar `backend/.env` y colocar la contraseña real del usuario de PostgreSQL. No subir ese archivo a GitHub.

### 4. Preparar Ollama

Iniciar Ollama y, desde la raíz del repositorio, ejecutar:

```powershell
ollama pull qwen2.5:0.5b
ollama create wollok-tutor -f Modelfile
ollama list
```

Debe aparecer el modelo `wollok-tutor`. El backend se conecta a Ollama en `http://localhost:11434`.

### 5. Instalar dependencias

Abrir una terminal en la raíz del proyecto:

```powershell
cd backend
pnpm install
```

Abrir otra terminal en la raíz del proyecto:

```powershell
cd frontend
pnpm install
```

## Ejecutar la aplicación

Se necesitan tres terminales abiertas en la computadora que ejecuta la demo.

**Terminal 1 — Backend** (desde la carpeta `backend`):

```powershell
pnpm dev
```

El servidor queda en `http://localhost:3000`. Debe mostrar que PostgreSQL se conectó correctamente.

**Terminal 2 — Frontend** (desde la carpeta `frontend`):

```powershell
pnpm dev
```

Vite queda en `http://localhost:5173`.

**Antes de probar:** PostgreSQL y Ollama deben estar iniciados. Si el backend informa un error de conexión, revisar `backend/.env`, PostgreSQL y que el modelo `wollok-tutor` exista.

## Compartir una demo mediante un enlace público

Con el backend y el frontend funcionando, abrir una tercera terminal y ejecutar:

```powershell
npx localtunnel --port 5173
```

LocalTunnel devuelve una URL HTTPS. Compartir esa URL con los participantes.

El frontend usa rutas relativas y Vite redirige `/chat` al backend local en el puerto 3000. Por eso los navegadores de los participantes no intentan conectarse a su propio `localhost`.

**Importante:** el enlace solo funciona mientras la computadora anfitriona esté encendida, conectada a internet y mantenga abiertos PostgreSQL, Ollama, backend, frontend y LocalTunnel. Si se cierra el túnel, se genera otro enlace al volver a iniciarlo. Esto es para una demo temporal, no un despliegue permanente.

No compartir el puerto 3000 directamente. El túnel debe apuntar al frontend, puerto 5173.

## Registro de consultas y análisis

Cada consulta que recibe una respuesta se guarda en la tabla `conversations` de PostgreSQL con:

- Pregunta y respuesta.
- Tema detectado.
- Nivel.
- Identificador de conversación del navegador.
- Fecha y hora.

El historial visible de cada visitante queda en el almacenamiento local de su propio navegador. No se descarga el historial global de la base de datos, para evitar que los participantes vean las consultas de otras personas.

Para analizar los datos, abrir la base `wollok_chatbot` en pgAdmin y ejecutar:

**Temas más consultados**

```sql
SELECT topic, COUNT(*) AS consultas
FROM conversations
GROUP BY topic
ORDER BY consultas DESC;
```

**Preguntas más repetidas**

```sql
SELECT question, COUNT(*) AS veces,
       MAX(created_at) AS ultima_consulta
FROM conversations
GROUP BY question
ORDER BY veces DESC, ultima_consulta DESC
LIMIT 30;
```

**Cantidad de consultas por día**

```sql
SELECT DATE(created_at) AS dia, COUNT(*) AS consultas
FROM conversations
GROUP BY DATE(created_at)
ORDER BY dia;
```

**Ver los registros recientes**

```sql
SELECT id, question, answer, topic, created_at, chat_id
FROM conversations
ORDER BY created_at DESC;
```

## Consideraciones para la demo

- PostgreSQL conserva los registros aunque se cierre el navegador.
- El historial de la interfaz se guarda por navegador mediante localStorage.
- No pedir ni ingresar datos personales, contraseñas ni información sensible en las consultas.
- La demo pública no tiene autenticación ni límites de uso: compartir el enlace solo con el grupo previsto y cerrar LocalTunnel al terminar.
- Para que otras personas puedan usarla, la computadora anfitriona debe permanecer encendida y ejecutar todos los servicios.
