# REN VLESS Gateway

A high-performance VLESS proxy gateway with WebSocket support and a beautiful admin dashboard.

## Features

- **VLESS over WebSocket** with TLS support
- **Beautiful Admin Dashboard** (dark/light mode, English/Persian)
- **Traffic Quota Management** per user
- **Real-time Statistics** (CPU, RAM, traffic charts)
- **Optimized for Speed**:
  - 512KB relay buffer
  - 2MB batch updates (less lock contention)
  - uvloop event loop
  - TCP_NODELAY + TCP_KEEPALIVE

## Quick Deploy to Render

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy)

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `ADMIN_PASSWORD` | Panel login password | `admin` |
| `SECRET_KEY` | Session encryption key | auto-generated |
| `PORT` | Server port | `8000` |

## Default Login

- Password: `admin` (change immediately in Security tab)

## Client Configuration

Import the generated VLESS link into:
- V2RayNG (Android)
- Nekoray (Windows/Linux)
- Streisand (iOS)
- V2RayN (Windows)

## License

MIT
