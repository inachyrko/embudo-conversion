# Analizador de Embudo de Conversión

Análisis de un embudo de compra online (visita → registro → carrito → compra) con Python estándar, sin librerías externas.

## Problema de negocio

Una tienda online quiere saber en qué paso del proceso de compra se pierden más clientes potenciales. Con esta información puede concentrar sus esfuerzos en mejorar ese paso concreto y aumentar las ventas.

## Datos

El dataset contiene **16 eventos web** de **6 usuarios**, con tres campos: `user_id`, `etapa` y `dispositivo`.

Problemas de calidad encontrados:
- **Texto inconsistente:** la etapa `"Visita"` (usuario U02) aparece con mayúscula.
- **Duplicados:** el usuario U01 registró la etapa `visita` dos veces.

## Metodología

El análisis está organizado en funciones independientes:

1. `normalizar_etapa` y `normalizar_eventos`: estandarizan el texto de las etapas (minúsculas y sin espacios).
2. `deduplicar_eventos`: elimina las acciones repetidas de un mismo usuario en la misma etapa (se eliminó 1 duplicado: de 16 a 15 eventos).
3. `contar_por_etapa`: cuenta los usuarios únicos que llegaron a cada etapa.
4. `calcular_conversiones`: calcula el porcentaje de usuarios que avanza de una etapa a la siguiente y la caída en cada paso.
5. `detectar_mayor_fuga`: identifica el paso (o pasos) con mayor caída de conversión.

## Resultados

| Etapa    | Usuarios únicos |
|----------|-----------------|
| visita   | 6               |
| registro | 4               |
| carrito  | 3               |
| compra   | 2               |

| Paso                | Conversión | Caída  |
|---------------------|------------|--------|
| visita → registro   | 66,7 %     | 33,3 % |
| registro → carrito  | 75,0 %     | 25,0 % |
| carrito → compra    | 66,7 %     | 33,3 % |

**Conversión total** (de visita a compra): 2 de 6 usuarios, es decir, **33,3 %**.

## Hallazgos

- **Hay dos pasos con la mayor caída (33,3 %):** `visita → registro` y `carrito → compra`. Por eso la función devuelve una lista y no un solo paso.
- **Visita → registro:** uno de cada tres visitantes no se registra. Puede indicar que el formulario de registro es largo o poco atractivo.
- **Carrito → compra:** uno de cada tres usuarios abandona el carrito. Puede deberse al proceso de pago, a los gastos de envío o a la falta de métodos de pago.
- **Registro → carrito** es el paso que mejor funciona (75 % de conversión).

**Recomendación:** revisar primero el proceso de pago (`carrito → compra`), porque son usuarios que ya mostraron intención de compra y están más cerca de generar ingresos.

### Limitaciones

El dataset es muy pequeño (6 usuarios), así que los resultados sirven para mostrar el método, pero no para sacar conclusiones definitivas. Con más datos, también se podría comparar el embudo por `dispositivo` (mobile, desktop, tablet).

## Cómo ejecutar

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/inachyrko/embudo-conversion.git
   ```
2. Abrir `embudo_conversion.ipynb` en VS Code o Jupyter.
3. Ejecutar todas las celdas (**Run All**).

## Tecnologías

- Python estándar (listas, diccionarios, conjuntos, bucles y funciones)
- Jupyter Notebook
- Git y GitHub