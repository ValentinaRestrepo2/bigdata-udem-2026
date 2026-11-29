# Informe · Taller 2 · Propin AI

**Equipo:** Valentina Restrepo Arboleda (anfitriona) y Andrés Fernando Molina Orozco · **Datos:** viajes FHVHV de NYC, enero de 2024 · **Entorno de evidencia:** dev, cuenta de la anfitriona

## 1. Consideraciones

### 1.1 Origen de la pregunta e hipótesis

En el Taller 1 el equipo trabajó el caso A, competencia entre plataformas, cuya pregunta guía era: ¿hay concentración en el mercado de viajes por zona y cómo evoluciona? Para el Taller 2, el equipo partió de esa pregunta y planteó una nueva que une la concentración del mercado con el efecto de la lluvia sobre la propina. La pregunta y la hipótesis, tal como quedaron en el contrato, son:

> **Pregunta:** En enero de 2024, ¿el aumento de la propina en los días con lluvia, en los viajes de Uber o de Lyft, es mayor en las zonas de NYC donde esa plataforma concentra más del 70 % de los viajes que en las zonas donde ninguna de las dos supera ese umbral?

> **Hipótesis:** En los viajes de cada plataforma, la propina como porcentaje de la tarifa sube los días con lluvia en los dos grupos de zonas, pero sube más en las zonas que esa plataforma domina. La hipótesis es falsa si el aumento en las zonas dominadas no supera al de las no dominadas en al menos 0,5 puntos porcentuales, o si la propina no sube con la lluvia.

La respuesta se presenta en la sección 2.

### 1.2 Meses procesados y prueba de duplicados con febrero de 2024

Se procesaron dos meses. Enero de 2024 completo (19 663 930 viajes en bronze) es el origen de la respuesta y de la conciliación. Febrero de 2024 con `limite = 1000` se usó solo para la prueba de duplicados, con dos corridas (la segunda con `reprocesar`).

La prueba se hizo en febrero por dos razones:

- **Límite de Athena:** `COUNT(DISTINCT _hash_fila)` sobre el mes completo no se ejecutó en Athena. El valor de 1,26 GB es un cálculo (una huella SHA-256 de 64 caracteres por cada una de las 19,65 millones de filas) y no una lectura del motor.
- **No alterar enero:** reprocesar enero para crear duplicados habría mezclado la prueba con los datos de los que sale la respuesta.

El mecanismo que se prueba (`agregar_metadatos` y `deduplicar`) es el mismo para cualquier mes y cualquier tamaño de muestra. El cambio está anotado en la sección 9 del contrato, y los resultados en el bloque A4 de `conciliacion.sql` y en la sección 5 de este informe.

### 1.3 Limitación en la medición de costos

El costo de AWS se tomó de la consola de Glue (duración de cada job) y del historial de uso del crédito en Billing and Cost Management, en la cuenta de la anfitriona. El historial está en estado *Estimated*. Agrupa todo el consumo de noviembre de 2026 (clases, pruebas y corridas del taller), no solo la corrida de evidencia. La cuenta tiene un crédito promocional de AWS, por lo que el total facturado aparece en 0,00 USD. Las cifras se presentan en la sección 4.

## 2. Hallazgos

**Definiciones:**
- **Zona dominada:** zona de recogida donde una sola plataforma (Uber o Lyft) hace más del 70 % de los viajes de enero de 2024.
- **Zona sin dueño:** zona donde ninguna de las dos plataformas supera el 70 % de los viajes. Es el grupo de comparación («no dominadas» en el contrato).
- En los dos casos solo se evalúan zonas con 1 000 o más viajes en el mes.

**Respuesta: no.** La hipótesis exigía una diferencia de al menos 0,5 puntos porcentuales a favor de las zonas dominadas, y ninguna empresa la alcanza. Además, la segunda condición de falsedad del contrato (la propina no sube con la lluvia) se cumple para Lyft en sus zonas dominadas, donde la propina baja con la lluvia.

| Empresa | Aumento con lluvia en sus zonas dominadas | Aumento con lluvia en zonas sin dueño | Diferencia | Hipótesis |
|---|---|---|---|---|
| Uber | +0,207 pp (4,076 % → 4,282 %) | +0,106 pp (4,166 % → 4,272 %) | **+0,101 pp** | No se sostiene |
| Lyft | −0,336 pp (1,576 % → 1,240 %) | +0,150 pp (5,301 % → 5,451 %) | **−0,486 pp** | No se sostiene |

*Porcentaje de propina = suma de propinas / suma de tarifas base. Zonas con 1 000 o más viajes en el mes. Fuente: `respuesta.sql` (R1 y R2) sobre `BIGDATA.DEV.PROPIN_AI_PROPINA_LLUVIA_ZONA` (evidencias 05 y 06). Las diferencias se calculan con valores sin redondear, por eso pueden diferir en 0,001 de la resta de los valores mostrados.*

**Viajes y días por grupo:**
- Uber en zonas dominadas: 7 512 073 viajes con lluvia y 5 150 048 secos.
- Lyft en zonas dominadas: 1 587 viajes con lluvia y 1 083 secos (2 670 en total).
- Zonas sin dueño de Lyft: 474 376 viajes con lluvia y 338 722 secos (813 098 en total).
- El mes tuvo 18 días con lluvia y 13 secos.

**Conclusiones:**
- **Uber:** cuando llueve, la propina sube apenas una décima de punto más en las zonas que domina que en las zonas sin dueño. Es una diferencia demasiado pequeña para justificar campañas distintas por zona.
- **Lyft:** el resultado no es concluyente. Con 2 670 viajes en las zonas dominadas, el porcentaje puede moverse por azar.
- **Alcance:** es un solo mes. Los resultados muestran una tendencia, no una regla.
- **Para el negocio (operaciones y mercadeo):** los datos no dan razones para diferenciar incentivos de días de lluvia según la concentración de la zona. Si se quiere actuar por lluvia, conviene hacerlo de forma uniforme y revisarlo con más meses.

## 3. Conciliación entre capas

El detalle, con consultas, resultados e interpretación, está en `conciliacion.sql`.

| Cruce | Cifras | Resultado |
|---|---|---|
| Bronze → silver | 19 663 930 en bronze − 13 907 descartes = 19 650 023 en silver | ✅ (A1, A2) |
| Silver → gold del equipo | 19 650 023 filas de silver = `SUM(VIAJES)` de gold | ✅ (A2, B1) |
| Gold → Snowflake | Gold escribió 15 909 filas y Snowflake cargó 15 909 filas | ✅ (B2) |

El grano de la tabla de gold es una fila por fecha, zona y empresa. `DIA_LLUVIA` y `BOROUGH` no agregan filas.

## 4. Costo

Todas las cifras son de la cuenta de la anfitriona. Glue cobra USD 0,44 por DPU-hora; cada corrida con `glue_small` usa 2 workers G.1X (2 DPU, Glue 5.0).

### 4.1 AWS Glue por corrida

| Corrida | Job | Duración | DPU-horas | Costo |
|---|---|---|---|---|
| **Enero completo** (`limite = todos`, 19,66 M viajes) | bronze | 4 min 2 s | 0,134 | USD 0,059 |
| | silver | 4 min 33 s | 0,152 | USD 0,067 |
| | gold | 1 min 45 s | 0,058 | USD 0,026 |
| | **Total** | **10 min 20 s** | **0,344** | **USD 0,152** |
| **Febrero, 1.ª corrida** (`limite = 1000`) | bronze · silver · gold | 1 min 35 s · 1 min 36 s · 1 min 20 s = **4 min 31 s** | 0,151 | **USD 0,066** |
| **Febrero, 2.ª corrida** (`limite = 1000`, `reprocesar`) | bronze · silver · gold | 1 min 56 s · 1 min 44 s · 1 min 25 s = **5 min 5 s** | 0,169 | **USD 0,075** |

*Duraciones tomadas de la consola de Glue (job `bigdata-small`, evidencia 16). DPU-horas = 2 DPU × duración; costo = DPU-horas × USD 0,44. El DAG de enero completo duró 12 min 11 s en Airflow: la diferencia con los 10 min 20 s de Glue es la espera entre tareas y la carga a Snowflake, que no usa Glue.*

*La evidencia de la primera corrida de febrero (sin `reprocesar`) está en la captura 14 de la configuración de Airflow, que muestra la segunda corrida con `reprocesar: true`. Las duraciones de la primera corrida se toman de la consola de Glue (evidencia 16).*

### 4.2 Snowflake

| Warehouse | Periodo | Créditos |
|---|---|---|
| `BIGDATA_WH` (X-Small) | 26 al 28 de noviembre de 2026 | **0,6538** |

*Consulta `WAREHOUSE_METERING_HISTORY` con el rol `ACCOUNTADMIN` (evidencia 15). Un warehouse X-Small consume 1 crédito por hora encendido, así que 0,6538 créditos equivalen a unos 39 minutos de cómputo: la carga del pipeline, la conciliación, la respuesta y las pruebas.*

### 4.3 Consumo de AWS en noviembre de 2026, por servicio (estimado)

| Servicio | Costo estimado |
|---|---|
| Amazon SageMaker (Code Editor) | USD 4,14 |
| AWS Glue | USD 0,36 |
| AWS Secrets Manager | USD 0,31 |
| Amazon S3 | USD 0,11 |
| Amazon Athena | USD 0,01 |
| **Total** | **USD 4,93** |

*Historial de uso del crédito promocional (evidencia 17), en estado *Estimated*. Incluye todo el mes (clases, pruebas y taller), no solo la corrida de evidencia. El crédito cubre todo el consumo, por eso el total facturado es 0,00 USD.*

### 4.4 Comparación de configuración y conclusiones

- **Volúmenes con `glue_small`:** un job con 1 000 viajes tarda entre 1 min 20 s y 1 min 56 s, y con el mes completo (19,66 M viajes) entre 1 min 45 s y 4 min 33 s.
- **`glue_medium`:** no se ejecutó en este taller. La comparación de configuraciones es una estimación basada en esos tiempos, no una medición del equipo.
- **Procesar un mes completo cuesta unos USD 0,15 en Glue**, y el job más largo (silver, 4 min 33 s) queda lejos del tiempo límite de 10 minutos de `glue_small`.
- **El mayor gasto no es el procesamiento, sino el Code Editor encendido:** SageMaker representa el 84 % del consumo estimado del mes (USD 4,14 de 4,93), frente al 7 % de Glue.

**Configuración elegida para correr cada mes:** `glue_small`, porque procesa un mes completo en unos 10 minutos de Glue por USD 0,15, sin acercarse al tiempo límite.

## 5. Calidad de datos y control de duplicados

**1. Qué hace `deduplicar` y por qué en ese orden.** `agregar_metadatos` (bronze) calcula `_hash_fila`, un SHA-256 de las columnas originales de cada fila. `deduplicar` (silver) deja una fila por `_hash_fila`. La casa la aplica a las tres tablas de silver (viajes, clima y zonas) después de limpiarlas, porque silver lee todos los lotes de bronze del mes. Si clima o zonas quedaran repetidas, el cruce de `enriquecer` en el paso gold multiplicaría cada viaje.

**Advertencia sobre la huella:** FHVHV no tiene identificador de viaje, así que el criterio «mismo hash = duplicado» no distingue un reproceso de dos viajes legítimos idénticos.

**2. Deduplicación en enero.** En enero, `deduplicar` eliminó 0 filas: silver (19 650 023) es igual a los viajes válidos de bronze (A1, A2). Por eso la cifra de enero no depende de la deduplicación.

**3. Evidencia antes y después (Athena, febrero de 2024, `limite = 1000`).**

| Consulta | Resultado | Lectura |
|---|---|---|
| A4a · bronze (antes) | 2 000 filas · 1 000 huellas · 2 lotes | Cada viaje entró dos veces |
| A4b · silver (después) | 1 000 filas · 1 000 huellas | `deduplicar` eliminó las 1 000 copias |
| A4c · gold frente a silver | 1 000 viajes = 1 000 filas (tabla de la casa) | Gold cuenta cada viaje una sola vez |

**4. Reprocesar un mes.** Al reprocesar febrero, bronze creó un lote nuevo (de 1 a 2 lotes), pero silver y gold no crecieron: siguieron en 1 000 filas y 1 000 viajes. Sin deduplicar, las tres tablas de silver quedarían duplicadas y el cruce de `enriquecer` multiplicaría cada viaje 2 × 2 × 2: silver tendría 2 000 filas y gold sumaría 8 000 viajes.

**5. Advertencia de gold.** Gold agrupa, así que con duplicados tiene el mismo número de filas: lo que se infla es la columna `viajes`. Por eso se compara la suma de `viajes`, no el número de filas.

**6. Reglas de calidad del pipeline y lo que detectaron en enero.**

| Regla | Dónde | Qué detectó |
|---|---|---|
| Distancia entre 0 y 100 millas | `limpiar_viajes` | 4 946 viajes descartados |
| Tarifa base mayor a 0 | `limpiar_viajes` | 7 331 descartados |
| Duración entre 1 y 180 minutos | `limpiar_viajes` | 1 630 descartados |
| Recogida y zona de recogida no nulas | `limpiar_viajes` | 0: el dato venía completo |
| Recogida dentro del mes | `limpiar_viajes` | 0 |
| Tablas de referencia con un solo lote | silver | clima 31 días y zonas 265, sin repeticiones (A3) |

**Limitación conocida:** silver convierte la propina nula en 0, así que no se distingue «sin propina» de «dato faltante». Esto no cambia la suma de propinas, que es la que usa la respuesta.