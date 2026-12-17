# AWS Data Engineering Starter — Experimenta con S3 en local

English | **Español**

Este es tu espacio de trabajo para experimentar con AWS local para ingeniería
de datos. Empiezas con un laboratorio de Amazon S3 en local con Floci, sin
cuenta de AWS, y desde la fase 4 lo aplicas a un caso pequeño: Mercado Andino.

- **Ruta de trabajo:** `/workspaces/student-aws-data-engineering-starter`
- **Contenido de referencia:** privado. TUTOR lo lee y te guía; no necesitas
  clonarlo ni copiarlo.

## Qué trae este repositorio

- `data/incoming/`: 240 archivos CSV originales de 8 tiendas en 30 días.
- `data/resend/`: 10 archivos reenviados para probar deduplicación.
- `data/invalid/`: 5 archivos inválidos para probar rechazos.
- `data/fixtures/`: dataset mínimo de práctica con 3 pedidos únicos y 37,00 PEN,
  más un reenvío, filas inválidas y un archivo con encabezado inválido.
- `README.md` y `README.es.md`: esta guía.

El laboratorio de S3 local, el código del pipeline, el `compose.yaml`, las
pruebas y la configuración los construyes tú durante el proyecto con la guía de
TUTOR y las Developer Docs. La implementación de referencia no se distribuye
aquí.

## Qué vas a aprender

El objetivo principal es experimentar con Amazon S3 en local sin abrir una
cuenta de AWS ni generar cargos de AWS, y entender qué falta validar en la
nube:

1. cómo un cliente de S3 encuentra un bucket y un objeto mediante un endpoint
   local;
2. cómo levantar Floci con Docker Compose y crear un bucket;
3. cómo guardar, listar y recuperar un objeto, incluso después de reiniciar el
   emulador;
4. cómo usar ese laboratorio en un flujo mínimo de datos: CSV en raw,
   validación, Parquet y SQL con DuckDB;
5. qué validar en AWS sobre permisos IAM, persistencia, rendimiento y costos.

## Cómo empezar

1. Abre el proyecto en TUTOR.
2. Lee la primera sección de teoría: AWS local, el emulador y por qué el
   proyecto usa Floci frente a AWS Emulator.
3. Sigue las fases en orden: fundamentos de S3 local, entorno, operaciones con
   objetos, raw, curated, informe y comparación con AWS. El caso Mercado
   Andino empieza en la fase 4.

## Dataset

| Fuente | Ruta | Contenido |
|---|---|---|
| Pedidos originales | `data/incoming/` | 50.000 pedidos en 240 archivos |
| Reenvíos | `data/resend/` | 10 archivos duplicados |
| Inválidos | `data/invalid/` | 5 archivos con errores |
| Fixtures | `data/fixtures/` | 3 pedidos únicos, 37,00 PEN |

Los datos son sintéticos, deterministas y no se editan a mano. La clave de
negocio es `store_id + order_id`. El dataset de 50.000 pedidos es una ampliación
opcional; la práctica guiada usa los fixtures mínimos.

## Después del Starter

Este proyecto gratuito es un primer paso. La continuación de pago está en
preparación: el proyecto avanzado de Data Engineering y el roadmap de Data
Engineering, donde empiezas desde una cuenta real de AWS con permisos y
presupuesto definidos y trabajas con procesamiento incremental, recuperación
de fallos, orquestación, observabilidad y despliegue real en AWS. La
suscripción y los posibles cargos de infraestructura se facturan por separado.
