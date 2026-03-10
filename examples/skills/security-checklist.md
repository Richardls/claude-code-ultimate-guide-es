---
name: security-checklist
description: Checklist integral de seguridad para aplicaciones web
---

# Skill de Checklist de Seguridad

## Auditoría Rápida de Seguridad

### Autenticación
- [ ] Contraseñas hasheadas con bcrypt/argon2 (factor de costo >= 10)
- [ ] Tokens de sesión son criptográficamente aleatorios
- [ ] Tokens JWT tienen expiración corta (15min acceso, 7d refresco)
- [ ] Límite de intentos en endpoints de login
- [ ] Bloqueo de cuenta tras intentos fallidos

### Autorización
- [ ] Cada endpoint de API verifica permisos
- [ ] Sin IDOR (Referencias Directas Inseguras a Objetos)
- [ ] Control de acceso basado en roles implementado
- [ ] Operaciones sensibles requieren re-autenticación

### Validación de Entrada
- [ ] Toda la entrada del usuario validada del lado del servidor
- [ ] Subida de archivos restringida por tipo y tamaño
- [ ] Consultas SQL usan sentencias parametrizadas
- [ ] Salida HTML codificada para prevenir XSS

### Protección de Datos
- [ ] Datos sensibles cifrados en reposo
- [ ] HTTPS aplicado en todas partes
- [ ] Cookies seguras (HttpOnly, Secure, SameSite)
- [ ] Sin datos sensibles en URLs o logs

### Headers y CORS
- [ ] Header Content-Security-Policy configurado
- [ ] X-Content-Type-Options: nosniff
- [ ] X-Frame-Options: DENY (o SAMEORIGIN)
- [ ] Strict-Transport-Security habilitado
- [ ] CORS correctamente restringido

## Patrones de Código

### Prevención de Inyección SQL
```javascript
// VULNERABLE
db.query(`SELECT * FROM users WHERE id = ${userId}`);

// SEGURO
db.query('SELECT * FROM users WHERE id = $1', [userId]);
```

### Prevención de XSS
```javascript
// VULNERABLE
element.innerHTML = userInput;

// SEGURO
element.textContent = userInput;

// SEGURO (con sanitización)
element.innerHTML = DOMPurify.sanitize(userInput);
```

### Protección CSRF
```javascript
// Generar token
const csrfToken = crypto.randomBytes(32).toString('hex');
session.csrfToken = csrfToken;

// Validar en POST
if (req.body.csrf !== session.csrfToken) {
  throw new ForbiddenError('Invalid CSRF token');
}
```

### Gestión de Secretos
```javascript
// NUNCA en el código
const API_KEY = 'sk-abc123...';

// Variables de entorno
const API_KEY = process.env.API_KEY;

// Gestor de secretos (producción)
const secret = await secretsManager.getSecret('api-key');
```

## Ejemplo de Headers de Seguridad

```javascript
// Middleware de Express
app.use((req, res, next) => {
  res.setHeader('X-Content-Type-Options', 'nosniff');
  res.setHeader('X-Frame-Options', 'DENY');
  res.setHeader('X-XSS-Protection', '1; mode=block');
  res.setHeader('Strict-Transport-Security', 'max-age=31536000; includeSubDomains');
  res.setHeader('Content-Security-Policy', "default-src 'self'");
  next();
});
```

## Seguridad de Dependencias

```bash
# Verificar vulnerabilidades
npm audit

# Auto-corregir lo posible
npm audit fix

# Verificar paquetes desactualizados
npm outdated

# Actualizar dependencias
npm update
```

## Registro de Eventos de Seguridad

```javascript
// Eventos a registrar
logger.security({
  event: 'login_failed',
  ip: req.ip,
  email: req.body.email,
  reason: 'invalid_password',
  timestamp: new Date().toISOString()
});

// Nunca registrar
// - Contraseñas
// - Números completos de tarjetas de crédito
// - Tokens de sesión
// - Datos personales (en producción)
```

## Checklist Pre-Despliegue

1. [ ] Ejecutar `npm audit` - sin vulnerabilidades críticas
2. [ ] Todos los secretos en variables de entorno
3. [ ] Modo debug deshabilitado
4. [ ] Los mensajes de error no exponen información interna
5. [ ] Solo HTTPS (HTTP redirige a HTTPS)
6. [ ] Credenciales de base de datos rotadas
7. [ ] Logging configurado (sin datos sensibles)
8. [ ] Estrategia de respaldo probada
