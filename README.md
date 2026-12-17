# Facturación electrónica para Odoo 19 · Costa Rica

> **Repositorio informativo.** Este proyecto lo desarrollé durante mi pasantía en
> **Tri Tech Robotics** (agosto – diciembre 2026). El código fuente pertenece a la
> empresa y no es público. Aquí describo el proyecto, cómo funciona y cuál fue mi
> trabajo; con gusto lo explico en detalle en una entrevista.

## Resumen

Módulo para **Odoo 19 Enterprise** que permite emitir comprobantes electrónicos
directamente desde Odoo y enviarlos al **Ministerio de Hacienda de Costa Rica**
mediante su API REST (versión 4.4 de comprobantes electrónicos).

Tri Tech Robotics es una empresa intermediaria de soluciones de automatización
robótica para clientes logísticos, que trabaja con Odoo como su sistema principal.

## El problema

En Costa Rica, las empresas deben emitir sus comprobantes de forma electrónica y
enviarlos a Hacienda para su validación. La empresa necesitaba que ese proceso
ocurriera dentro de Odoo, sin depender de [procesos manuales / otra plataforma],
y que el estado de cada comprobante quedara registrado en el propio sistema.

## La solución

El módulo se conecta **directamente con Hacienda**, sin una API intermedia:

1. Genera el comprobante en formato XML según la estructura v4.4.
2. Lo firma digitalmente con el certificado de la empresa.
3. Lo envía a la API de recepción de Hacienda.
4. Consulta de forma periódica (*polling*) el estado del comprobante.
5. Actualiza el comprobante en Odoo como **aceptado** o **rechazado** y guarda la respuesta.

```mermaid
flowchart LR
    A[Factura confirmada en Odoo] --> B[Generación del XML v4.4]
    B --> C[Firma digital con certificado]
    C --> D[Envío a la API de Hacienda]
    D --> E{Consulta periódica del estado}
    E -->|Aceptado| F[Odoo registra el comprobante aceptado]
    E -->|Rechazado| G[Odoo registra el rechazo y el motivo]
    E -->|En proceso| E
```

## Decisiones de diseño

- **Conexión directa con Hacienda.** Se evaluó usar un proveedor externo de
  facturación electrónica (analicé la especificación OpenAPI de uno, con ocho tipos
  de documento), pero se decidió integrar el módulo directamente con la API de
  Hacienda para [tener control total del proceso / no depender de un tercero].
- **Consulta periódica (*polling*).** En lugar de esperar una notificación de
  Hacienda, el módulo consulta el estado cada cierto tiempo, lo que
  [simplifica la configuración / no requiere exponer un servicio público].
- **Sin credenciales en el código.** El certificado y su PIN se configuran desde
  Odoo y nunca forman parte del código del módulo.

## Mi trabajo

- Analicé los requisitos de la factura electrónica y la documentación de Hacienda v4.4.
- Diseñé la arquitectura del módulo y el flujo de envío y consulta de estado.
- Desarrollé el módulo en **Python**, **XML** y el **ORM de Odoo**.
- Probé la integración en el **ambiente de pruebas (sandbox) de Hacienda** con
  certificado de prueba y datos ficticios.
- Diseñé el proceso para publicar los módulos sin afectar el sistema de la empresa:
  primero se prueban en una copia local, luego se guardan en **GitHub** y por último
  se instalan en producción (**Odoo.sh**).

## Tipos de comprobante

- Factura electrónica (FE)
- Tiquete electrónico (TE)
- Nota de crédito (NC)
- Nota de débito (ND)
- Factura de Exportación (FEE)
- Mensaje del receptor (MR)
- Factura de Compra (FC)

## Tecnologías

| Área | Herramientas |
|---|---|
| Lenguajes | Python · XML |
| Plataforma | Odoo 19 Enterprise · Odoo.sh |
| Integración | API REST de Hacienda (comprobantes v4.4) · firma con certificado digital |
| Base de datos | PostgreSQL (vía ORM de Odoo) |
| Control de versiones | Git · GitHub |

## Proceso de desarrollo

| Etapa | Qué se hizo |
|---|---|
| Análisis | Requisitos, normativa v4.4 y documentación de la API de Hacienda |
| Diseño | Arquitectura del módulo y flujo de envío y consulta |
| Desarrollo | Modelos, vistas, generación y firma del XML, conexión con la API |
| Pruebas y despliegue | Pruebas en el ambiente sandbox de Hacienda e instalación en Odoo.sh |

## Capturas

*Tomadas en el ambiente de pruebas, con datos ficticios.*

![Comprobante electrónico en Odoo](<img width="1847" height="701" alt="Captura de pantalla 2026-11-26 114359" src="https://github.com/user-attachments/assets/16c580c3-cf48-4c50-a84a-7b5280371026" />)

<img width="1848" height="1075" alt="imagen" src="https://github.com/user-attachments/assets/81d397bc-ef7c-4cd1-a731-0e85a82f0504" />

![Estado del comprobante en Hacienda](<img width="1848" height="1075" alt="Captura de pantalla 2026-12-17 134600" src="https://github.com/user-attachments/assets/3e0731f4-9dad-4549-a334-60e6b5a158f4" />)

<img width="1847" height="701" alt="Captura de pantalla 2026-11-26 114359" src="https://github.com/user-attachments/assets/a008bc73-227f-40ca-a8c1-44bb0de79c9d" />


## Lo que aprendí

- Integrar un sistema empresarial con una API gubernamental real.
- Manejar procesos asíncronos, donde la respuesta no llega de inmediato.
- Trabajar con un flujo ordenado de desarrollo, pruebas y despliegue a producción.

## Autor

**Christopher Avendaño Quesada**
Egresado de Ingeniería en Sistemas · Universidad Latina de Costa Rica
