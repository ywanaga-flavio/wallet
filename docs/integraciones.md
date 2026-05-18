# Estrategia de Integraciones y Proveedores

## Principios de Integración

1. **Intercambiabilidad**: Todo proveedor debe ser reemplazable sin modificar el dominio.
2. **Aislamiento de Fallas**: Un proveedor caído no debe afectar otras funcionalidades.
3. **Observabilidad**: Todas las llamadas a proveedores deben ser trazables y monitoreables.
4. **Idempotencia**: Las operaciones críticas deben ser idempotentes ante reintentos.
5. **Circuit Breaking**: Desconexión automática de proveedores con alta tasa de error.

## Taxonomía de Proveedores

### 1. Cotización de Precios (Quote Provider)

Responsabilidad: Proveer precios de mercado (bid/ask/last) para instrumentos.

| Proveedor | Capacidades | Latencia | Cobertura |
|-----------|-------------|----------|-----------|
| IEX Cloud | Equities, ETFs | Baja | USA principalmente |
| Alpaca Markets | Equities, crypto | Baja | USA |
| Bloomberg API | Global, profesional | Muy baja | Global |
| Twelve Data | Equities, forex, crypto | Media | Multi-mercado |
| CoinGecko / CoinMarketCap | Crypto | Media | Global crypto |

**Estrategia de Cambio**:
```
Consumer -> QuoteService (dominio) -> QuoteProviderPort 
    -> AlpacaQuoteAdapter (hoy)
    -> IEXQuoteAdapter (mañana, via config)
```

### 2. Ejecución de Órdenes (Execution Provider)

Responsabilidad: Enviar, modificar y cancelar órdenes de mercado.

| Proveedor | Mercados | API | Consideraciones |
|-----------|----------|-----|-----------------|
| Alpaca | USA equities, crypto | REST/WS | Commission-free, buena para retail |
| Interactive Brokers | Global, multi-asset | REST/Fix | Costos bajos, muy completo |
| DriveWealth | Fractional, USA | REST | White-label friendly |
| ETDtradex / local | Argentina / LATAM | REST/Fix | Requerido para compliance local |

**Estrategia de Cambio**:
- El `ExecutionProviderPort` define métodos: `placeOrder`, `modifyOrder`, `cancelOrder`, `getOrderStatus`.
- Cada adaptador traduce los estados del proveedor al enum `OrderStatus` del dominio.
- Los IDs de orden externa se mapean al ID interno en una tabla de correlación.

### 3. Custodia Crypto (Custody Provider)

Responsabilidad: Generar addresses, firmar transacciones, gestionar keys.

| Proveedor | Modelo | Redes Soportadas | MPC/HSM |
|-----------|--------|------------------|---------|
| Fireblocks | MPC, multi-party | BTC, ETH, BSC, SOL, etc. | MPC |
| BitGo | Custodia + self | Multi | HSM |
| Copper | MPC, multi-red | Extensivo | MPC |
| In-house (Geth, Bitcoin Core) | Self-custody | Limitado | HSM propio |

**Estrategia de Cambio**:
- `CustodyProviderPort`: `generateAddress`, `signTransaction`, `getBalance`, `monitorConfirmations`.
- El `CryptoWalletAggregate` no sabe qué custodia se usa; la fábrica se lo provee.
- Un usuario puede tener wallets en distintos custody providers según el activo.

### 4. KYC / Identidad (KYC Provider)

Responsabilidad: Verificación de identidad, documentos, watchlists.

| Proveedor | Jurisdicciones | Capacidades | SDKs |
|-----------|----------------|-------------|------|
| Onfido | Global | Documento, selfie, liveness | SDK móvil y web |
| Jumio | Global | Documento, AML, biometría | Buen SDK web |
| SumSub | Global, bueno en LATAM | Todo KYC/AML | Flexible |
| Veriff | Europa, USA | Velocidad | Buen UX |

**Estrategia de Cambio**:
- `KycProviderPort`: `initiateCheck`, `getStatus`, `getResult`.
- Resultados normalizados: enum `KycStatus { PENDING, APPROVED, REJECTED, MANUAL_REVIEW }`.
- El `IdentityContext` actúa sobre el resultado normalizado, no sobre payloads de proveedor.

### 5. Pagos Fiat (Payment Provider)

Responsabilidad: Procesar depósitos y retiros en moneda fiduciaria.

| Proveedor | Cobertura | Medios | Consideraciones |
|-----------|-----------|--------|---------------|
| Stripe | Global | Tarjeta, transferencia, SEPA | Buenos SDKs |
| MercadoPago | LATAM | Múltiples | Líder en Argentina/Brasil |
| Lemon / Ualá (si integran B2B) | Argentina | Transferencia, tarjeta | Local |
| Adyen | Global | Extensivo | Enterprise |

### 6. Notificaciones (Notification Provider)

Responsabilidad: Entregar emails, push, SMS.

| Proveedor | Canales | Fiabilidad | Consideraciones |
|-----------|---------|------------|---------------|
| SendGrid | Email | Alta | Buen dashboard |
| Twilio | SMS, WhatsApp, Email | Alta | Omnicanal |
| Firebase FCM | Push móvil | Alta | Gratuito para volúmenes razonables |

## Arquitectura de Adaptadores

```
┌─────────────────────────────────────────────────────────────┐
│                    Provider Gateway                          │
│                                                              │
│   ┌─────────────────┐     ┌─────────────────────────┐     │
│   │  Config Store    │     │  Provider Registry       │     │
│   │  (active provider)│     │  (available adapters)    │     │
│   └─────────────────┘     └─────────────────────────┘     │
│                                                              │
│   ┌─────────────────────────────────────────────────┐       │
│   │  Circuit Breaker & Retry (Resilience4j/Polly)   │       │
│   └─────────────────────────────────────────────────┘       │
│                                                              │
│   ┌─────────────────────────────────────────────────┐       │
│   │  Anti-Corruption Layer (ACL)                   │       │
│   │  - Traduce DTOs de proveedor a modelos dominio │       │
│   │  - Maneja errores propietarios                  │       │
│   │  - Normaliza estados y formatos                  │       │
│   └─────────────────────────────────────────────────┘       │
└─────────────────────────────────────────────────────────────┘
```

## Manejo de Cambio de Proveedor (Runbook)

1. Desarrollar nuevo `Adapter` implementando el `Port` correspondiente.
2. Ejecutar suite de tests de integración contra sandbox del proveedor.
3. Agregar configuración en `ProviderRegistry` (ej: `quote.provider: iex`).
4. Habilitar `Feature Flag` para ruteo canary (5% de tráfico).
5. Monitorear latencia, error rate y discrepancia de precios vs proveedor anterior.
6. Escalar gradualmente a 50%, 100%.
7. Desactivar proveedor anterior; mantener adapter por rollback seguro.

## Configuración por Proveedor

Ejemplo (`application.yml` o similar):

```yaml
providers:
  quote:
    active: iex
    adapters:
      iex:
        apiKey: ${IEX_API_KEY}
        baseUrl: https://cloud.iexapis.com/v1
      alpaca:
        apiKey: ${ALPACA_API_KEY}
        secretKey: ${ALPACA_SECRET}
        baseUrl: https://paper-api.alpaca.markets
        
  execution:
    active: alpaca
    adapters: ...
    
  custody:
    active: fireblocks
    adapters: ...
```

## Testing de Integraciones

- **Contract Tests**: Pact o similar para validar contrato entre dominio y adapter.
- **Integration Tests**: Tests que ejecutan contra sandbox de cada proveedor.
- **Chaos Tests**: Simular caída de proveedor y verificar fallback/circuit breaker.
- **Shadow Mode**: Ejecutar nuevo proveedor en paralelo sin afectar usuarios, comparar resultados.
