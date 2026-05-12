# FinanzasApp - Gestión Financiera Personal Segura

FinanzasApp es una aplicación web para el control de finanzas personales, construida con foco en la **Ciberseguridad y el Desarrollo Seguro**. Este proyecto es la entrega final para la asignatura "Diseño y Desarrollo Web Seguro" (Universidad San Jorge).

## 🚀 Requisitos previos

- Node.js (v18 o superior)
- npm (v9 o superior)
- Docker y Docker Compose (opcional, para despliegue en contenedores)

## 📦 Instalación paso a paso

1. **Clonar el repositorio**:
   ```bash
   git clone https://github.com/tu-usuario/finanzasapp.git
   cd finanzasapp
   ```

2. **Instalar dependencias**:
   ```bash
   npm install
   ```

3. **Variables de entorno**:
   Copia el archivo `.env.example` a `.env` y ajusta los valores:
   ```bash
   cp .env.example .env
   ```
   Asegúrate de cambiar `SESSION_SECRET` por una cadena segura en producción.

4. **Ejecutar en desarrollo**:
   ```bash
   npm run dev
   ```
   La aplicación estará disponible en `http://localhost:3000`.

## 🐳 Ejecutar en producción con Docker

Levantar el entorno completo usando `docker-compose`:
```bash
docker-compose up -d --build
```

## 🧪 Tests y Calidad de Código
El proyecto incluye un pipeline de Integración Continua (CI) en GitHub Actions. Para correr los tests localmente:
```bash
npm test
```

## 🔐 Seguridad Implementada
- **Autenticación**: Contraseñas cifradas (Bcrypt), mitigación de fuerza bruta, política de contraseñas complejas.
- **Vulnerabilidades OWASP**: CSP estricto, protección NoSQLi, XSS mitigado mediante escape en el renderizado, sin exposición de secretos.
- **Marco legal**: Cumplimiento básico de RGPD (consentimiento, minimización de datos, derecho a supresión).

## 🧑‍💻 Credenciales de prueba
Al iniciar por primera vez, puedes registrar un nuevo usuario en la ruta `/register`. No se incluyen datos quemados (hardcoded) por política de seguridad.
