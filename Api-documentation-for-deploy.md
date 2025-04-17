<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Desplegando API de Backend en Render</h1>
<h2>🚀 Visión General</h2>
<p>Esta guía te muestra cómo desplegar tu API de backend en Render, una plataforma PaaS gratuita y moderna, directamente desde tu repositorio de GitHub. Al seguir estos pasos, lograrás:</p>
<ul>
<li>
<p>Clonar tu repositorio localmente</p>
</li>
<li>
<p>Crear un servicio web en Render</p>
</li>
<li>
<p>Configurar los comandos de compilación y ejecución</p>
</li>
<li>
<p>Definir y administrar variables de entorno</p>
</li>
<li>
<p>Verificar el despliegue y revisar registros</p>
</li>
<li>
<p>Solucionar problemas comunes</p>
</li>
</ul>
<p><strong>Beneficios de Render</strong>:</p>
<ul>
<li>
<p><strong>Plan gratuito</strong> con 750 horas/mes y 512 MB de RAM</p>
</li>
<li>
<p><strong>Despliegues automáticos</strong> al hacer push en GitHub</p>
</li>
<li>
<p><strong>Previsualizaciones globales de Pull Requests</strong> y fácil reversión</p>
</li>
<li>
<p><strong>Métricas integradas</strong> y transmisión de logs en tiempo real</p>
</li>
<li>
<p><strong>Base de datos PostgreSQL administrada</strong> (opcional)</p>
</li>
</ul>
<hr>
<h2>📋 Requisitos previos</h2>
<ul>
<li>
<p>Cuenta de GitHub con el repositorio de tu API.</p>
</li>
<li>
<p>Cuenta gratuita en Render (<a href="https://render.com/">https://render.com</a>).</p>
</li>
<li>
<p>(Opcional) Docker instalado localmente si usas Dockerfile.</p>
</li>
<li>
<p>(Opcional) Render CLI (<code inline="">npm install -g @render/cli</code>) si prefieres la terminal.</p>
</li>
</ul>
<hr>
<h2>🛠️ Herramientas y Servicios</h2>

Herramienta/Servicio | Propósito
-- | --
Git | Control de versiones y clonación de repositorio
Node.js / Python / Go | Entorno de ejecución de tu API
Docker (opcional) | Contenerización del servicio
Render | Alojamiento y gestión de tu API
GitHub Actions | (Opcional) Integración continua / Despliegues


<hr>
<h2>📚 Documentación y Recursos</h2>
<ul>
<li>
<p><strong>Ubicación de esta guía</strong>: <a href="https://github.com/tu-org/tu-backend-api/wiki">Wiki de GitHub de este repositorio</a>.</p>
</li>
<li>
<p>Documentación oficial de Render: <a href="https://render.com/docs">https://render.com/docs</a></p>
</li>
<li>
<p>Render CLI: <a href="https://github.com/render/render-cli">https://github.com/render/render-cli</a></p>
</li>
</ul>
<hr>
<p>🎉 <strong>¡Listo!</strong> Tu API está funcionando en Render. Cada push a <code inline="">main</code> desencadenará un nuevo despliegue automático. Si tienes dudas, consulta la sección de <strong>Problemas Comunes</strong> o contacta al equipo DevOps.</p></body></html><!--EndFragment-->
</body>
</html># Desplegando tu API de Backend en Render (Wiki de GitHub)

## 🚀 Visión General

Esta guía te muestra cómo desplegar tu API de backend en Render, una plataforma PaaS gratuita y moderna, directamente desde tu repositorio de GitHub. Al seguir estos pasos, lograrás:

- Clonar tu repositorio localmente
- Crear un servicio web en Render
- Configurar los comandos de compilación y ejecución
- Definir y administrar variables de entorno
- Verificar el despliegue y revisar registros
- Solucionar problemas comunes

**Beneficios de Render**:
- **Plan gratuito** con 750 horas/mes y 512 MB de RAM
- **Despliegues automáticos** al hacer push en GitHub
- **Previsualizaciones globales de Pull Requests** y fácil reversión
- **Métricas integradas** y transmisión de logs en tiempo real
- **Base de datos PostgreSQL administrada** (opcional)

---

## 📋 Requisitos previos

- Cuenta de GitHub con el repositorio de tu API.
- Cuenta gratuita en Render (https://render.com/).
- (Opcional) Docker instalado localmente si usas Dockerfile.
- (Opcional) Render CLI (`npm install -g @render/cli`) si prefieres la terminal.

---

## 🛠️ Herramientas y Servicios

| Herramienta/Servicio | Propósito                                        |
|----------------------|--------------------------------------------------|
| Git                  | Control de versiones y clonación de repositorio   |
| Node.js / Python / Go| Entorno de ejecución de tu API                    |
| Docker (opcional)    | Contenerización del servicio                     |
| Render               | Alojamiento y gestión de tu API                  |
| GitHub Actions       | (Opcional) Integración continua / Despliegues     |

---

## 🔐 Variables de Entorno

Gestiónalas en el panel de Render (pestaña **Environment**) para no exponer datos sensibles:

| Variable            | Propósito                                           |
|---------------------|-----------------------------------------------------|
| `DATABASE_URL`      | Cadena de conexión a la base de datos               |
| `JWT_SECRET`        | Clave secreta para JWT                              |
| `PORT`              | Puerto de escucha de la aplicación (e.g., `10000`)  |
| `NODE_ENV`          | `production` o `development`                        |
| `API_KEY`           | Clave de servicios externos (Stripe, etc.)          |

> **Importante:** Nunca comitees estas variables. Usa el UI de Render o `render.yaml` con secretos.

---

## ⚙️ Pasos de Despliegue

### 1. Clonar el Repositorio

```bash
git clone https://github.com/tu-org/tu-backend-api.git
cd tu-backend-api
```

### 2. Crear un Nuevo Servicio Web en Render

1. Entra en Render y haz clic en **New +** → **Web Service**.
2. Conecta tu cuenta de GitHub y selecciona el repositorio `tu-backend-api`.
3. Completa los campos:
   - **Name**: `backend-api`
   - **Region**: Región más cercana a tus usuarios
   - **Branch**: `main`
   - **Build Command**: `npm install && npm run build` (ajusta según tu proyecto)
   - **Start Command**: `npm start` (o tu comando de arranque)
   - **Environment**: `Docker` si usas Dockerfile, o `Node.js` (u otro runtime)
4. Haz clic en **Create Web Service**.

### 3. Configurar Variables de Entorno

- Ve a **Environment** → **Add Environment Variable** en tu servicio.
- Añade cada variable con su nombre y valor (ver tabla arriba).
- Guarda los cambios.

### 4. Desplegar Manualmente (opcional)

Render despliega automáticamente en cada push a `main`. Para forzar un despliegue:
1. En el dashboard de tu servicio, haz clic en **Manual Deploy**.
2. Selecciona la rama `main` y presiona **Deploy Latest Commit**.

---

## ✔️ Verificación del Despliegue

1. **Estado del Servicio**: Debe aparecer **Live** con punto verde.
2. **Endpoint de Salud**: Visita `https://backend-api.onrender.com/health` (o tu ruta `/status`).
3. **Prueba de Endpoints**:
   ```bash
   curl https://backend-api.onrender.com/api/v1/users
   ```
4. **Revisar Logs**: En **Logs**, verifica que no haya errores y que la aplicación arranque correctamente.

---

## 🐞 Problemas Comunes y Soluciones

| Problema                            | Causa                                | Solución                                                  |
|-------------------------------------|--------------------------------------|-----------------------------------------------------------|
| Error en build                      | Comando de build incorrecto          | Revisa `package.json` y rutas de archivos                 |
| Variable de entorno faltante        | No configurada en Render             | Añade la variable en **Environment**                      |
| Error de puerto                     | Puerto por defecto (80) conflictivo  | Configura `PORT` en variables de entorno                  |
| Fallo en Dockerfile                 | Sintaxis o base image incorrecta     | Corrige el `Dockerfile` según la documentación oficial    |
| Errores CORS al llamar desde cliente| CORS no habilitado                   | Agrega `npm install cors && app.use(cors())`               |

---

## 📚 Documentación y Recursos

- **Ubicación de esta guía**: [[Wiki de GitHub de este repositorio](https://github.com/tu-org/tu-backend-api/wiki)](https://github.com/tu-org/tu-backend-api/wiki).
- Documentación oficial de Render: https://render.com/docs
- Render CLI: https://github.com/render/render-cli

---

🎉 **¡Listo!** Tu API está funcionando en Render. Cada push a `main` desencadenará un nuevo despliegue automático. Si tienes dudas, consulta la sección de **Problemas Comunes** o contacta al equipo DevOps.