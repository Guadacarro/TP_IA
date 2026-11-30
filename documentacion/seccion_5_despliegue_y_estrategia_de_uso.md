# Sección 5 – Despliegue y estrategia de uso

**Producto:** Orvia · Alertas de demora (TFI Analítica de Negocios Avanzada, UCEMA 2026)
**Modelo:** XGBoost con 38 variables, score calibrado con regresión isotónica (`tp.ipynb`, 6.11.1)
**Insumos de esta sección:** `tp.ipynb` (6.11 a 6.13 y conclusión), `simulacion_impacto.ipynb` (7 a 9), `dashboard_datos.ipynb`, el dashboard (`dashboard/`), el Data Product Canvas y los materiales de la cátedra: *Data Governance, Privacidad, Ética y Regulaciones* (T11) y *Validación Experimental y Métricas Estratégicas* (Tema 8).

> **Sobre los datos sintéticos.** Pasajeros, conexiones, costos de las acciones y su efectividad son **datos sintéticos** generados en `simulacion_impacto.ipynb` con supuestos documentados. Todos los montos de esta sección son **estimaciones del impacto posible, no resultados observados**.

---

## 5.1 Cómo será utilizado el modelo en la práctica

### Quiénes lo usan

| Actor (canvas) | Área | Para qué lo usa |
|---|---|---|
| **Usuarios** | **Operaciones** (control operacional del día a día) | Revisar todos los días las alertas de los vuelos de los próximos 5 días, decidir la acción y registrarla. |
| **Usuarios** | **Planeamiento** | Anticipar dónde y cuándo se concentra el riesgo para dimensionar personal, tripulación de reserva y planes de contingencia. |
| **Consumidores** | **Finanzas** | Seguir el costo esperado de las demoras y el ahorro (esperado y real) de las acciones. |
| **Consumidores** | **Comercial / atención al cliente** | Avisar con anticipación a los pasajeros de los vuelos alertados y cuidar la fidelidad de los clientes. |

### Flujo de uso diario

1. **Cada mañana** el sistema estima el riesgo de demora de los vuelos programados para los **próximos 5 días** (el horizonte del modelo). Las variables que dependen del resultado de otros vuelos usan datos de hasta 6 días antes de cada vuelo (D−6).
2. **Operaciones abre el dashboard** y filtra por aerolínea, ciudad de origen o día.
   - En la página **General** ve el panorama: KPIs con su variación frente a los 5 días previos, vuelos por nivel de riesgo, alertas por día y por hora, y la tabla de vuelos.
   - En la página **Semáforo de riesgo** ve las alertas ordenadas por prioridad, los aeropuertos y las aerolíneas donde se concentra el riesgo, y el avance de la revisión.
3. **Para cada alerta** ve:
   - el **score de riesgo** (0 a 100), para priorizar;
   - la **probabilidad de demora** calibrada, que se lee como probabilidad real;
   - las **3 razones** principales según SHAP, con un panel de detalle (clima previsto, historial de la aerolínea y de los aeropuertos);
   - la **acción sugerida** con su costo y el **ahorro neto esperado**.
4. **La persona de operaciones decide**: aplica la acción sugerida, la aplica en parte, toma otra o no hace nada. **Registra la decisión y el motivo** en la página **Decisiones**. Después del vuelo se carga el **ahorro real**, para compararlo con el esperado.

### Acciones según el nivel de riesgo

| Nivel (score) | Probabilidad real de demora* | Acción sugerida | Costo de la acción |
|---|---|---|---|
| Sin riesgo detectado (< 40) | 10% | Seguimiento habitual | — |
| Riesgo medio (40 a 59) | 21% | Aviso anticipado a los pasajeros | USD 0,10 por pasajero |
| Riesgo alto (60 a 79) | 37% | Aviso + monitoreo prioritario de operaciones | USD 0,10 por pasajero (el monitoreo no tiene costo directo) |
| Riesgo crítico (≥ 80) | 61% | Aviso + **reasignación de tripulación y recursos** | USD 0,10 por pasajero + USD 1.500 por vuelo |

\* Tasa de retraso de cada nivel en validación. La probabilidad calibrada de cada vuelo va de 5% a 70%.

- **La reubicación preventiva no se incluye en ningún nivel.** Según la simulación (sección 8) no se paga sola, porque reubica a todos los pasajeros con conexión y la mayoría no la habría perdido.
- **Reprogramar un vuelo o reasignar pasajeros ante una cancelación** son acciones del canvas que el sistema no sugiere de forma automática. Quedan a criterio de operaciones, que las puede registrar como "otra acción".

### Qué permite anticipar

- **Costos.** Para cada vuelo, el dashboard estima el **costo esperado de la demora**: probabilidad del nivel × costo medio de una demora, con tres rubros:
  - costo operativo (USD 100,76 por minuto);
  - **compensaciones**, solo en demoras controlables, según los compromisos de cada aerolínea vigentes en 2024-2025;
  - reubicación de los pasajeros que pierden la conexión.

  **Aclaración:** la compensación se estima **por vuelo**, a partir de un promedio por pasajero, y no para cada cliente en particular. El sistema no decide cuánto se le paga a cada pasajero.
- **Fidelidad del cliente.** El **ingreso futuro en riesgo** estima el valor de los pasajes futuros que se pierden si el pasajero deja de volar con la aerolínea después de una demora. El **ingreso futuro protegido** es la parte que se conserva gracias al aviso anticipado. Es un indicador aparte y **no se suma al ahorro**.
- **Personal y contingencias.** Con las alertas por día, por hora y por aeropuerto, planeamiento puede:
  - tener más personal y tripulación de reserva en los turnos y aeropuertos de mayor riesgo;
  - preparar planes de contingencia para los vuelos de riesgo crítico;
  - priorizar los pasajeros con conexión. El dashboard muestra cuántos hay en los vuelos de riesgo crítico y alto.
- **Impacto estimado.** Con la política elegida, el ahorro neto en test es de **USD 9,54 por vuelo programado** (`simulacion_impacto.ipynb`, 8). En la ventana de demo (22 al 26/12/2022, la tormenta invernal) el ahorro esperado es de **USD 36.276** para 395 vuelos.

### Supervisión humana (*human in the loop*)

El sistema **sugiere, no decide**. Las acciones sugeridas salen de comparar políticas con datos de validación y supuestos de costo. **No garantizan ser la mejor decisión en cada caso**: el modelo no conoce la disponibilidad real de tripulación, las restricciones de slots ni el contexto del día. Por eso:

- **La decisión final la toma siempre una persona de operaciones**, y queda registrada con su motivo.
- El sistema **no ejecuta ninguna acción automática**: no avisa a los pasajeros, no reasigna recursos ni cancela vuelos por su cuenta.
- El registro de decisiones mide la **adopción** (qué porcentaje de las alertas termina en una acción) y, en el futuro, sirve para **retroalimentar el modelo** (ver 5.4 y 5.7).

### Qué no debe hacerse con el modelo

- Usar la estimación de compensaciones para **negar o reducir** compensaciones a las que el pasajero tenga derecho.
- Tomar el score como una probabilidad. **El score ordena los vuelos; la probabilidad es el score calibrado.**
- Aplicar acciones sobre pasajeros individuales de forma automática.

---

## 5.2 Formato de entrega y consumo

### MVP actual: dashboard web

- **Qué es.** Una página web **estática y autocontenida** (`dashboard/index.html`, unos 550 KB). No usa librerías ni servicios externos: los gráficos son SVG propios y funciona sin internet.
- **Cómo se genera (batch).** `dashboard_datos.ipynb` une las predicciones de `tp.ipynb` con los datos sintéticos de la simulación, calcula los indicadores e **inserta los datos** en `dashboard/plantilla.html`.
- **Dónde se publica.** En **Vercel**, a partir del repositorio público de GitHub (`Guadacarro/TP_IA`, carpeta `dashboard`). Cada push a `main` lo vuelve a publicar.
- **Ventana de demo.** El "hoy" está fijo en el **21/12/2022** y se muestran los vuelos de test de los 5 días siguientes.

> **Aclaración: es un *dashboard*, no un sistema conectado en vivo.** Hoy los datos quedan fijos al generar la página: no hay una API ni una base de datos detrás. El registro de decisiones se guarda en el **navegador** de quien lo carga (`localStorage`): no se comparte entre usuarios y se pierde si se borran los datos del navegador. En producción iría a una base de datos (ver abajo).

### Formato propuesto para producción

| Componente | Formato | Detalle |
|---|---|---|
| **Pipeline de predicción** | Proceso **batch diario**, programado con un orquestador | Toma los vuelos programados, el **pronóstico** del clima y el historial de demoras. Arma la ABT con las mismas funciones verificadas en `tp.ipynb` (`preparar_vuelos`, `construir_abt`), aplica el modelo, la calibración y SHAP, y guarda las predicciones. |
| **Almacenamiento** | Base de datos interna | Tablas de predicciones (con la versión del modelo y la fecha de cálculo), de decisiones de operaciones (con usuario, fecha y hora, acción y motivo) y de resultados reales. |
| **Servicio** | **API REST interna** | Por ejemplo, `GET /alertas?fecha=...&aeropuerto=...` y `POST /decisiones`. La consumen el dashboard y otros sistemas. |
| **Visualización** | **Dashboard web** (el actual) | Con autenticación corporativa y permisos por rol (ver 5.5). |
| **Integraciones (embebido)** | Alertas y exportaciones | Aviso al supervisor de turno cuando un vuelo de riesgo crítico que sale mañana sigue sin revisar. Envío de la lista de vuelos alertados al sistema de comunicación con pasajeros de comercial, que hace el aviso después de que operaciones lo confirma. |

**Por qué batch diario y no en tiempo real.** El modelo predice con 5 días de anticipación y sus variables históricas usan datos hasta D−6, así que las predicciones no cambian dentro del mismo día. Lo único que podría justificar una actualización durante el día es el pronóstico del clima (ver 5.7).

---

## 5.3 Frecuencia y condiciones de actualización o reentrenamiento

Hay que distinguir tres cosas que se actualizan con distinta frecuencia: las **predicciones**, los **parámetros de negocio** y el **modelo**.

### 1. Predicciones: todos los días

- **Todos los días**, antes del inicio del turno, se recalculan las predicciones para D+1 a D+5.
- El historial de las tasas (aerolínea, aeropuerto, ruta, recientes de 7 días) se actualiza con los vuelos que ya tienen resultado.
- No se reentrena nada: se aplica el modelo vigente.

### 2. Parámetros de negocio: cuando cambian, con versión

Los costos (costo por minuto, compensaciones de cada aerolínea, costo de las acciones) y las acciones sugeridas por nivel son **parámetros**, no parte del modelo. Por eso:

- se guardan en una **tabla de parámetros versionada**, con fuente, vigencia y responsable;
- se revisan **cada trimestre** o **cuando cambia una política**. Por ejemplo, el voucher de Southwest rige desde abril de 2024, y la propuesta del DOT de 2024 se retiró en noviembre de 2025;
- un cambio de parámetros **no requiere reentrenar**. Se vuelven a calcular los costos esperados por nivel (`simulacion_impacto.ipynb`, 8.1) y, si el cambio es grande, se repite la comparación de políticas (sección 8) con validación;
- **los aprueba Finanzas** (ver 5.5).

> **Sobre RAG.** RAG (*retrieval-augmented generation*) es una técnica para **modelos de lenguaje** (LLM): el modelo busca fragmentos de documentos y los usa para redactar una respuesta. **No sirve para actualizar este modelo**, que es un XGBoost sobre datos tabulares. Las nuevas políticas de compensación se incorporan como **parámetros** de la tabla anterior.
>
> Un asistente con RAG podría ser una **evolución futura** para que operaciones consulte las políticas vigentes de cada aerolínea (ver 5.7). Sería otro producto, con su propia gobernanza: permisos de lectura, versiones de las políticas y protección contra la inyección de instrucciones, como se vio en T11 con el asistente de reintegros.

### 3. Modelo: una vez por año y ante eventos

| Tipo | Cuándo | Qué se hace |
|---|---|---|
| **Programado** | **Una vez por año**, antes de la temporada alta (por ejemplo, en abril, antes del verano del hemisferio norte) | Reentrenar con los últimos años disponibles. Recalcular la calibración y los cortes del semáforo con validación. Repetir la comparación de políticas. |
| **Por evento** | Cuando el monitoreo (5.4) supera un umbral de reentrenamiento | Investigar la causa y, si es *data drift* o *concept drift* persistente, reentrenar antes de la fecha programada. |
| **Recalibración** | **Cada trimestre**, o cuando el desvío de calibración supera el umbral | Volver a ajustar solo la regresión isotónica con los vuelos recientes que ya tienen resultado. No cambia el orden de los vuelos ni el semáforo, así que es una intervención liviana. |

**Proceso de reentrenamiento:**
1. Usar el mismo pipeline verificado (`preparar_vuelos`, `construir_abt`) y las mismas reglas de leakage: las tasas se calculan solo con vuelos pasados, hasta D−6.
2. Evaluar con una validación **fuera de la ventana** sobre los meses más recientes, como se hizo con 2023 en `tp.ipynb` (6.13).
3. Comparar el modelo nuevo (*challenger*) contra el vigente (*champion*) en el mismo período. Se reemplaza solo si mejora el recall o el ROC-AUC sin empeorar la calibración.
4. Aprobación del responsable del modelo, con operaciones y finanzas (ver 5.5). Se publica con un número de versión nuevo.

---

## 5.4 Plan de monitoreo del desempeño en producción

### Por qué no usar *accuracy*

Solo se demora el 21% de los vuelos. Un modelo que dijera siempre "no se demora" tendría un *accuracy* cercano al 79% sin detectar ninguna demora. En `tp.ipynb` (6.3), la regresión logística sin balanceo tenía un *accuracy* del 79,6% con un recall de apenas 0,079. Por eso se monitorean el **recall** (el KPI prioritario del canvas), la **precision**, el **ROC-AUC**, el **KS** y la **calibración**.

### Qué se monitorea

| Dimensión | Métrica | Cuándo se puede medir | Frecuencia | Referencia actual | Umbral propuesto* | Acción |
|---|---|---|---|---|---|---|
| **Calidad de los datos de entrada** | Vuelos programados recibidos, nulos, rangos válidos, pronóstico del clima disponible para todos los aeropuertos | Al correr el pipeline | Diaria | 0 nulos en la ABT | Cualquier falla | No publicar las predicciones del día; mostrar el último cálculo marcado como desactualizado; avisar al data steward. |
| ***Data drift*** | **PSI del score** | Apenas se predice, sin esperar resultados | Semanal, con reporte mensual | 0,005 en 2023 contra 2022 (6.13.5) | > 0,10 vigilar; > 0,25 investigar | Revisar qué cambió; evaluar reentrenar. |
| ***Data drift*** | **PSI de las 38 features** (o test de KS) | Apenas se predice | Mensual | Estables, salvo las tasas acumuladas de origen y destino (0,29 y 0,30, por cómo se calculan) | > 0,25 en una feature importante | Investigar la causa: ¿cambió el negocio o el cálculo? |
| **Desempeño** | **Recall** (alerta desde riesgo medio) | Cuando se conoce el resultado de los vuelos (días después) | Mensual | 0,783 en test; 0,797 en 2023 | < 0,75 dos meses seguidos | Reentrenar por evento. |
| **Desempeño** | **ROC-AUC y KS** | Ídem | Mensual | 0,710 y 0,304 en test; 0,695 en 2023 | ROC-AUC < 0,67 dos meses seguidos | Reentrenar por evento. |
| **Desempeño** | **Tasa de retraso del nivel de riesgo crítico** (precision del rojo) | Ídem | Mensual | 61% en validación, 64% en test, 56% en 2023 | **< 50%** dos meses seguidos (el equilibrio es 46%, ver abajo) | Revisar el corte de 80 o la acción de reasignación. |
| **Calibración** | Probabilidad calibrada media contra tasa real; Brier | Ídem | Mensual | 0,205 contra 0,207; Brier 0,147 | Desvío > 3 puntos porcentuales | Recalibrar. |
| **Equidad** | Recall, falsas alarmas y calibración por tipo de aerolínea, aerolínea y aeropuerto | Ídem | Trimestral | Ver 5.6 | Cambios fuertes entre trimestres | Revisar en el comité (5.5). |
| **Negocio y adopción** | % de alertas revisadas; % de decisiones con la acción aplicada; ahorro real contra esperado | Con el registro de decisiones | Semanal | Sin datos reales todavía | Adopción < 50% | Entender por qué no se usan las alertas (¿falsas alarmas? ¿acciones poco realistas?). |
| **KPIs estratégicos del canvas** | Costo de compensaciones por vuelo demorado; costo de reubicación por conexión perdida; costo operativo por vuelo demorado; NPS | Con los datos reales de costos y encuestas | Mensual (NPS: trimestral) | Estimados con datos sintéticos en la simulación (sección 6) | Tendencia | Validar el valor del producto (ver la prueba A/B). |
| **Operación técnica** | El pipeline terminó a tiempo; disponibilidad del dashboard y de la API | Siempre | Diaria | — | Cualquier falla | Avisar al custodio técnico. |

\* **Los umbrales son una propuesta** que parte de los valores observados en el proyecto. Se tienen que **acordar con operaciones** antes de entrar en producción.

**Por qué el umbral del rojo es 50%.** La reasignación cuesta USD 1.500 por vuelo. Con los costos por nivel de validación, cada vuelo rojo que efectivamente se demora ahorra en promedio unos USD 3.258 si se aplica la reasignación (con la efectividad base del 30%). Por lo tanto, la acción se paga sola cuando se demora más del **46%** de los vuelos rojos (`simulacion_impacto.ipynb`, 8.2):

| Precision del rojo | Ahorro neto estimado por vuelo rojo |
|---|---|
| 61,3% (validación) | USD 498 |
| 64,1% (test) | USD 587 |
| **56,4% (2023)** | **USD 337** |

Esto responde un pendiente del proyecto: **con la precision de 2023, la reasignación sigue siendo rentable**, aunque deja menos margen. El 50% deja un margen de seguridad sobre el punto de equilibrio.

### Cómo se detecta cada tipo de *drift*

- ***Data drift*** (cambia la distribución de X). Se detecta **antes de tener resultados**, con el PSI del score y de las features. Ejemplo del proyecto: en julio de 2023, `tasa_reciente_aerolinea` tuvo un PSI de 0,67, por un aumento real de las demoras que las tasas recientes captaron (6.13.5).
- ***Concept drift*** (cambia la relación entre X e y). La distribución de X puede no cambiar, pero el mismo perfil de vuelo pasa a demorarse más. Se detecta **con el desempeño y la calibración**, cuando llegan los resultados. Ejemplo del proyecto: **enero de 2023**.
  - El PSI del score casi no cambió (0,02).
  - Pero se demoró el 20,4% de los vuelos, contra el 15,6% de enero de 2022.
  - El modelo asignó la misma probabilidad media, y el ROC-AUC cayó a 0,631.

  Por eso el plan mide la **calibración mensual** (probabilidad media contra tasa real): es la señal más directa de *concept drift*.

### Alertas y revisión

- **Alertas automáticas** al responsable técnico y al data steward cuando una métrica cruza un umbral.
- **Reporte mensual** de monitoreo para el comité de gobierno del modelo (5.5).
- Todas las métricas se calculan con el mismo código de `tp.ipynb` (`metricas_conjunto`, PSI de 6.13.5), así que son comparables con los valores de referencia.

### Validación del impacto en producción: prueba A/B

La simulación estima el ahorro con supuestos sintéticos: la efectividad de anticiparse (30%) **no tiene una fuente directa**. Para medir el impacto real se propone una **prueba A/B**, siguiendo el procedimiento del Tema 8.

1. **Problema e hipótesis.**
   - H₀: el costo por vuelo demorado es el mismo con y sin el semáforo.
   - Hₐ: es menor con el semáforo.
2. **Diseño.**
   - **Unidad de aleatorización: el aeropuerto** (aleatorización por grupos), no el vuelo. Los aviones y las tripulaciones rotan entre vuelos del mismo aeropuerto, y si se asignara vuelo por vuelo, las acciones sobre un vuelo afectarían a los del grupo control.
   - Los aeropuertos se estratifican por volumen y tasa de demora.
   - α = 0,05, potencia = 0,80 y un efecto mínimo detectable a acordar con finanzas.
   - El tamaño de muestra y la duración se calculan con esos parámetros, cubriendo al menos un ciclo semanal completo y evitando feriados atípicos.
3. **KPI de éxito.** El costo operativo y de compensación por vuelo demorado, que son KPIs del canvas. Como secundarios: las conexiones perdidas y el NPS.
4. **Análisis.** Test estadístico de diferencia de medias (por ejemplo, un test Z), con intervalos de confianza y un análisis por grupos que respete la aleatorización por aeropuerto.
5. **Decisión de lanzamiento.** Si la diferencia es significativa y positiva, se extiende el uso a todos los aeropuertos. Si no, se revisan las acciones y los umbrales.

---

## 5.5 Gobernanza del modelo: roles responsables y supervisión humana

Se organiza con la **pirámide de roles del gobierno del dato** (Keyrus, T11) y los roles de la diapositiva de principios (Data Owner, Data Steward, Data Custodian, Data Consumer). En la pirámide, el **Data Specialist** cumple el rol de **Data Custodian**, y los **Stakeholders** incluyen a los **Data Consumers**.

> **Supuesto.** Orvia es un producto ficticio y el proyecto no tiene un organigrama real. Los cargos de abajo son una **propuesta** para una aerolínea mediana. Hay que adaptarlos a la estructura de la organización que lo implemente.

### Roles y responsabilidades

| Rol | Quién (propuesta) | Responsabilidades en este producto |
|---|---|---|
| **Data Executive** | **Director/a de Operaciones** | Patrocina el programa y lo lidera. Aprueba las políticas de datos del producto y prioriza las mejoras. Resuelve los conflictos entre áreas (por ejemplo, entre operaciones y finanzas sobre los umbrales). Preside el **comité de gobierno del modelo**, que se reúne cada trimestre. |
| **Data Owner: datos de la operación** | **Gerente de Control Operacional** | Dueño de los datos de vuelos (programación, horarios, demoras reales, causas) y del clima. Define quién accede a ellos y aprueba los cambios de fuente. Valida que las acciones sugeridas sean realistas. |
| **Data Owner: datos de pasajeros** | **Gerente Comercial / Atención al cliente** | Dueño de las reservas, las conexiones y los datos de contacto, que son **datos personales**. Define la finalidad, el acceso, la conservación y la eliminación, y atiende los derechos de los titulares (Ley 25.326, arts. 4, 14 y 16). Aprueba el texto y el canal de los avisos. |
| **Data Owner: datos de costos** | **Gerente de Finanzas** | Dueño de la tabla de parámetros de costos: costo por minuto, compensaciones por aerolínea y costo de las acciones. Aprueba cada versión y su vigencia. |
| **Responsable del modelo (*model / product owner*)** | **Líder de Analítica** | Responde por el modelo y el producto. Aprueba los cambios de modelo, de calibración y de umbrales (junto con operaciones y finanzas), y decide la publicación de una versión nueva. Comunica las limitaciones del modelo a los usuarios. |
| **Data Steward: operación** | Analista de datos operacionales | Mantiene el diccionario de datos (`dictionary.md`), los metadatos y el linaje (Kaggle → `flights_2022_es.csv` → ABT → modelo → predicciones → dashboard). Revisa la calidad de los datos de entrada y gestiona los problemas de datos. |
| **Data Steward: modelo** | Científico/a de datos | Documenta el modelo (notebooks, este documento), ejecuta el monitoreo (5.4), prepara el reporte mensual, revisa el registro de decisiones y propone reentrenamientos. |
| **Data Steward: clientes** | Analista de CRM | Controla la calidad de los datos de contacto y el registro del consentimiento para los avisos. |
| **Data Specialist / Data Custodian** | Ingeniería de datos, MLOps, administración de bases de datos y seguridad informática | Almacenamiento, disponibilidad, copias de seguridad y prevención de intrusiones, pérdida o corrupción. Despliegue y versionado del modelo, pipeline diario y API. Autenticación, permisos por rol y cifrado. Ejecuta las eliminaciones según los plazos de conservación. |
| **Stakeholders: usuarios** | Operaciones y planeamiento | Usan las alertas, deciden y **registran cada decisión**. Avisan cuando una alerta o una acción no tiene sentido. |
| **Stakeholders: consumidores** | Finanzas, comercial y atención al cliente | Usan los costos, el ahorro y la lista de vuelos alertados. No modifican el modelo. |
| **Stakeholders: control** | Legal, protección de datos y auditoría interna | Revisan el cumplimiento normativo y auditan las trazas y el registro de decisiones. |
| **Afectados** | Pasajeros | Reciben los avisos. No usan el sistema, pero sus intereses se consideran en los riesgos (5.6). |

### Quién aprueba cada cambio

Matriz RACI: **R** = lo ejecuta, **A** = lo aprueba, **C** = se consulta, **I** = se informa.

| Decisión | Responsable del modelo | Control Operacional | Finanzas | Comercial | Seguridad / Custodio | Data Executive | Evidencia para decidir |
|---|---|---|---|---|---|---|---|
| Publicar una versión nueva del modelo | **A** | C | C | I | R | I | Validación fuera de la ventana, comparación *champion/challenger*, calibración y equidad. |
| Cambiar los cortes del semáforo o las acciones por nivel | R | **A** | C | C | I | I | Comparación de políticas con validación (simulación, 8). |
| Actualizar la tabla de costos | C | I | **A** | I | R | I | Fuente, versión y vigencia de cada parámetro. |
| Habilitar el aviso a los pasajeros por un canal nuevo | C | C | I | **A** | R | I | Consentimiento, texto aprobado y pruebas de permisos. |
| Dar acceso al dashboard o a los datos | I | **A** (operación) | **A** (costos) | **A** (pasajeros) | R | I | Rol de la persona y principio de mínimo privilegio. |
| Eliminar datos al vencer el plazo de conservación | I | **A** | I | **A** | R | I | Política de conservación. |

### Ante un incidente: quién suspende el sistema

Siguiendo el esquema detectar → contener → reactivar de T11:

| Momento | Responsable y acción |
|---|---|
| **Detectar** | El data steward del modelo o el custodio técnico reciben la alerta del monitoreo (por ejemplo, la precision del rojo baja del 50%, o el pipeline publica datos incompletos) y verifican el alcance. |
| **Contener** | **El Gerente de Control Operacional puede suspender las sugerencias de reasignación**. Operaciones sigue trabajando sin el sistema, como antes. Si el problema son los datos, el custodio despublica las predicciones del día. |
| **Reactivar** | El **responsable del modelo** aprueba la reactivación junto con Control Operacional, después de corregir la causa y repetir las pruebas. Se informa al Data Executive. |

### Supervisión humana: cómo se garantiza

- **Confirmación humana.** Ninguna acción se ejecuta sin que una persona de operaciones la confirme. Cada decisión se vincula con la persona autenticada, la alerta, la versión del modelo y la fecha y hora (en producción, en base de datos; en el MVP, en el navegador).
- **Siempre se puede decidir otra cosa.** El usuario puede ignorar la sugerencia o tomar otra acción, y solo tiene que registrar el motivo.
- **Escalamiento.** Los vuelos de riesgo crítico que salen al día siguiente sin revisar generan un aviso al supervisor de turno. El dashboard ya los cuenta ("Críticos que salen mañana sin revisar").
- **Contra el sesgo de automatización.** Hay que capacitar a los usuarios en qué significa el score, qué significa la probabilidad y cuál es su techo del 70%, y revisar periódicamente las decisiones que se apartan de la sugerencia.

### Políticas de gobierno del dato aplicadas al producto

Los siete principios de T11, aplicados:

1. **Políticas y estándares.** Una política de uso del producto (para qué sirve y para qué no, ver 5.1), una de datos personales (Ley 25.326 y las normas que correspondan, ver 5.6) y estándares técnicos de reproducibilidad (`requirements.txt` con versiones fijas, `random_state = 42`).
2. **Calidad de datos.** Controles en el pipeline (5.4) y controles de leakage ya implementados: tasas solo con el pasado y verificación a mano en `tp.ipynb` (5.5).
3. **Seguridad.** Autenticación, autorización por rol, mínimo privilegio y cifrado en tránsito y en reposo.
4. **Metadatos.** Diccionario de datos, documentación de cada notebook, versión del modelo y de los parámetros en cada predicción.
5. **Arquitectura.** El linaje documentado de punta a punta y la separación entre datos reales y sintéticos (`generated/sintetico/`, prefijo `sintetico_`).
6. **Roles.** Los de esta sección.
7. **Auditoría y cumplimiento.** El registro de decisiones y las trazas del pipeline, revisados por auditoría interna, y el comité trimestral.

---

## 5.6 Riesgos operativos, éticos y de privacidad, y sus mitigaciones

### Riesgos operativos y técnicos

| Riesgo | Evidencia en el proyecto | Mitigación | Responsable |
|---|---|---|---|
| **Falsos positivos → *alert fatigue*** y pérdida de confianza | Con alerta desde riesgo medio recibe aviso el 56,9% de los vuelos de test (todos los que no son verdes, 6.11), y el 71,5% de las alertas son falsas alarmas (`tp.ipynb`, conclusión). | Acciones livianas en los niveles bajos (el aviso cuesta USD 0,10 por pasajero). La acción cara queda solo para el riesgo crítico (3% de los vuelos). Las alertas se priorizan por score. Se monitorea la adopción. | Responsable del modelo + Control Operacional |
| **Falsos negativos → costos no evitados** | Recall de 0,783: 2 de cada 10 demoras no reciben alerta. | Recall como KPI prioritario, con umbral de reentrenamiento. Los vuelos sin alerta se gestionan como siempre. | Responsable del modelo |
| **Clima observado en lugar de pronóstico** | El modelo se entrenó con el clima observado; en producción habría pronóstico, con error. | En la página se rotula "clima previsto". Antes de producción, reentrenar con pronósticos históricos o medir la degradación (5.7). | Data steward de operación |
| ***Drift*** | Enero de 2023: ROC-AUC 0,631 y una probabilidad media que no subió con un 30% más de demoras. | Monitoreo de PSI, desempeño y calibración (5.4). Reentrenar con varios años y tasas con ventana móvil (5.7). | Data steward del modelo |
| **La acción cara deja de pagarse** | El rojo bajó al 56,4% de retrasos en 2023 (equilibrio: 46%). | Umbral de alerta en 50% (5.4) y revisión del corte de 80. | Control Operacional + Finanzas |
| **Sobreconfianza en la probabilidad** | La probabilidad calibrada tiene un techo del 70%: el modelo no puede asegurar una demora. | Mostrar el score y la probabilidad juntos, con su explicación en los íconos **i**. Capacitar a los usuarios. | Responsable del modelo |
| **Supuestos sintéticos de costo y efectividad** | La efectividad del 30% y los pasajeros son supuestos. | Se presentan como estimaciones, con análisis de sensibilidad (simulación, 7). Validar con la prueba A/B (5.4) y reemplazar por datos reales de costos. | Finanzas + Data steward del modelo |
| **Falla del pipeline o datos incompletos** | — | No publicar predicciones incompletas; mostrar el último cálculo marcado como desactualizado; avisar al custodio. | Custodio técnico |
| **Registro de decisiones frágil** | En el MVP vive en el navegador: no se comparte y se puede perder. | En producción, base de datos con usuario, fecha y hora, respaldo y auditoría. | Custodio técnico |
| **Dependencia de proveedores** | Clima de Open-Meteo y publicación en Vercel. | Caché del clima (ya implementada), contratos o planes con un nivel de servicio acordado y un proveedor alternativo de pronóstico. | Custodio técnico |

### Riesgos éticos

Se analizan con los cinco principios éticos para IA de T11.

**1. Justicia: evitar sesgos y discriminación**

El modelo **no usa datos de personas** (ni edad, ni género, ni nacionalidad, ni datos de los pasajeros): predice a nivel de vuelo. Sin embargo, usa la **aerolínea** y su **modelo de negocio**, y eso hace que los pasajeros de distintas aerolíneas reciban un trato distinto. Esto se midió en test, por tipo de aerolínea:

| Tipo de aerolínea | Vuelos | Tasa real de retraso | Probabilidad calibrada media | Vuelos con alerta | Recall | Falsas alarmas (% de los vuelos puntuales con alerta) |
|---|---|---|---|---|---|---|
| Low cost | 9.287 | 28,6% | 28,5% | 72,1% | 90,8% | 64,6% |
| Ultra low cost | 2.536 | 25,8% | 25,2% | 78,3% | 89,9% | 74,2% |
| Tradicional | 15.948 | 18,6% | 18,1% | 53,6% | 73,6% | 49,1% |
| Regional | 9.227 | 14,9% | 15,3% | 41,4% | 58,5% | 38,4% |

*Fuente: `tp.ipynb`, 6.11.2. Vuelos de test, con alerta desde un score de 40.*

- **Lo que está bien: la probabilidad significa lo mismo para todos.** En cada tipo de aerolínea, la probabilidad calibrada media coincide con la tasa real (por ejemplo, 28,5% contra 28,6% en las low cost).
- **Lo que hay que vigilar: las tasas de error son distintas.**
  - Los pasajeros de las low cost y ultra low cost reciben **muchas más falsas alarmas**: el 65% al 74% de sus vuelos puntuales recibe un aviso, contra el 38% en las regionales.
  - Las demoras de las regionales se detectan menos: recall del 58,5%, contra el 90,8% en las low cost.
- **Por qué pasa.** Las tasas base son distintas: las low cost se demoran casi el doble que las regionales (28,6% contra 14,9% en test; ver también el insight 1 del EDA). Cuando las tasas base difieren, **no se pueden igualar a la vez la calibración por grupo y las tasas de error**. Es un resultado conocido de la literatura de equidad algorítmica.
- **Decisión propuesta.** Mantener la calibración por grupo, para que la probabilidad sea honesta para todos, y **mitigar las consecuencias**:
  - las acciones de los niveles bajos son **protectoras y livianas** (un aviso), no castigan a nadie;
  - el texto del aviso tiene que decir "posible demora" y no anunciar una demora segura;
  - se monitorean las tasas de error por grupo cada trimestre (5.4).
- **Riesgo de retroalimentación.** Si operaciones actúa más sobre los vuelos de las low cost y logra evitar sus demoras, los datos futuros van a mostrar menos demoras en esos vuelos "porque se actuó", y no porque tengan menos riesgo. **Mitigación:** registrar la acción aplicada en cada vuelo (el registro de decisiones) y tenerla en cuenta al reentrenar, por ejemplo marcando o excluyendo los vuelos intervenidos.

**2. Transparencia: explicabilidad y trazabilidad**

- Cada alerta muestra sus **3 razones (SHAP)** en lenguaje de operaciones, con un panel de detalle.
- El score y la probabilidad se explican en los íconos **i**, incluido por qué el score no es una probabilidad (el balanceo de clases).
- **Trazabilidad:** cada predicción guarda la versión del modelo, la de la calibración, la de los parámetros y la fecha de cálculo. Cada decisión, quién la tomó y por qué. Los notebooks documentan todas las decisiones de limpieza, selección y modelado, como pide la responsabilidad profesional del analista (T11).

**3. Autonomía: consentimiento informado**

- **De los pasajeros:** los avisos se envían solo por los canales y con los datos de contacto que el pasajero dio para recibir información sobre su viaje, con la base legal y el consentimiento que gestiona comercial.
- **De los usuarios:** la decisión final es de operaciones. El sistema no impone acciones.

**4. Beneficencia: maximizar los beneficios**

- Menos tiempo de espera para los pasajeros. La simulación lo estima como horas de espera evitadas, un indicador aparte.
- Conexiones protegidas por la reasignación de recursos.
- Información anticipada para planificar.

**5. No maleficencia: minimizar daños**

- No usar la estimación de compensaciones para **reducir o negar** compensaciones debidas (5.1).
- No generar alarma innecesaria: avisos con lenguaje de probabilidad y solo desde riesgo medio.
- No reemplazar el criterio de operaciones: la suspensión rápida del sistema está prevista (5.5).

### Riesgos de privacidad y cumplimiento normativo

**Qué datos personales intervienen**
- **El modelo no usa datos personales:** sus variables son del vuelo (horario, aerolínea, aeropuertos, historial, clima).
- **Los datos personales aparecen en las acciones:** la lista de pasajeros, las conexiones y los datos de contacto para el aviso y la reubicación. Están en los sistemas de comercial.
- **El dashboard ya aplica minimización:** muestra **cantidades** de pasajeros y de pasajeros con conexión, nunca identidades. En el MVP, además, esos números son sintéticos.

**Principios y obligaciones**
- **Finalidad** (Ley 25.326, art. 4): los datos de contacto se usan para avisar sobre el viaje contratado, una finalidad compatible con la que motivó su recolección. No se usan para otros fines (por ejemplo, marketing) sin una base legal propia.
- **Seguridad y confidencialidad** (arts. 9 y 10): autenticación, autorización por rol, mínimo privilegio, cifrado y deber de secreto de quienes acceden.
- **Conservación** (art. 4, inc. 7): los datos se destruyen cuando dejan de ser necesarios. Plazos propuestos, a validar con legal:
  - predicciones y trazas del pipeline: **24 meses**, para auditoría y para reentrenar con varios años;
  - registro de decisiones: **24 meses**;
  - datos de contacto: según la política de comercial, sin copias en el sistema de predicción.
- **Derechos de los titulares** (arts. 14 y 16): los atiende el data owner de pasajeros sobre sus sistemas. El sistema de predicción no guarda identidades, así que no necesita un circuito propio.
- **Transferencia internacional** (art. 12): si en producción el hosting está en el exterior (por ejemplo, Vercel o una nube en EE. UU.) y se procesaran datos personales, hay que revisar los mecanismos que publica la AAIP. Con el diseño propuesto, el hosting del dashboard no recibe datos personales.

**Otras jurisdicciones** (dependen de dónde opere la aerolínea)
- **EE. UU. (CCPA/CPRA):** los datos son de vuelos domésticos de EE. UU. Si la aerolínea trata datos de residentes de California, aplican los derechos de acceso, supresión y corrección, y la minimización.
- **UE (GDPR):** aplicaría si la aerolínea tiene establecimiento en la UE u ofrece servicios a personas que están allí (art. 3). El **art. 22** sobre decisiones automatizadas **no aplicaría** con el diseño actual, porque una persona decide y las decisiones son operativas, no sobre individuos.
- **AI Act:** el sistema hace predicciones operativas sobre vuelos y no toma decisiones sobre personas. No parece encuadrar en una categoría de alto riesgo, pero **esto lo tiene que confirmar legal** si el producto se ofrece en el mercado europeo.

**El MVP público**
- El dashboard en Vercel es **público para quien tenga el link** y no tiene autenticación.
- Es aceptable porque solo muestra datos públicos (Kaggle, Open-Meteo) y sintéticos, y el repositorio ya es público.
- **En producción es obligatorio** agregar autenticación corporativa, permisos por rol y un registro de accesos.

---

## 5.7 Ruta sugerida para futuras mejoras y evolución del producto

| Horizonte | Mejora | Por qué | Estado |
|---|---|---|---|
| **Hecho** | **Calibrar el modelo** | El score no era una probabilidad por el balanceo de clases. | ✅ Regresión isotónica en `tp.ipynb` (6.11.1): en test, la probabilidad media pasó de 0,455 a 0,205 (tasa real: 0,207) y el Brier, de 0,212 a 0,147. El dashboard ya muestra la probabilidad calibrada. |
| **Corto plazo (0 a 3 meses)** | **Pipeline batch diario, API y base de datos** | Pasar del dashboard con datos fijos a un sistema que se actualiza solo. | Propuesto (5.2). |
| | **Registro de decisiones en base de datos, con autenticación** | Medir la adopción y el ahorro real de forma confiable y auditable. Hoy vive en el navegador. | Propuesto (5.5). |
| | **Monitoreo mensual** | PSI del score y de las features apenas se predice; recall, ROC-AUC, tasa del nivel crítico y calibración cuando llegan los resultados. | Propuesto (5.4). |
| **Mediano plazo (3 a 6 meses)** | **Entrenar con varios años** (2019, 2021 y 2022) y **tasas acumuladas con ventana móvil de 365 días** | Corrige el problema de enero: el modelo aprendió de un solo enero y las tasas acumuladas cambian de significado a principio de año (6.13). | Documentado, sin aplicar. |
| | **Usar el pronóstico del clima** en lugar del clima observado | En producción solo hay pronóstico. Hoy el aporte del clima está sobreestimado. | Documentado, sin aplicar. |
| | **Prueba A/B entre aeropuertos** | Validar la efectividad real de las acciones (hoy es un supuesto del 30%) y el ahorro. | Propuesto (5.4). |
| | **Reemplazar los costos sintéticos por costos reales** | Los montos dejan de ser estimaciones con supuestos. | Requiere datos de finanzas. |
| **Largo plazo (6 a 12 meses)** | **Datos de rotación de aviones** (matrícula) | El avión tardío es una de las causas principales de demora, y hoy no se puede modelar porque el dataset no tiene la matrícula. | Requiere una fuente nueva. |
| | **Segundo modelo de corto plazo** (24 a 48 h) con datos casi en tiempo real (demora del vuelo anterior del mismo avión, tráfico aéreo) | Mejor precision cerca de la salida, cuando las acciones son más concretas. | Idea. |
| | **De sugerencias a optimización** | Asignar la tripulación de reserva y los recursos entre los vuelos de riesgo crítico teniendo en cuenta su disponibilidad real (modelo prescriptivo). | Idea. |
| | **Asistente con RAG sobre las políticas de compensación** | Que operaciones consulte en lenguaje natural la política vigente de cada aerolínea. Es otro producto, con su propia gobernanza (permisos, versiones de las políticas e inyección de instrucciones, T11). | Idea. |
| | **Retroalimentación con las decisiones registradas** | Usar la acción aplicada para medir su efecto y para que el reentrenamiento no confunda "se evitó la demora" con "no había riesgo" (5.6). | Depende del registro en base de datos. |

---

## Lo que no se pudo responder con certeza (para completar o validar)

1. **Organigrama real.** Orvia es ficticio. Los roles de 5.5 son una propuesta y hay que asignar personas concretas si se implementa.
2. **Umbrales de monitoreo y reentrenamiento.** Están propuestos a partir de los valores del proyecto (5.4). Se tienen que acordar con operaciones y finanzas.
3. **Plazos de conservación** (24 meses). Son una propuesta y los tiene que validar legal.
4. **Jurisdicción aplicable.** Depende de dónde opere la aerolínea. El encuadre en el AI Act lo tiene que confirmar legal.
5. **Efectividad de las acciones (30%) y costos.** Son supuestos sintéticos sin fuente directa (`simulacion_impacto.ipynb`). Solo una prueba A/B o datos reales los pueden validar.
6. **Link público del dashboard en Vercel.** Falta confirmar que el despliegue terminó y agregar el link: `[completar con el link de Vercel]`.
7. **Conclusiones de la simulación** (sección 9 de `simulacion_impacto.ipynb`). Siguen pendientes de redactar.
