# express-mongo-cloud

Proyecto de ejemplo: API REST con Express y MongoDB Atlas.

Descripción
- API sencilla para manejar usuarios (`name`, `email`) usando Express + Mongoose.

Requisitos
- Node.js 18+ (probado con Node 24)
- MongoDB Atlas (o una instancia MongoDB accesible)

Instalación y ejecución local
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

Nota: si tu red bloquea consultas SRV (error `querySrv ECONNREFUSED`), copia la cadena "Standard (without SRV)" desde Atlas y usa esa en `MONGO_URI`.

4. Ejecuta en modo desarrollo:

```bash
npm run dev
```

o en producción:

```bash
npm start
```

Endpoints principales
- `GET /api/users` — listar usuarios
- `GET /api/users/:id` — obtener usuario por id
- `POST /api/users` — crear usuario (JSON: `{ "name": "Nombre", "email": "correo@dominio" }`)
- `PUT /api/users/:id` — actualizar usuario
- `DELETE /api/users/:id` — eliminar usuario

Despliegue en Render
1. En Render crea un servicio conectado a tu repo (Web Service).
2. En la pestaña **Environment** añade la variable `MONGO_URI` (Value = cadena non‑SRV recomendada o la SRV si tu red lo permite). Ejemplo non‑SRV:

```
mongodb://<user>:<pass>@ac-ocp68xm-shard-00-00.rzeigmu.mongodb.net:27017,ac-ocp68xm-shard-00-01.rzeigmu.mongodb.net:27017,ac-ocp68xm-shard-00-02.rzeigmu.mongodb.net:27017/dawa-lab08?ssl=true&replicaSet=atlas-ydalvm-shard-0&authSource=admin&retryWrites=true&w=majority&appName=Cluster0
```

3. Revisa **Start Command**: usa `npm start` si `package.json` tiene `node server.js`, o `node src/server.js` según tu estructura.
4. Haz un deploy manual o push a la rama conectada.

Whitelist y Network Access en Atlas
- En Atlas → Project → Security → **Network Access** añade las IPs de salida de Render (Outbound). Render suele mostrar rangos CIDR (p. ej. `74.220.48.0/24`). Añade cada rango y espera ~30–60s.
- Si tu plan de Render no tiene IPs estáticas, para pruebas puedes añadir temporalmente `0.0.0.0/0` (Allow Access From Anywhere) en Atlas — luego restringe de inmediato.

Integración con GitHub Actions (deploy automático a Render)
- Hay un workflow en `.github/workflows/deploy.yml` que hace POST al *Deploy Hook* de Render cuando haces push a `main`.
- Para usarlo: en Render crea un **Deploy Hook** y copia la URL; en GitHub Repo → Settings → Secrets → Actions crea el secret `RENDER_DEPLOY_HOOK_URL` con esa URL.

Ver datos con MongoDB Compass
1. Abre MongoDB Compass y pega la URI de conexión (usa la cadena non‑SRV si es necesario).
2. Conéctate con el usuario/contraseña de `MONGO_URI`.
3. Busca la base `dawa-lab08` y la colección `users`.
4. Filtra por `{ "email": "tu@correo.com" }` para ver documentos creados por la API.

Solución de problemas comunes
- Error `querySrv ECONNREFUSED`: tu entorno (tethering móvil, DNS del ISP o proxy) bloquea consultas SRV. Usa la cadena non‑SRV o cambia DNS a uno público (8.8.8.8) en tu red.
- `MongooseServerSelectionError: Could not connect... IP that isn't whitelisted`: Render necesita que añadas sus IPs de salida en Atlas (o usa `0.0.0.0/0` temporalmente).
- No subas credenciales al repo: usa Environment Variables en Render y Secrets en GitHub.

Contribuir
- Fork -> rama feature -> PR. Sigue las convenciones del repo.

Contacto
- Autor: franksinca
