# Consideraciones de Seguridad y Compliance

## Amenazas Principales

### Financieras
- Manipulación de órdenes (order injection, spoofing)
- Fraude en KYC (suplantación de identidad)
- Robo de fondos (acciones no autorizadas, retiros fraudulentos)
- Front-running interno o externo

### Técnicas
- Compromiso de keys privadas crypto
- Ataques a APIs (replay, brute force, DDoS)
- Inyección SQL / NoSQL en repositorios
- Man-in-the-middle en integraciones con proveedores
- Supply-chain attacks en dependencias

## Medidas de Seguridad por Capa

### 1. Autenticación y Autorización

| Medida | Implementación |
|--------|----------------|
| MFA obligatoria | TOTP (Google Authenticator, Authy) y WebAuthn/FIDO2 |
| Session management | JWT con refresh tokens rotativos; timeout de sesión |
| RBAC | Roles: USER, PRO, ADMIN, SUPPORT, AUDITOR |
| API keys separadas | Trading vs read-only con permisos granulares |
| Rate limiting | Por usuario, por IP, por endpoint (ej: trading 100/min, KYC 10/min) |

### 2. Seguridad de Datos

| Medida | Implementación |
|--------|----------------|
| Encriptación en tránsito | TLS 1.3 obligatorio para todo tráfico |
| Encriptación en reposo | AES-256 para DB, backups y logs sensibles |
| Tokenización | PANs de tarjetas, datos bancarios via tokenización |
| Data minimization | Almacenar solo lo necesario para compliance |
| Tokenización de addresses crypto | No exponer addresses reales en logs |

### 3. Seguridad de Keys Crypto

| Estrategia | Nivel |
|------------|-------|
| **MPC (Multi-Party Computation)** | Recomendado: las keys privadas nunca existen en un solo lugar. Fireblocks, Qredo, Safeheron. |
| **HSM (Hardware Security Module)** | Alternativa: AWS CloudHSM, Azure Dedicated HSM. |
| **Shamir's Secret Sharing** | Opcional para cold storage. |
| **Rotación periódica** | Rotar keys cada 90 días o ante incidente. |
| **Segregación** | Una key por red/activo; nunca reusar. |

### 4. Protección de Integraciones con Providers

- **IPs Allowlist**: Restringir acceso desde IPs de la plataforma.
- **Mutual TLS (mTLS)**: Cuando el proveedor lo soporte.
- **Request signing**: HMAC-SHA256 en webhooks y callbacks.
- **Nonce / timestamp validation**: Prevenir replay attacks.
- **Secret rotation**: Rotar API keys de proveedores cada 90 días.

### 5. Seguridad de Desarrollo

- Code review obligatorio por 2 personas antes de merge.
- SAST (SonarQube, Semgrep) en CI/CD.
- DAST y pentesting anuales.
- Dependency scanning (Snyk, OWASP Dependency-Check).
- Secrets scanning (TruffleHog, GitLeaks).
- No credenciales en repositorios; uso de secret managers (HashiCorp Vault, AWS Secrets Manager).

## Compliance

### AML/CFT (Anti-Money Laundering / Counter Financing of Terrorism)

| Requisito | Implementación |
|-----------|----------------|
| KYC verifiable | Documento + selfie + liveness + bureaus |
| Transaction Monitoring | Reglas basadas en umbrales, velocidad, estructuración |
| Screening | Listas OFAC, UN, HMT, EU, y locales; screening en tiempo real |
| SAR/STR | Interface para alertar a compliance officer; generación automática de reportes |
| Record keeping | 5 años de retención de datos de transacciones y KYC |

### Regulaciones por Región

| Región | Regulador | Consideraciones |
|--------|-----------|-----------------|
| Argentina | CNV, BCRA, UIF | Requerimientos de custodia y intermediación; reportes Fiserv/UIF |
| USA | SEC, FINRA, CFTC, FINCEN | Registro como BD/broker; Reg BI; AML programs; SAR filing |
| Europa | ESMA, MiFID II, 5AMLD | Best execution, reporting, passporting |
| Brasil | CVM, Bacen | CCP integration, local custodia |

### Protección de Datos

- GDPR, LGPD, PDPA (según mercado)
- Consentimiento explícito para procesamiento de datos sensibles.
- Derecho al olvido (limitado; no aplica a datos de transacciones por requerimiento legal).
- Data Processing Agreements (DPA) con todos los proveedores.

## Incident Response Plan

1. **Detección**: Alertas automáticas anómalas (retiros grandes, rate anómalo, keys comprometidas).
2. **Contención**: Congelar cuentas afectadas; rotar secrets.
3. **Eradicación**: Remediar raíz; parches.
4. **Recuperación**: Restaurar servicio monitoreado.
5. **Post-mortem**: Documentar lecciones; actualizar runbooks.

## Monitoreo de Seguridad

- SIEM para correlación de logs.
- Alertas para:
  - Múltiples intentos fallidos de login.
  - Retiros > X en 24h sin previa acción similar.
  - Cambios de dirección de retiro seguidos de retiro inmediato.
  - Discrepancia entre balance interno y custody externo.
  - Llamadas a proveedores desde IPs no esperadas.
