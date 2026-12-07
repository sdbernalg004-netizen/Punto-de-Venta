# 🍬 Sistema Punto de Venta (POS) Full-Stack

Sistema integral de Punto de Venta (**POS**) diseñado para la gestión comercial en tiempo real, con soporte multi-sucursal, control de inventario, gestión de turnos, créditos, promociones, facturación, analíticas y respaldos automatizados.

---

## 🏗️ Arquitectura del Sistema

```mermaid
flowchart LR
    C["Terminales POS / Admin Web"] -->|"HTTP REST + WebSockets (ws)"| S["Express 5 Server (Node.js)"]
    S --> MW["Seguridad: JWT + bcryptjs + Roles/Sucursal + PIN Gerencial"]
    MW --> CTRL["Controladores MVC (Ventas, Inventario, Turnos, Créditos, Facturación)"]
    CTRL --> DB["Persistencia Dual: SQLite Local / Turso LibSQL"]
    S -.->|"Contenedor"| DK["Docker / Render"]
```

---

## 🚀 Características Principales

- **Punto de Venta y Sincronización en Tiempo Real:** Arquitectura basada en **Express 5** y **WebSockets (`ws`)** para reflejar actualizaciones al instante entre clientes conectados.
- **Control de Acceso y Seguridad:** Autenticación con **JSON Web Tokens (`jsonwebtoken`)**, hashing seguro de contraseñas con **`bcryptjs`**, permisos por rol/producto, alcance por sucursal (`scopeBranch`) y validación con PIN gerencial (`verifyManagerPin`).
- **Módulos de Negocio Integrados:**
  - Ventas en mostrador (`pos.controller.js`)
  - Inventario y control de existencias (`inventory.controller.js`)
  - Cortes de caja y turnos (`shifts.controller.js`)
  - Créditos de clientes (`credit.controller.js`)
  - Promociones y descuentos (`promotions.controller.js`)
  - Facturación (`invoicing.controller.js`)
  - Analíticas e indicadores (`analytics.controller.js`)
  - Respaldos de base de datos (`backup.controller.js`)
- **Persistencia Dual (Local o Nube):** Compatible con **SQLite (`better-sqlite3`)** en disco local y con **Turso / LibSQL (`@libsql/client`)** para despliegues distribuidos en la nube.
- **Listo para Producción:** Incluye `Dockerfile` optimizado (`node:24-alpine`) y configuración `render.yaml` para despliegue rápido en Render, Railway o Fly.io.

---

## 🛠️ Stack Tecnológico

| Capa | Tecnologías |
| :--- | :--- |
| **Backend** | Node.js, Express 5, WebSockets (`ws`) |
| **Base de Datos** | SQLite (`better-sqlite3`), Turso / LibSQL (`@libsql/client`) |
| **Seguridad** | JWT (`jsonwebtoken`), `bcryptjs`, `cors`, `dotenv` |
| **Frontend** | HTML5, CSS3, JavaScript |
| **Infraestructura** | Docker, Render (`render.yaml`) |

---

## 📁 Estructura del Proyecto

```text
Punto-de-Venta/
├── src/
│   ├── backend/
│   │   ├── config/          # Configuración de conexión SQLite / LibSQL
│   │   ├── controllers/     # Lógica de ventas, inventario, turnos, créditos, etc.
│   │   ├── middlewares/     # Autenticación JWT, roles y permisos por sucursal
│   │   ├── models/          # Esquema relacional SQL (schema.sql)
│   │   └── server.js        # Servidor HTTP, API REST y WebSockets
│   └── frontend/            # Interfaz web del sistema POS
├── backups/                 # Respaldos de base de datos
├── .env.example             # Variables de entorno requeridas
├── Dockerfile               # Contenedor de producción (Node 24 Alpine)
├── render.yaml              # Infraestructura como código para Render
└── package.json
```

---

## ⚙️ Instalación y Ejecución

### Ejecución Local
1. Clona el repositorio e instala las dependencias:
   ```bash
   git clone https://github.com/sdbernalg004-netizen/Punto-de-Venta.git
   cd Punto-de-Venta
   npm install
   ```
2. Crea un archivo `.env` basado en `.env.example` y configura tu `JWT_SECRET` (y opcionalmente `TURSO_DATABASE_URL` / `TURSO_AUTH_TOKEN`):
   ```env
   PORT=3000
   NODE_ENV=development
   JWT_SECRET=tu_clave_secreta_segura
   ```
3. Inicia el servidor:
   ```bash
   npm start
   ```

### Ejecución con Docker
```bash
docker build -t punto-de-venta-pos .
docker run -p 3000:3000 --env-file .env punto-de-venta-pos
```

---

## 👤 Autor

**Ing. Sergio David Bernal González**  
Portafolio y CV: [sdbernalg004-netizen.github.io](https://sdbernalg004-netizen.github.io/) · GitHub: [@sdbernalg004-netizen](https://github.com/sdbernalg004-netizen)
