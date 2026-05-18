# Modelo de Dominio

## Diccionario de Términos

| Término | Definición |
|---------|------------|
| **Account** | Cuenta de billetera de un usuario, con un balance y una moneda base. |
| **Asset** | Instrumento financiero tradable: acción, bono, ETF, criptomoneda. |
| **Order** | Intención de compra o venta de un instrumento con precio y cantidad. |
| **Portfolio** | Conjunto de posiciones de un usuario en diferentes activos. |
| **Position** | Tenencia de un instrumento: cantidad, precio promedio, P&L. |
| **Transaction** | Movimiento de fondos (depósito, retiro, transferencia, fee). |
| **Quote** | Cotización de un activo: bid, ask, last price, timestamp. |
| **Execution** | Resultado de una orden ejecutada: precio, cantidad, contraparte. |
| **Custody** | Resguardo de activos crypto o valores tradicionales. |

## Aggregates

### Account Aggregate

- **Root**: `Account`
- **Entidades**: `AccountMovement`
- **Value Objects**: `Money`, `Currency`, `AccountType`
- **Invariantes**: Balance no puede ser negativo (para cuentas no crédito); toda modificación genera un `AccountMovement`.

### Order Aggregate

- **Root**: `Order`
- **Entidades**: `Execution`
- **Value Objects**: `OrderType`, `OrderSide`, `OrderStatus`, `Price`, `Quantity`
- **Invariantes**: Cantidad > 0; precio obligatorio para limit/stop; solo ejecutable si cuenta tiene fondos suficientes (pre-trade check).

### Portfolio Aggregate

- **Root**: `Portfolio`
- **Entidades**: `Position`
- **Value Objects**: `AssetId`, `AveragePrice`, `MarketValue`
- **Invariantes**: El total de posiciones debe reflejar las ejecuciones netas de órdenes.

### CryptoWallet Aggregate

- **Root**: `CryptoWallet`
- **Entidades**: `CryptoTransaction`
- **Value Objects**: `BlockchainNetwork`, `Address`, `TxHash`, `GasFee`
- **Invariantes**: Las transacciones outbound solo pueden crearse si hay balance confirmado suficiente.

## Eventos de Dominio

| Evento | Contexto | Consumidores |
|--------|----------|--------------|
| `AccountCreated` | Wallet | Notification, KYC |
| `FundsDeposited` | Wallet | Portfolio, Trading |
| `OrderPlaced` | Trading | Risk, Notification |
| `OrderExecuted` | Trading | Portfolio, Settlement, Notification |
| `PositionUpdated` | Trading | Reporting, Tax |
| `CryptoTxConfirmed` | Crypto | Portfolio, Notification |
| `KycApproved` | Identity | Wallet, Trading |

## Diagrama Entidad-Relación Conceptual

```
[User] 1 ----> * [Account]
                |
                * [AccountMovement]

[User] 1 ----> * [Order]
                |
                * [Execution]

[User] 1 ----> 1 [Portfolio]
                |
                * [Position] --links--> [Asset]

[User] 1 ----> * [CryptoWallet]
                |
                * [CryptoTransaction]
```

## Servicios de Dominio

- `PreTradeRiskService`: Valida fondos, límites y compliance antes de ejecutar una orden.
- `PricingService`: Calcula valor de mercado de un portfolio dado un mapa de cotizaciones.
- `SettlementService`: Concilia movimientos de cuenta vs ejecuciones vs custody externo.
- `FeeCalculationService`: Aplica fee schedule según tier y tipo de operación.
