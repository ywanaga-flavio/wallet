# Diseño de API

## Principios de Diseño

- **REST + JSON** para operaciones CRUD y síncronas.
- **GraphQL (opcional v2)** para consultas complejas de portfolio.
- **WebSocket** para cotizaciones en tiempo real y notificaciones push.
- **Webhooks** para eventos asincrónicos (ejecuciones, confirmaciones crypto, resultados KYC).
- **Versionado**: `/v1/`, `/v2/` en URL.
- **Idempotency**: Header `Idempotency-Key` para operaciones POST críticas.

## API REST - Endpoints Principales

### Autenticación

```
POST   /v1/auth/register
POST   /v1/auth/login
POST   /v1/auth/refresh
POST   /v1/auth/mfa/enable
DELETE /v1/auth/sessions/{id}
```

### Cuentas y Billetera

```
GET    /v1/accounts                    # Listar cuentas del usuario
POST   /v1/accounts                    # Crear nueva cuenta
GET    /v1/accounts/{id}/balance
GET    /v1/accounts/{id}/movements     # Paginado, con filtros

POST   /v1/accounts/{id}/deposits      # Iniciar depósito
POST   /v1/accounts/{id}/withdrawals   # Solicitar retiro
GET    /v1/accounts/{id}/withdrawals/{wid}/status

POST   /v1/transfers                   # Transferencia P2P
```

### Cotizaciones

```
GET    /v1/quotes/{symbol}             # Última cotización
GET    /v1/quotes?symbols=AAPL,BTC     # Batch de cotizaciones
GET    /v1/quotes/{symbol}/history?from=...&to=...&interval=1h
```

### Trading TradFi

```
POST   /v1/orders                      # Colocar orden
GET    /v1/orders                    # Listar órdenes del usuario
GET    /v1/orders/{id}
DELETE /v1/orders/{id}               # Cancelar orden

GET    /v1/portfolios                  # Portfolio completo
GET    /v1/portfolios/positions        # Solo posiciones
GET    /v1/portfolios/performance      # Rendimiento histórico
```

### Crypto

```
GET    /v1/crypto/wallets              # Wallets crypto del usuario
POST   /v1/crypto/wallets              # Crear wallet para nueva red
GET    /v1/crypto/wallets/{id}/address # Obtener address de depósito
POST   /v1/crypto/withdrawals        # Retiro a address externa
GET    /v1/crypto/transactions         # Historial on-chain
POST   /v1/crypto/swaps                # Intercambio crypto-crypto
GET    /v1/crypto/balances             # Balances por red/token
```

### KYC / Identidad

```
GET    /v1/kyc/status                  # Estado de KYC actual
POST   /v1/kyc/documents               # Subir documento
POST   /v1/kyc/selfie                  # Subir selfie/biometría
GET    /v1/kyc/profile                 # Perfil de riesgo y límites
```

### Operaciones y Admin (protegido)

```
GET    /v1/admin/providers             # Listar configuración de providers activos
PUT    /v1/admin/providers/{type}      # Cambiar provider activo
GET    /v1/admin/health/providers      # Health check de providers
GET    /v1/admin/reconciliation        # Reportes de conciliación
GET    /v1/audit/operations            # Auditoría de operaciones
```

## WebSocket Channels

```
ws://api.wallet.com/v1/stream

# Suscripciones:
{ "action": "subscribe", "channel": "quotes", "symbols": ["AAPL", "BTC"] }
{ "action": "subscribe", "channel": "orders", "accountId": "123" }
{ "action": "subscribe", "channel": "account", "accountId": "123" }
{ "action": "subscribe", "channel": "notifications", "userId": "456" }
```

## Webhooks (outgoing a clientes)

```
POST <client_webhook_url>

Body:
{
  "eventType": "ORDER_EXECUTED",
  "timestamp": "2024-05-17T12:00:00Z",
  "payload": {
    "orderId": "...",
    "symbol": "AAPL",
    "side": "BUY",
    "quantity": 10,
    "price": 175.50,
    "executionId": "..."
  }
}
```

Eventos emitidos: `ORDER_PLACED`, `ORDER_EXECUTED`, `ORDER_CANCELLED`, `FUNDS_DEPOSITED`, `FUNDS_WITHDRAWN`, `CRYPTO_TX_CONFIRMED`, `KYC_STATUS_CHANGED`, `PRICE_ALERT`.

## Contratos Internos (entre módulos)

Los módulos se comunican via **Event Bus** (Kafka/Rabbit) con mensajes estructurados:

```json
{
  "eventId": "uuid",
  "eventType": "OrderPlaced",
  "aggregateId": "order-123",
  "timestamp": "iso8601",
  "payload": { ... }
}
```

## Esquemas de Respuesta

```json
{
  "success": true,
  "data": { ... },
  "meta": {
    "page": 1,
    "perPage": 20,
    "total": 150
  }
}
```

```json
{
  "success": false,
  "error": {
    "code": "INSUFFICIENT_FUNDS",
    "message": "Saldo insuficiente para cubrir la orden y comisión.",
    "details": { "required": 1000.00, "available": 500.00 }
  }
}
```

## Códigos de Error de Dominio

| Código | HTTP | Descripción |
|--------|------|-------------|
| INSUFFICIENT_FUNDS | 400 | Fondos insuficientes |
| ORDER_REJECTED | 400 | Orden rechazada por broker |
| INVALID_ASSET | 404 | Activo no encontrado |
| KYC_PENDING | 403 | KYC incompleto |
| RATE_LIMIT_EXCEEDED | 429 | Too many requests |
| PROVIDER_UNAVAILABLE | 503 | Proveedor externo caído |
| IDEMPOTENCY_KEY_REUSED | 409 | Key ya usada |
