# Diccionario de datos — Dataset de vuelos

Columnas del dataset de Kaggle (`flights_sample_3m.csv`). La columna **Nombre en el código** es el nombre que usan los notebooks después de la traducción de `tp.ipynb` (sección 2.1). La columna **Uso** indica si la variable se puede usar para predecir o si solo se conoce después del vuelo (*leakage*): esas variables se usan en el EDA y para medir costos en la simulación, pero nunca entran al modelo ni al dashboard.

| Columna | Nombre en el código | Columna (español) | Columna original | Tipo de dato | Uso | Descripción (español) |
|---|---|---|---|---|---|---|
| FL_DATE | `fecha_vuelo` | Fecha de vuelo | FlightDate | object | Disponible antes del vuelo | Fecha del vuelo (aaaammdd) |
| AIRLINE | `aerolinea` | Aerolínea | — | object | Disponible antes del vuelo | Nombre de la aerolínea |
| AIRLINE_DOT | `aerolinea_dot` | Aerolínea (DOT) | — | object | Disponible antes del vuelo | Nombre de la aerolínea junto con su código DOT |
| AIRLINE_CODE | `codigo_aerolinea` | Código de aerolínea | Reporting_Airline | object | Disponible antes del vuelo | Código único de aerolínea. Cuando el mismo código fue utilizado por múltiples aerolíneas, se agrega un sufijo numérico para las anteriores, por ejemplo, PA, PA(1), PA(2). Usar este campo para análisis a lo largo de varios años. |
| DOT_CODE | `codigo_dot` | Código DOT | DOT_ID_Reporting_Airline | int64 | Identificador | Número de identificación asignado por el DOT de EE.UU. para identificar una aerolínea única. Se define como aquella que opera y reporta bajo el mismo certificado DOT, sin importar su código, nombre o empresa matriz. |
| FL_NUMBER | `numero_vuelo` | Número de vuelo | Flight_Number_Reporting_Airline | int64 | Identificador | Número de vuelo |
| ORIGIN | `origen` | Origen | Origin | object | Disponible antes del vuelo | Aeropuerto de origen |
| ORIGIN_CITY | `ciudad_origen` | Ciudad de origen | OriginCityName | object | Disponible antes del vuelo | Aeropuerto de origen, nombre de la ciudad |
| DEST | `destino` | Destino | Dest | object | Disponible antes del vuelo | Aeropuerto de destino |
| DEST_CITY | `ciudad_destino` | Ciudad de destino | DestCityName | object | Disponible antes del vuelo | Aeropuerto de destino, nombre de la ciudad |
| CRS_DEP_TIME | `hora_salida_programada` | Hora programada de salida | CRSDepTime | int64 | Disponible antes del vuelo | Hora de salida programada según CRS (hora local: hhmm) |
| DEP_TIME | `hora_salida_real` | Hora real de salida | DepTime | float64 | Leakage | Hora de salida real (hora local: hhmm) |
| DEP_DELAY | `retraso_salida` | Demora en salida | DepDelay | float64 | Leakage (define el target) | Diferencia en minutos entre la hora de salida programada y la real. Las salidas anticipadas se muestran con números negativos. El target es `retrasado = retraso_salida > 15`. |
| TAXI_OUT | `tiempo_rodaje_salida` | Tiempo de rodaje (salida) | TaxiOut | float64 | Leakage | Tiempo de rodaje en pista antes del despegue, en minutos |
| WHEELS_OFF | `despegue` | Despegue | WheelsOff | float64 | Leakage | Hora en que las ruedas dejan el suelo (hora local: hhmm) |
| WHEELS_ON | `aterrizaje` | Aterrizaje | WheelsOn | float64 | Leakage | Hora en que las ruedas tocan el suelo (hora local: hhmm) |
| TAXI_IN | `tiempo_rodaje_llegada` | Tiempo de rodaje (llegada) | TaxiIn | float64 | Leakage | Tiempo de rodaje en pista después del aterrizaje, en minutos |
| CRS_ARR_TIME | `hora_llegada_programada` | Hora programada de llegada | CRSArrTime | int64 | Disponible antes del vuelo | Hora de llegada programada según CRS (hora local: hhmm) |
| ARR_TIME | `hora_llegada_real` | Hora real de llegada | ArrTime | float64 | Leakage | Hora de llegada real (hora local: hhmm) |
| ARR_DELAY | `retraso_llegada` | Demora en llegada | ArrDelay | float64 | Leakage | Diferencia en minutos entre la hora de llegada programada y la real. Las llegadas anticipadas se muestran con números negativos. |
| CANCELLED | `cancelado` | Cancelado | Cancelled | float64 | Leakage | Indicador de vuelo cancelado (1=Sí). Los cancelados se excluyen del target y del modelo. |
| CANCELLATION_CODE | `codigo_cancelacion` | Código de cancelación | CancellationCode | object | Leakage | Especifica el motivo de la cancelación |
| DIVERTED | `desviado` | Desviado | Diverted | float64 | Leakage | Indicador de vuelo desviado (1=Sí). Los desviados se excluyen del target y del modelo. |
| CRS_ELAPSED_TIME | `duracion_programada` | Duración programada | CRSElapsedTime | float64 | Disponible antes del vuelo | Duración programada del vuelo según CRS, en minutos |
| ELAPSED_TIME | `duracion_real` | Duración real | ActualElapsedTime | float64 | Leakage | Duración real del vuelo, en minutos |
| AIR_TIME | `tiempo_en_aire` | Tiempo en el aire | AirTime | float64 | Leakage | Tiempo de vuelo en el aire, en minutos |
| DISTANCE | `distancia` | Distancia | Distance | float64 | Disponible antes del vuelo | Distancia entre aeropuertos (millas) |
| DELAY_DUE_CARRIER | `retraso_por_aerolinea` | Demora por aerolínea | CarrierDelay | float64 | Leakage | Demora atribuida a la aerolínea, en minutos |
| DELAY_DUE_WEATHER | `retraso_por_clima` | Demora por clima | WeatherDelay | float64 | Leakage | Demora atribuida al clima, en minutos |
| DELAY_DUE_NAS | `retraso_por_trafico_aereo` | Demora por sistema aéreo | NASDelay | float64 | Leakage | Demora atribuida al Sistema Aéreo Nacional, en minutos |
| DELAY_DUE_SECURITY | `retraso_por_seguridad` | Demora por seguridad | SecurityDelay | float64 | Leakage | Demora atribuida a seguridad, en minutos |
| DELAY_DUE_LATE_AIRCRAFT | `retraso_por_avion_tardio` | Demora por aeronave tardía | LateAircraftDelay | float64 | Leakage | Demora atribuida a la llegada tardía de la aeronave, en minutos |

## Variables de la segunda fuente: clima (Open-Meteo)

Clima diario del aeropuerto de origen, unido por `origen` + `fecha_vuelo`. Es el clima **observado**: en producción se usaría el pronóstico, y por eso el dashboard lo muestra como "clima previsto".

| Nombre en el código | Tipo de dato | Descripción |
|---|---|---|
| `temperatura_media` | float64 | Temperatura media del día en el aeropuerto de origen (°C) |
| `precipitacion` | float64 | Precipitación total del día (mm). El dashboard la agrupa en sin lluvia (< 1 mm), leve (1 a 5), media (5 a 20) y fuerte (≥ 20). |
| `viento_max` | float64 | Velocidad máxima del viento del día (km/h). El dashboard la agrupa en suave (< 15 km/h), normal (15 a 35) y fuerte (> 35). |
