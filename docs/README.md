# Wallet App - Plan de Análisis

## Visión General

Aplicación de billetera digital que permite a los usuarios gestionar sus finanzas personales, operar con instrumentos tradicionales (acciones, bonos, ETFs, etc.) y realizar transacciones con criptomonedas.

## Objetivos Principales

1. **Billetera Digital**: Gestión de saldos, transferencias, pagos y movimientos.
2. **Trading de Instrumentos Tradicionales**: Compra/venta de acciones, bonos, ETFs y otros activos financieros.
3. **Trading de Criptoactivos**: Compra/venta, custody y transferencia de criptomonedas.
4. **Provider Agnostic**: Arquitectura que permita cambiar proveedores de servicios (cotización, ejecución, custody, KYC, etc.) sin impacto en la lógica de negocio.

## Documentos del Análisis

- [Requisitos](requisitos.md): Requisitos funcionales y no funcionales del sistema.
- [Arquitectura](arquitectura.md): Diseño de arquitectura, patrones y componentes.
- [Modelo de Dominio](domain.md): Entidades, agregados y bounded contexts.
- [Integraciones](integraciones.md): Estrategia de integración con proveedores externos.
- [Casos de Uso](casos_de_uso.md): Flujos principales del sistema.
- [Seguridad](seguridad.md): Consideraciones de seguridad y compliance.
- [API y Contratos](api.md): Diseño de API externa e interna.
- [Roadmap](roadmap.md): Plan de implementación por fases.

## Principios Arquitectónicos Clave

- **Modularidad**: Cada proveedor externo debe ser un módulo independiente.
- **Inversión de Dependencias**: La lógica de negocio define interfaces; los proveedores las implementan.
- **Configurabilidad**: Cambio de proveedor mediante configuración, sin código.
- **Observabilidad**: Logging, métricas y trazabilidad en todas las operaciones.
- **Seguridad**: Defense in depth, encriptación en tránsito y en reposo, MFA.

## Stakeholders Identificados

- Usuarios finales (retail / pro)
- Equipo de Producto
- Equipo de Compliance / Legal
- Equipo de Seguridad
- Operaciones / Soporte
