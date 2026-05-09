# express-mongo-cloud

Proyecto de ejemplo: API REST con Express y MongoDB Atlas.

**Descripción**
- API para manejar usuarios (`name`, `email`). Usa Express + Mongoose y está preparada para desplegarse usando Atlas.

**Requisitos**
- Node.js 18+ (probado con Node 24)
- MongoDB Atlas (o una instancia MongoDB accesible)

**Instalación y ejecución**
1. Clona el repositorio y entra al directorio:

```bash
git clone <repo-url>
cd express-mongo-cloud
```

2. Instala dependencias:

```bash
npm install
```

3. Crea un archivo `.env` en la raíz con estas variables (no subas `.env` a Git):

```
PORT=3000
MONGO_URI=mongodb+srv://<usuario>:<password>@cluster0.example.mongodb.net/<dbname>?retryWrites=true&w=majority
```

Si tu red bloquea consultas SRV (error `querySrv ECONNREFUSED`), copia la cadena "Standard (without SRV)" desde Atlas y usa esa en `MONGO_URI`.

4. Ejecuta en modo desarrollo:

```bash
npm run dev
```

o en producción:

```bash
npm start
```

**Endpoints principales**
- `GET /api/users` — listar usuarios
- `GET /api/users/:id` — obtener usuario por id
- `POST /api/users` — crear usuario (JSON: `{ "name": "Nombre", "email": "correo@dominio" }`)
- `PUT /api/users/:id` — actualizar usuario
- `DELETE /api/users/:id` — eliminar usuario

**Ver datos desde MongoDB Compass**
1. Abre MongoDB Compass y pega la URI de conexión (usa SRV o la cadena non‑SRV si tu red bloquea SRV).
2. Conéctate con el mismo usuario/contraseña usados en `MONGO_URI`.
3. En el panel izquierdo abre la base `dawa-lab08` (según `MONGO_URI`) y la colección `users`.
4. Usa el filtro `{ "email": "tu@correo.com" }` para buscar documentos creados por tu API.

**Notas de seguridad**
- No guardes credenciales en el repositorio. Añade `.env` a `.gitignore`.
- En Atlas, limita el acceso por IP en "Network Access" y usa usuarios con permisos mínimos.

**Contribuir**
- Fork -> rama feature -> PR. Sigue las convenciones existentes en el repo.

**Contacto**
- Autor: franksinca
