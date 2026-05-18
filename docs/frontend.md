# Estrategia de Front-End y Experiencia de Usuario (UX)

El sistema debe ofrecer una experiencia consistente, segura y eficiente tanto en computadoras de escritorio como en dispositivos móviles.

## 1. Arquitectura de Front-End

Se propone un enfoque de **Multi-Plataforma basado en Componentes**, compartiendo la lógica de negocio (estateless) y la comunicación con la API.

### Stack Tecnológico Sugerido
- **Web (PC/Laptop)**: React.js o Next.js con TypeScript.
- **Mobile (iOS/Android)**: Flutter o React Native (para evitar desarrollar dos apps nativas y mantener un solo codebase de lógica).
- **Estado Global**: Zustand o Redux Toolkit para manejar el estado del portfolio y las cotizaciones en tiempo real.
- **Estilos**: Tailwind CSS para un diseño responsivo y consistente.

## 2. Estrategia por Dispositivo

### Experiencia de Escritorio (Web Browser)
Enfoque en **Análisis y Operativa Compleja**.
- **Dashboard Multivista**: Posibilidad de tener múltiples ventanas o widgets (gráficos de precios, libro de órdenes, portfolio, noticias).
- **Teclado y Atajos**: Implementación de shortcuts para traders experimentados (ej: `Ctrl+B` para compra rápida).
- **Gráficos Avanzados**: Integración con librerías como TradingView para análisis técnico detallado.
- **Gestión de Documentos**: Flujo de KYC optimizado para carga de archivos desde el sistema de archivos.

### Experiencia Móvil (App)
Enfoque en **Agilidad y Gestión Diaria**.
- **Interacciones Táctiles**: Navegación basada en gestos, botones grandes y flujo simplificado.
- **Notificaciones Push**: Alertas instantáneas de ejecución de órdenes, movimientos de fondos y alertas de precio.
- **Biometría**: Integración con FaceID/TouchID para acceso rápido y firma de operaciones.
- **Captura de Documentos**: Uso de la cámara del móvil para el flujo de KYC (escaneo de DNI y selfie liveness).
- **Modo Offline/Low-Data**: Caché de saldos y últimas cotizaciones para visualización rápida sin conexión.

## 3. UX para Operaciones Financieras

La UX debe reducir la fricción pero maximizar la seguridad para evitar errores costosos.

### Flujo de Trading (La "Línea de Fuego")
- **Confirmación de Orden**: Modal de confirmación claro que resuma: *Activo, Cantidad, Precio Estimado, Comisión y Monto Total*.
- **Slippage Warning**: Aviso visual si el precio de mercado se mueve significativamente entre la selección y la ejecución.
- **Feedback Inmediato**: Cambio de estado visual de la orden (Pendiente $\rightarrow$ Ejecutada $\rightarrow$ Liquidada) sin recargar la página.

### Onboarding y KYC
- **Progreso Gamificado**: Barra de progreso que indique cuánto falta para completar el perfil y qué niveles de operación se habilitan en cada paso.
- **Validación en Tiempo Real**: Validación de campos mientras el usuario escribe para reducir errores de formulario.

## 4. Seguridad en el Front-End

El front-end es el vector de ataque más expuesto.

- **Content Security Policy (CSP)**: Restricción estricta de dominios desde los cuales se puede cargar scripts o enviar datos.
- **Secure Token Storage**: 
  - No guardar JWT en `localStorage` (vulnerable a XSS). 
  - Uso de `httpOnly` y `Secure` cookies para tokens de sesión.
  - Tokens de acceso en memoria, refresh tokens en cookies seguras.
- **Anti-Clickjacking**: Uso de headers `X-Frame-Options: DENY`.
- **Sanitización de Entradas**: Prevención de XSS mediante el uso de frameworks modernos que escapan el contenido por defecto y validación rigurosa de inputs.
- **Certificate Pinning (Mobile)**: Para evitar ataques de Man-in-the-Middle en la app móvil, asegurando que solo se comunique con el certificado del servidor real.

## 5. Matriz de Funcionalidades por Canal

| Funcionalidad | Web PC | Mobile App | Notas |
|---------------|--------|------------|--------|
| Consulta de Saldos | Full | Full | |
| Gráficos Técnicos | Avanzados | Básicos | Mobile enfocado en tendencia |
| Ejecución de Orden | Completa | Simplificada | Mobile: "One-click buy" |
| Carga de KYC | Archivos | Cámara/Selfie | Mobile es preferido para KYC |
| Gestión de API Keys | Full | No | Operación administrativa en PC |
| Notificaciones | Browser Push | Native Push | |
| Retiros Fiat | Full | Full | Requiere MFA en ambos |
