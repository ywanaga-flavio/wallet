# Casos de Uso Principales

## CU-01: Onboarding de Usuario

**Actor**: Usuario potencial
**Precondición**: Sin cuenta
**Flujo Principal**:
1. Usuario accede a registro (web/mobile).
2. Sistema solicita email, teléfono, password.
3. Sistema envía verificación de email/SMS.
4. Usuario completa verificación.
5. Sistema crea cuenta en estado `PENDING_KYC`.
6. Sistema deriva a flujo de KYC.

**Flujo Alternativo (KYC)**:
6a. Sistema invoca `KycProvider` activo.
7. Usuario sube documento y selfie.
8. Sistema recibe webhook de resultado.
9. Si aprobado, actualiza estado a `ACTIVE`.
10. Si rechazado, notifica con razón y ofrece reintento.

**Postcondición**: Usuario puede operar según tier KYC alcanzado.

---

## CU-02: Depósito de Fondos

**Actor**: Usuario autenticado
**Precondición**: Cuenta activa
**Flujo Principal**:
1. Usuario selecciona "Depositar".
2. Sistema muestra medios disponibles según región y KYC.
3. Usuario elige medio (ej: transferencia bancaria).
4. Sistema muestra instrucciones o inicia checkout con `PaymentProvider`.
5. Usuario confirma operación.
6. `PaymentProvider` confirma recepción.
7. Sistema acredita fondos en `Account` y genera `AccountMovement`.
8. Sistema notifica éxito.

**Postcondición**: Balance de cuenta incrementado.

---

## CU-03: Consulta de Cotización

**Actor**: Usuario autenticado
**Precondición**: Sesión activa
**Flujo Principal**:
1. Usuario busca símbolo (ej: AAPL, BTC-USD).
2. Frontend solicita precio a `QuoteService`.
3. `QuoteService` resuelve `QuoteProvider` activo por configuración.
4. Adapter realiza llamada al proveedor.
5. Adapter normaliza respuesta a modelo de dominio `Quote`.
6. `QuoteService` cachea resultado y responde.
7. Frontend muestra precio, variación y gráfico (si aplica).

**Flujo Alternativo (Cache)**:
4a. Si `QuoteProvider` está caído (`CircuitBreaker OPEN`), `QuoteService` retorna último precio cacheado o fallback a proveedor secundario.

---

## CU-04: Orden de Compra/Venta (TradFi)

**Actor**: Usuario autenticado
**Precondición**: Cuenta con fondos suficientes (compra) / posición suficiente (venta)
**Flujo Principal**:
1. Usuario selecciona activo e ingresa cantidad y tipo de orden (MARKET, LIMIT).
2. Frontend valida formato y envía a `OrderController`.
3. `OrderService` ejecuta `PreTradeRiskService`:
   - Verifica fondos suficientes.
   - Verifica límites de riesgo del usuario.
   - Verifica horario de mercado.
4. `OrderService` crea `Order` en estado `PENDING`.
5. `OrderService` solicita `ExecutionProvider` activo.
6. `ExecutionProviderAdapter` envía orden a API del broker.
7. Broker confirma recepción y asigna ID externo.
8. Sistema almacena mapeo ID interno/externo.
9. Sistema actualiza `Order` a `SUBMITTED`.
10. Broker notifica ejecución via webhook o polling.
11. `ExecutionProviderAdapter` normaliza ejecución y emite evento `OrderExecuted`.
12. Sistema actualiza `Portfolio` (nueva posición o reducción).
13. Sistema genera movimiento de cuenta por monto ejecutado + comisión.
14. Sistema notifica al usuario.

**Flujo Alternativo (Rechazo)**:
7a. Si broker rechaza orden (falta de liquidez, bloqueo), `Order` pasa a `REJECTED` y se notifica.

---

## CU-05: Compra/Venta de Crypto

**Actor**: Usuario autenticado
**Precondición**: Wallet creada para la red seleccionada
**Flujo Principal**:
1. Usuario selecciona criptomoneda y cantidad.
2. Sistema obtiene cotización de `QuoteProvider` activo.
3. Usuario confirma precio (con posible slippage warning).
4. Sistema crea orden de swap o transacción on-chain.
5. `CryptoService` invoca `CustodyProvider` para firmar transacción.
6. `CustodyProvider` (ej: Fireblocks) firma con MPC/HSM.
7. Transacción se broadcast a red blockchain.
8. Sistema escucha confirmaciones via webhook o polling de custodia.
9. Al alcanzar N confirmaciones, sistema marca `CryptoTransaction` como `CONFIRMED`.
10. Sistema actualiza balance crypto del usuario.
11. Sistema notifica éxito con link a explorer.

**Flujo Alternativo (On-chain fail)**:
8a. Si transacción falla (out of gas, nonce issue), `CryptoService` marca `FAILED`, credita fondos de nuevo y notifica.

---

## CU-06: Retiro de Fondos Fiat

**Actor**: Usuario autenticado
**Precondición**: Cuenta con saldo disponible
**Flujo Principal**:
1. Usuario selecciona retiro a cuenta bancaria registrada.
2. Sistema valida que la cuenta bancaria pertenezca al usuario verificado (KYC match).
3. Sistema valida fondos y límites de retiro diario.
4. Usuario confirma con MFA.
5. Sistema crea movimiento de débito en `Account` y marca como `PROCESSING`.
6. Sistema invoca `PaymentProvider` para transferencia.
7. Sistema espera confirmación.
8. Al confirmar, actualiza movimiento a `COMPLETED`.
9. Notifica al usuario.

---

## CU-07: Cambio de Proveedor de Cotización (Operaciones)

**Actor**: Equipo de Producto / DevOps
**Precondición**: Nuevo adapter desarrollado y probado
**Flujo Principal**:
1. Se actualiza configuración activa del proveedor.
2. `ProviderRegistry` invalida caché y comienza a rutear a nuevo adapter.
3. Observabilidad muestra métricas de latencia y precisión.
4. Si anomalías (>1% variación de precios, >500ms latencia), rollback automático o manual.
5. Si estable, se mantiene nuevo proveedor.

---

## Matriz de Casos de Uso vs Módulos

| Caso de Uso | Wallet | Trading | Crypto | Identity | Settlement |
|-------------|--------|---------|--------|----------|------------|
| CU-01 Onboarding | | | | X | |
| CU-02 Depósito | X | | | | X |
| CU-03 Cotización | | X | X | | |
| CU-04 Orden TradFi | | X | | | X |
| CU-05 Crypto Swap | | | X | | X |
| CU-06 Retiro Fiat | X | | | | X |
| CU-07 Cambio Provider | | | | | |
