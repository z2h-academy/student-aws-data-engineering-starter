# AWS Data Engineering Starter — Espacio de trabajo del estudiante

English | **Español**

Este es tu espacio de trabajo para construir tu primer Data Lake local con AWS
emulado: Mercado Andino.

- **Ruta de trabajo:** `/workspaces/student-aws-data-engineering-starter`
- **Contenido de referencia:** privado. TUTOR lo lee y te guía; no necesitas
  clonarlo ni copiarlo.

## Qué trae este repositorio

- `data/incoming/`: 240 archivos CSV originales de 8 tiendas en 30 días.
- `data/resend/`: 10 archivos reenviados para probar deduplicación.
- `data/invalid/`: 5 archivos inválidos para probar rechazos.
- `data/fixtures/`: dataset mínimo de 3 pedidos únicos y 37,00 PEN.
- `README.md` y `README.es.md`: esta guía.

El código del pipeline, el `compose.yaml`, las pruebas y la configuración los
construyes tú durante el proyecto con la guía de TUTOR y las Developer Docs.
La implementación de referencia no se distribuye aquí.

## Cómo empezar

1. Abre el proyecto en TUTOR.
2. Revisa la primera sección de teoría y el caso Mercado Andino.
3. Sigue las fases en orden: entorno local, exploración de datos, raw, curated,
   informe y verificación.

## Dataset

| Fuente | Ruta | Contenido |
|---|---|---|
| Pedidos originales | `data/incoming/` | 50.000 pedidos en 240 archivos |
| Reenvíos | `data/resend/` | 10 archivos duplicados |
| Inválidos | `data/invalid/` | 5 archivos con errores |
| Fixtures | `data/fixtures/` | 3 pedidos únicos, 37,00 PEN |

Los datos son sintéticos, deterministas y no se editan a mano. La clave de
negocio es `store_id + order_id`.

## Después del Starter

Este proyecto gratuito es un primer paso. La continuación de pago es el
proyecto avanzado de Data Engineering y el roadmap de Data Engineering, donde
trabajas con procesamiento incremental, recuperación de fallos, orquestación,
observabilidad y despliegue real en AWS.
