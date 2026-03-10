# Acceso Móvil a Claude Code

> **⚠️ ESTADO: WIP / NO PROBADO**
>
> Esta guía es un trabajo en progreso. La configuración no ha sido completamente probada en diferentes entornos.
> Úsala bajo tu propio riesgo. Las contribuciones y el feedback son bienvenidos.

---

## El Problema

El CLI de Claude Code es un **proceso interactivo local**, no un servicio con una API de sesión. Cada instancia es autónoma. Incluso `claude --remote` solo delega la ejecución — no crea un sistema de relay.

**Lo que falta**: Un modo nativo `claude --serve` que exponga una API WebSocket, permita múltiples clientes y mantenga el mismo contexto de conversación.

**La solución alternativa**: Exponer tu terminal via navegador web usando `ttyd`, accesible desde cualquier lugar via VPN `Tailscale`.

---

## Solución: ttyd + Tailscale

```
TU COMPUTADORA                   TU TELÉFONO
┌─────────────────┐               ┌─────────────────┐
│  Claude Code    │◄──────────────│  Navegador      │
│  (se ejecuta   │   Tailscale   │  (misma sesión) │
│   aquí)        │   (VPN)       │                 │
└─────────────────┘               └─────────────────┘
```

- **ttyd**: Expone tu terminal en un navegador web
- **Tailscale**: VPN gratuita que le da a tu computadora una IP fija, accesible desde cualquier lugar (4G, WiFi público, etc.)
- **tmux**: Mantiene la sesión viva incluso si cierras el navegador

**Caso de uso**: Seguir y continuar sesiones de Claude Code desde tu teléfono (en el transporte, lejos del escritorio, etc.)

---

## Comparación de Arquitecturas

### ttyd + Tailscale (Auto-hospedado)

```
TU COMPUTADORA                   TU TELÉFONO
┌─────────────────┐               ┌─────────────────┐
│  Claude Code    │◄──────────────│  Navegador      │
│  (se ejecuta   │   Tailscale   │  (misma sesión) │
│   aquí)        │   VPN         │                 │
│  ┌───────────┐  │               └─────────────────┘
│  │   ttyd    │  │
│  └───────────┘  │
└─────────────────┘
✅ Seguro según ToS: CLI oficial, sin intermediario en la nube
```

### Happy Coder (App nativa)

```
TU COMPUTADORA                   TU TELÉFONO
┌─────────────────┐               ┌─────────────────┐
│  Claude Code    │               │  Happy App      │
│  (CLI oficial)  │◄─────────────►│  (Expo nativo)  │
│       ▲         │   Sync local  │                 │
│  subprocess     │               └─────────────────┘
│  ┌───────────┐  │
│  │ Happy Hub │  │
│  └───────────┘  │
└─────────────────┘
✅ Seguro según ToS: Wrapper local, subprocess Node.js
```

### Remoto.sh (Relay en la nube)

```
NUBE DE REMOTO                    TU TELÉFONO
┌─────────────────┐               ┌─────────────────┐
│  Docker         │◄──────────────│  Navegador      │
│  Container      │   WebSocket   │                 │
│  ┌───────────┐  │               └─────────────────┘
│  │ Claude    │  │
│  │ Code CLI  │  │
│  └───────────┘  │
└─────────────────┘
⚠️ Riesgo de ToS: Cloud wrapping = potencial "proxy no autorizado"
```

---

## ¿Por Qué Este Enfoque?

### Consideraciones de ToS

Algunos wrappers de terceros (como OpenCode) han sido bloqueados por Anthropic por violaciones de ToS. Este enfoque es **seguro según los ToS** porque:

- Estás usando el **CLI oficial de Claude Code**
- ttyd solo expone tu terminal via navegador (sin wrapper)
- Tailscale es solo una VPN para acceso seguro
- Ningún cliente de terceros interactúa con la API de Claude

---

## Prerrequisitos

- macOS o Linux
- CLI de Claude Code instalado y autenticado
- Cuenta de Tailscale (el tier gratuito funciona)

---

## Instalación

### Script de Configuración Rápida

```bash
#!/bin/bash
# claude-mobile-setup.sh

set -e

echo "=== Setup Claude Code Mobile ==="

# 1. Install ttyd + tmux
echo "[1/2] Installing ttyd..."
if [[ "$OSTYPE" == "darwin"* ]]; then
    brew install ttyd tmux
else
    sudo apt install -y tmux
    sudo snap install ttyd --classic
fi

# 2. Install Tailscale
echo "[2/2] Installing Tailscale..."
if [[ "$OSTYPE" == "darwin"* ]]; then
    brew install tailscale
else
    curl -fsSL https://tailscale.com/install.sh | sh
fi

# 3. Create launcher script
mkdir -p ~/.local/bin
cat > ~/.local/bin/claude-mobile << 'EOF'
#!/bin/bash
PORT=7681
PASS="${CLAUDE_MOBILE_PASS:-claude123}"

TS_IP=$(tailscale ip -4 2>/dev/null || echo "not connected")

echo "══════════════════════════════════"
echo "  CLAUDE CODE MOBILE"
echo "══════════════════════════════════"
echo "  URL:  http://$TS_IP:$PORT"
echo "  User: claude"
echo "  Pass: $PASS"
echo "══════════════════════════════════"
echo ""
echo "Open this URL on your phone."
echo "Press Ctrl+C to stop."
echo ""

# Kill existing session if any
tmux kill-session -t cc 2>/dev/null || true

# Start Claude in tmux, expose via ttyd
tmux new-session -d -s cc 'claude'
exec ttyd -W -p $PORT -c "claude:$PASS" tmux attach -t cc
EOF

chmod +x ~/.local/bin/claude-mobile

# Add to PATH
if [[ ":$PATH:" != *":$HOME/.local/bin:"* ]]; then
    echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
    echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
fi

echo ""
echo "=== Installation Complete ==="
echo ""
echo "Next steps:"
echo "  1. Run: tailscale up"
echo "  2. Run: source ~/.zshrc"
echo "  3. Run: claude-mobile"
echo ""
```

### Instalación Manual

```bash
# macOS
brew install ttyd tmux tailscale

# Linux (Debian/Ubuntu)
sudo apt install -y tmux
sudo snap install ttyd --classic
curl -fsSL https://tailscale.com/install.sh | sh
```

---

## Uso

### Primera Configuración

```bash
# 1. Conectar a Tailscale (una sola vez)
tailscale up
# Sigue el enlace para autenticarte con Google/GitHub/etc.

# 2. Instala Tailscale en tu teléfono
# iOS: App Store → Tailscale
# Android: Play Store → Tailscale
# Inicia sesión con la misma cuenta

# 3. Inicia Claude Code Mobile
claude-mobile
```

### Salida

```
══════════════════════════════════
  CLAUDE CODE MOBILE
══════════════════════════════════
  URL:  http://100.78.42.15:7681
  User: claude
  Pass: claude123
══════════════════════════════════
```

### En Tu Teléfono

1. Abre Safari/Chrome
2. Ve a `http://100.78.42.15:7681` (usa tu IP real de Tailscale)
3. Inicia sesión con `claude` / `claude123`
4. Ahora tienes Claude Code en tu navegador

---

## Configuración

### Cambiar Contraseña

```bash
export CLAUDE_MOBILE_PASS="your-secure-password"
claude-mobile
```

O agrégalo a la configuración de tu shell:

```bash
echo 'export CLAUDE_MOBILE_PASS="your-secure-password"' >> ~/.zshrc
```

### Cambiar Puerto

Edita `~/.local/bin/claude-mobile` y cambia `PORT=7681` a tu puerto preferido.

---

## Seguridad

| Capa | Protección |
|------|------------|
| **Red** | Tailscale usa encriptación WireGuard |
| **Autenticación** | Auth básica (usuario:contraseña) via ttyd |
| **Acceso** | Solo accesible desde tu red Tailscale |

**Recomendaciones**:
- Usa una contraseña segura (no la predeterminada `claude123`)
- No expongas ttyd directamente a internet sin Tailscale
- Mantén el cliente de Tailscale actualizado en todos los dispositivos

---

## Solución de Problemas

### "not connected" en lugar de IP

```bash
# Verificar estado de Tailscale
tailscale status

# Si está desconectado, reconectar
tailscale up
```

### No puedo acceder desde el teléfono

1. Asegúrate de que la app de Tailscale esté instalada en el teléfono y conectada a la misma cuenta
2. Verifica que el firewall no esté bloqueando el puerto 7681
3. Intenta acceder localmente primero: `http://localhost:7681`

### La sesión no persiste

La sesión de tmux debería persistir. Para reconectarse manualmente:

```bash
tmux attach -t cc
```

### Comando ttyd no encontrado

```bash
# macOS
brew reinstall ttyd

# Linux
sudo snap install ttyd --classic
```

---

## Comparación de Alternativas

| Solución | Tipo | Ventajas | Desventajas | ToS | Stars |
|----------|------|----------|-------------|-----|-------|
| **ttyd + Tailscale** ✅ | Auto-hospedado | Gratuito, máximo control, CLI oficial | Setup manual, UX de terminal | ✅ Seguro | N/A |
| [Happy Coder](https://github.com/slopus/happy) | App nativa | Voz, encriptación, multi-instancias, mobile-first | Dependencia de proyecto tercero | ✅ Seguro | 7.8K |
| [Remoto.sh](https://remoto.sh) | Relay en la nube | Setup rápido, solo navegador | Cloud wrapping, latencia, costo | ⚠️ Riesgo | N/A |
| tmux + SSH | Auto-hospedado | Cero dependencias, CLI oficial | Necesita cliente SSH móvil | ✅ Seguro | N/A |

Elegimos ttyd + Tailscale porque:
- Es simplemente tu terminal expuesta via navegador
- Sin wrapper de terceros alrededor de Claude Code
- Cero riesgo de ToS — estás usando el CLI oficial

---

### Happy Coder - Alternativa Recomendada

Si prefieres una **app nativa** en lugar de una terminal web:

- **Repo**: [github.com/slopus/happy](https://github.com/slopus/happy)
- **Stars**: 7.8K (enero 2026)
- **Licencia**: MIT
- **Stack**: Tauri (desktop) + Expo (mobile)
- **Providers**: Claude Code, Codex, Gemini

**Por qué es seguro según ToS**: Happy Coder es un wrapper local que ejecuta el CLI oficial via subprocess Node.js. Sin llamadas directas a la API, sin proxy en la nube.

**Instalación**:
```bash
npm i -g happy-coder && happy
```

---

### Remoto.sh - Alternativa en la Nube (con riesgos)

**Por qué es riesgoso**: Remoto.sh usa contenedores Docker en la nube como relay. Según los ToS de Anthropic (§4.2), los "proxies no autorizados que enmascaran el origen de las solicitudes" están prohibidos. Se han reportado suspensiones en Reddit/HN por uso similar.

> **Recomendación**: Prefiere Happy Coder o ttyd+Tailscale para evitar riesgos de ToS.

---

## Recursos Relacionados

- [ttyd GitHub](https://github.com/tsl0922/ttyd) - Servidor web de terminal
- [Tailscale](https://tailscale.com/) - VPN sin configuración
- [ttyd + Claude Code Guide](https://aiengineerguide.com/blog/agentic-cli-browser-ttyd/) - Tutorial de la comunidad
- [Guía de configuración en VPS](https://joshualent.com/snippets/claude-phone/) - Alternativa: ejecutar en VPS

---

## Fuentes

- [Happy Coder GitHub](https://github.com/slopus/happy) - 7.8K ⭐, licencia MIT
- [ttyd GitHub](https://github.com/tsl0922/ttyd) - Servidor web de terminal
- [Tailscale](https://tailscale.com/) - VPN sin configuración
- [Remoto.sh](https://remoto.sh) - Terminal en la nube (riesgo de ToS anotado)
- ToS Anthropic §4.2 - Proxies no autorizados

---

## Contribuir

Esta documentación está en estado **WIP/NO PROBADO**. Si pruebas esta configuración, por favor comparte:
- Tu OS/entorno
- Cualquier problema encontrado
- Mejoras sugeridas

Abre un issue o PR en este repositorio.

---

*Última actualización: Enero 2026 | Estado: WIP/NO PROBADO | Datos verificados: Happy Coder 7.8K ⭐ (2026-01-19)*
