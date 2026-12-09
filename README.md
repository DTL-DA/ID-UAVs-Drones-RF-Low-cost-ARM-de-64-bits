# Verificación de la Tabla III — Identificación de UAVs/Drones por RF con bajo costo computacional para procesadores ARM de 64 bits

Trabajo de grado de la Maestría en Analítica de Datos (profundización), Universidad del Norte.
Autor: Donnys Torres Lozano. Asesora: Margarita Rosa Gamarra.

## Qué es este repositorio

Este **no** es el repositorio del proyecto. Es un paquete de verificación, pensado para que el jurado pueda reproducir por sí mismo la Tabla III del artículo (exactitud, precisión, recall, F1 macro y AUC de los 10 clasificadores comparados) sin tener que explorar todo el código fuente.

El código, los datos de los reportes, las pruebas y el historial completo de desarrollo están en el repositorio del proyecto:

**[DTL-DA/drffr2-green](https://github.com/DTL-DA/drffr2-green)**, etiqueta [`articulo-final`](https://github.com/DTL-DA/drffr2-green/releases/tag/articulo-final) (versión entregada y auditada del artículo).

## Qué permite verificar
  
La Tabla III compara 10 clasificadores bajo el mismo protocolo (validación anidada por dron, 20 unidades físicas de 3 modelos DJI):

- **7 clasificadores clásicos** sobre 14 rasgos escalares extraídos de la señal.
- **Clasificador de clase mayoritaria** (línea base de desbalance).
- **Referencia**: réplica de Swinney y Woods (2022), VGG16 + kNN sobre el espectrograma.
- **Propuesto**: MobileNetV3-Small congelada sobre el espectrograma (calculado con NumPy) + regresión logística.

Resultado publicado: el modelo propuesto llega a 98,2 % de exactitud por captura, frente a 94,7 % de la referencia y 79,6 % del mejor clasificador clásico (Random Forest).

## Cómo reproducir la Tabla III

1. **Clonar el repositorio del proyecto en la versión entregada:**
