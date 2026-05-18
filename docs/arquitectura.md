# Arquitectura del Sistema

## Diseño de Alto Nivel

```
┌─────────────────────────────────────────────────────────────┐
│                        CLIENTES                              │
│  Mobile (iOS/Android)  │  Web (React)  │  API Third Parties │
└────────────────────┬────────────────────────────────────────┘
                     │
┌────────────────────┴────────────────────────────────────────┐
│                    API GATEWAY (Kong/AWS/etc)                 │
│   AuthN/AuthZ  │  Rate Limiting  │  Routing  │  WAF           │
└────────────────────┬───────────────────────────────────────────┘
                     │
┌────────────────────┴────────────────────────────────────────┐
│                   LAYER: APPLICATION                         │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────────────┐ │
│  │  Wallet     │  │  TradFi     │  │  Crypto              │ │
│  │  Module     │  │  Module     │  │  Module              │ │
│  └─────────────┘  └─────────────┘  └──────────────────────┘ │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────────────┐ │
│  │  KYC        │  │  Operations │  │  Notifications       │ │
│  │  Module     │  │  Module     │  │  Module              │ │
│  └─────────────┘  └─────────────┘  └──────────────────────┘ │
└────────────────────┬──────────────────────────────────────────┘
                     │
┌────────────────────┴────────────────────────────────────────┐
│                   LAYER: DOMAIN / CORE                     │
│  ┌─────────────┐  ┌─────────────┐  ┌────────────────────┐ │
│  │  Account    │  │  Order      │  │  Asset              │ │
│  │  Aggregate  │  │  Aggregate  │  │  Value Object       │ │
│  └─────────────┘  └─────────────┘  └────────────────────┘ │
│  ┌─────────────┐  ┌─────────────┐  ┌────────────────────┐ │
│  │  Portfolio  │  │  Transaction│  │  Fee & Pricing     │ │
│  │  Aggregate  │  │  Aggregate  │  │  Domain Service    │ │
│  └─────────────┘  └─────────────┘  └────────────────────┘ │
└────────────────────┬────────────────────────────────────────┘
                     │
┌────────────────────┴────────────────────────────────────────┐
│              LAYER: INFRASTRUCTURE / ADAPTERS              │
│  ┌─────────────┐  ┌─────────────┐  ┌────────────────────┐ │
│  │  Quote      │  │  Execution  │  │  Custody           │ │
│  │  Provider   │  │  Provider   │  │  Provider          │ │
│  │  Adapter    │  │  Adapter    │  │  Adapter           │ │
│  └─────────────┘  └─────────────┘  └────────────────────┘ │
│  ┌─────────────┐  ┌─────────────┐  ┌────────────────────┐ │
│  │  KYC        │  │  Payment    │  │  Notification      │ │
│  │  Provider   │  │  Provider   │  │  Provider          │ │
│  │  Adapter    │  │  Adapter    │  │  Adapter           │ │
│  └─────────────┘  └─────────────┘  └────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                     │
┌────────────────────┴────────────────────────────────────────┐
│              LAYER: EXTERNAL PROVIDERS                       │
│  Bloomberg  │  IEX  │  Alpaca  │  Fireblocks  │  Binance  │
│  Onfido     │  Jumio│  Stripe  │  Twilio      │  SendGrid │
└─────────────────────────────────────────────────────────────┘
```

## Patrón Arquitectónico: Hexagonal / Ports & Adapters

El sistema adopta **Arquitectura Hexagonal (Ports & Adapters)** para garantizar que la lógica de negocio no dependa de tecnologías o proveedores externos.

### Puertos (Ports)

Define interfaces que la capa de dominio expone o consume.

- **Inbound**: `OrderPlacementPort`, `BalanceQueryPort`, `QuoteRequestPort`
- **Outbound**: `QuoteProviderPort`, `ExecutionProviderPort`, `CustodyProviderPort`, `KycProviderPort`, `PaymentProviderPort`

### Adaptadores (Adapters)

Implementan los puertos para conectar con tecnología específica.

- **Primary/Driving**: REST Controllers, GraphQL Resolvers, Message Consumers
- **Secondary/Driven**: AlpacaAdapter, FireblocksAdapter, OnfidoAdapter, PostgresRepository

## Bounded Contexts

1. **Wallet Context**: Saldos, cuentas, movimientos, transferencias.
2. **Trading Context**: Órdenes, cotizaciones, portfolio, P&L.
3. **Crypto Context**: Wallets crypto, transacciones on-chain, swaps.
4. **Identity Context**: Usuarios, KYC, permisos, autenticación.
5. **Settlement Context**: Clearing, conciliación, fees.
6. **Notification Context**: Emails, push, SMS, webhooks.

## Tecnologías Sugeridas

| Capa | Tecnología |
|------|------------|
| Backend | Java/Spring Boot, Go, o Node.js/TypeScript con NestJS |
| Database | PostgreSQL (transaccional), TimescaleDB (series temporales), Redis (cache) |
| Message Broker | Apache Kafka o RabbitMQ |
| Blockchain Indexing | The Graph o nodos propios |
| HSM / Key Management | AWS KMS, HashiCorp Vault, MPC (Fireblocks, Qredo) |
| Infra | Kubernetes / Docker / Terraform |
| Observabilidad | Prometheus, Grafana, Jaeger/Zipkin, ELK Stack |

## Estrategia de Cambio de Provider

1. **Abstracción por Interface**: Cada capability externa define una interface en el dominio.
2. **Factory + Configuración**: Un `ProviderFactory` resuelve la implementación activa basándose en configuración por entorno o por cliente.
3. **Adapter por Proveedor**: Cada proveedor tiene su paquete/módulo con traducción de modelos propios al modelo de dominio canónico.
4. **Feature Flag / Canary**: Permite rutear tráfico a un nuevo proovedor de forma gradual.
5. **Circuit Breaker**: Fallback automático si el proveedor activo falla.

```java
// Ejemplo conceptual
interface QuoteProvider {
    Quote getQuote(AssetId asset);
}

class AlpacaQuoteAdapter implements QuoteProvider { ... }
class IEXQuoteAdapter implements QuoteProvider { ... }

class QuoteProviderFactory {
    QuoteProvider getActive() {
        return config.getProvider("quote"); // "alpaca" o "iex"
    }
}
```
