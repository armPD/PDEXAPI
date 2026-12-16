# PDEXAPI Client lib

Libreria para interactuar con la API de datos exógenos nativa de Polydata (PDEXAPI). Esta libreria es la envoltura del lado del **Cliente**. Provee acceso mediante autenticación a variables de clima históricas, predicciones, inflación, población y más.

## Adopción

### Instalación con solo pip

```bash
pip install git+https://github.com/armPD/PDEXAPI.git
```
> Opcional instalar una versión específica (recomendado para producción):

```bash
pip install git+https://github.com/armPD/PDEXAPI.git@v0.1.0
```

### Instalación con uv

Dado los estándares de manejo de paqueterias, es recomendable hacer la instalación utilizando **uv**. Es necesario crear ambiente virtual antes de ejecutar el comando.

```bash
uv pip install git+https://github.com/armPD/PDEXAPI.git
```

### Uso rápido

```python
from pdexapi  import PDEXClient

cli = PDEXClient(
    base_url="http://api.pdexapi.com", # Nota: sin la s en http
    username="tu_usuario",
    password="tu_password",
)
```
La autenticación es manejada automáticamente cuando el cliente es creado y validado con las credenciales.

## Contextualización del clima

Actualmente se manejan dos servicios de proveedor de datos climatológicos: **WeatherAPI** y **Copernicus**. 
- El primero es una API de suscripción completamente optimizada para el usuario final, con ella se hace una actualización diaria para la geografía de interés. Es una caja negra y no se sabe certeramente como funciona.
- El segundo es un servicio mucho más técnico y científico, con el cual se tienen que hacer diversos preprocesamientos para llegar a un esquema similar de manejo de datos. 

Variables históricas de clima:

```python
WeatherAPI = 
[
    "maxtemp_c",
    "mintemp_c",
    "avgtemp_c",
    "maxwind_kph",
    "totalprecip_mm",
    "daily_chance_of_rain",
    "chance_of_rain",
    "avghumidity",
    "heatindex_c",
    "feelslike_c",
    "uv",
]

Copernicus =
[
    "maxtemp_c",
    "mintemp_c",
    "avgtemp_c",
    "totalprecip_mm",
    "ssrd_mj_m2", 
    "ssrd_max_w_m2",                     
    "toa_mj_m2",  
    "toa_max_w_m2",
    "sshf_mj_m2", 
    "sshf_max_w_m2", 
    "sshf_min_w_m2",
    "cloudcover_avg_pct", 
    "cloudcover_max_pct", 
    "cloudcover_min_pct",
]
```

Variables predictivas de clima:

```python
WeatherAPI = 
[
    "maxtemp_c",
    "mintemp_c",
    "avgtemp_c",
    "maxwind_kph",
    "avghumidity",
    "heatindex_c",
    "feelslike_c"
]

Copernicus =
[
    "maxtemp_c",
    "mintemp_c",
    "avgtemp_c",
    "totalprecip_mm",
]
```

Variables nativas de Copernicus y su análogo:

```python
{
    "mx2t": "maxtemp_c",
    "mn2t": "mintemp_c",
    "2t": "avgtemp_c",
    "tp": "totalprecip_mm",
    "ssrd": "ssrd_mj_m2",
    "toa": "toa_mj_m2",
    "sshf": "sshf_mj_m2",
    "tcc":  "cloudcover_avg_pct",
}
```

## Variables históricas de clima de Copernicus

Variables obtenidas del dataset **ERA5 hourly data on single levels** (`reanalysis-era5-single-levels`) de Copernicus, agregadas de horario a diario y mensual.

- **Mensual:** `totalprecip_mm` es la suma de los valores diarios; el resto de las variables es el promedio de los valores diarios.
- **Agregados por estado/departamento y nacional:** promedios ponderados por población.

### Temperatura (`2m_temperature`)

| Columna | Unidad | Descripción |
|---|---|---|
| `avgtemp_c` | °C | Temperatura promedio del día a 2 m sobre la superficie. |
| `maxtemp_c` | °C | Temperatura máxima horaria del día. |
| `mintemp_c` | °C | Temperatura mínima horaria del día. |

### Precipitación (`total_precipitation`)

| Columna | Unidad | Descripción |
|---|---|---|
| `totalprecip_mm` | mm | Precipitación total acumulada en el día (lluvia + nieve, en equivalente de agua). En la tabla mensual es el total del mes. |

### Radiación solar en superficie (`surface_solar_radiation_downwards`)

Radiación solar (directa + difusa) que llega a la superficie terrestre. La radiación proveniente del Sol es reflejada parcialmente hacia el espacio por las nubes y las partículas presentes en la atmósfera (aerosoles), mientras que otra parte se absorbe. El resto incide sobre la superficie terrestre (lo cual queda representado por esta variable).

| Columna | Unidad | Descripción |
|---|---|---|
| `ssrd_mj_m2` | MJ/m² | Energía solar total recibida en el día por metro cuadrado. |
| `ssrd_max_w_m2` | W/m² | Intensidad de la hora con mayor radiación del día (normalmente cerca del mediodía solar). |

### Radiación solar en el tope de la atmósfera (`toa_incident_solar_radiation`)

Radiación solar que llega al tope de la atmósfera. Solo depende de la posición del Sol (latitud, fecha y hora), no de las nubes. Sirve como referencia: el cociente `ssrd / toa` indica qué fracción de la radiación logra atravesar la atmósfera.

| Columna | Unidad | Descripción |
|---|---|---|
| `toa_mj_m2` | MJ/m² | Energía solar total incidente en el día en el tope de la atmósfera. |
| `toa_max_w_m2` | W/m² | Intensidad de la hora con mayor radiación incidente del día. |

### Flujo de calor sensible en superficie (`surface_sensible_heat_flux`)

Intercambio de calor entre la superficie y el aire por diferencia de temperatura. Se conserva la convención de signos de ECMWF (flujos positivos hacia abajo):

- **Negativo:** la superficie calienta el aire (típico de día, con suelo caliente).
- **Positivo:** el aire cede calor a la superficie (típico de noche).

| Columna | Unidad | Descripción |
|---|---|---|
| `sshf_mj_m2` | MJ/m² | Balance neto de calor sensible del día. Un valor negativo indica que, en el día, la superficie entregó calor a la atmósfera. |
| `sshf_max_w_m2` | W/m² | Valor horario máximo del día; suele ocurrir de noche (aire calentando la superficie). |
| `sshf_min_w_m2` | W/m² | Valor horario mínimo del día; corresponde al pico diurno de calentamiento del aire por la superficie. |

### Nubosidad total (`total_cloud_cover`)

Fracción del cielo cubierta por nubes en todos los niveles de la atmósfera.

| Columna | Unidad | Descripción |
|---|---|---|
| `cloudcover_avg_pct` | % | Cobertura nubosa promedio del día. |
| `cloudcover_max_pct` | % | Cobertura nubosa horaria máxima del día. |
| `cloudcover_min_pct` | % | Cobertura nubosa horaria mínima del día. |

### Unidades

- **MJ/m² (megajoules por metro cuadrado):** energía total acumulada en el día. Se calcula sumando los valores horarios de ERA5 (J/m²) y dividiendo entre 1,000,000.
- **W/m² (watts por metro cuadrado):** intensidad del flujo. Se calcula dividiendo la energía de una hora (J/m²) entre 3,600 segundos.
- En las tablas mensuales, las columnas en MJ/m² se leen como **promedio diario del mes** (MJ/m²/día).



## Métodos disponibles

| Método | Ruta                          | Descripción                                                                                                                                               | Referencia |
| ------ | ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ---- |
| `POST` | `/token`                      | Genera token JWT (OAuth2 Password Flow)                                                                                                                   | ⚠️   |
| `GET`  | `/tables`                     | Listado de tablas disponibles en DB                                                                                                                       | ✅   |
| `GET`  | `/inflacion`                  | Histórico de inflación                                                                                                                                    | ✅   |
| `GET`  | `/inflacion_prediccion`       | Predicción de inflación                                                                                                                                   | ✅   |
| `GET`  | `/poblacion`                  | Dato de población por ciudad estado                                                                                                                       |  ✅  |
| `GET`  | `/clima_historico`            | (WeatherAPI) Histórico de variables de clima                                                                                                                           |  ✅  |
| `GET`  | `/clima_historico_nacional`   | (WeatherAPI) Histórico de clima agregado diario nacional                                                                                                               |  ✅  |
| `GET`  | `/clima_historico_estado_mes` | (WeatherAPI) Histórico de clima mensual a nivel estado                                                                                                                 |  ✅  |
| `GET`  | `/fc_clima_mes`               | (WeatherAPI) Pronóstico **mensual** ARIMA por ciudad                                                                                                                   |  ✅  |
| `GET`  | `/fc_clima_mes_estado`        | (WeatherAPI) Pronóstico **mensual** ARIMA por estado                                                                                                                   |  ✅  |
| `GET`  | `/fc_clima_diario`            | (WeatherAPI) Pronóstico **diario** ARIMA por ciudad                                                                                                                    |  ✅  |
| `GET`  | `/turismo`                    | Dato de turismo mensual por estado                                                                                                                        | ✅   |
| `GET`  | `/dias_festivos`              | Carta de días festivos nacionales                                                                                                                         | ✅   |
| `GET`  | `/cov_matrix`                 | **Matriz de covarianza** (h×h) de pronósticos SARIMA                                                                                                      | ✅   |
| `GET`  | `/clima_pasado_futuro`        | **Serie mensual** que concatena pasado y futuro alrededor de `fecha_modelo` hasta `fecha_fin`                                                             | ✅   |
| `GET`  | `/copernicus_hourly_grib`     | **historia a nivel hora**,se obtiene en su nivel mas desagregado y se procesa directamente de los archivos .grib                                          | ✅   |
| `GET`  | `/copernicus_historical`      | **historia en diario (D) o mensual (M)**, al elegir nivel = 'estado' o 'ciudad' se hace la agrupación deseada en la temporalidad dada                      | ✅   |
| `GET`  | `/copernicus_fc_dia`      | **forecast diario**, al elegir nivel = 'estado' o 'ciudad' se hace la agrupación deseada eligiendo hasta fh = 14 días                      | ✅   |
| `GET`  | `/copernicus_forecast_diario`      | **forecast estacional en diario (D) o mensual (M)**, al elegir nivel_geografico = 'estado' o 'ciudad' y nivel_temporal = 'D' o 'M' se hace la agrupación deseada eligiendo hasta fh = 216 días o fh = 7 meses (Para México y Colombia; en mensual la precipitación se suma y el resto de las variables se promedia) | ✅   |
| `GET`  | `/copernicus_forecast`        | Forecast Copernicus basado en **anomalías** primeros 6 meses son las predichas, después el promedio histórico de las anomalías en su máxima desagregación, al elegir nivel = 'estado' o 'ciudad' se hace la agrupación deseada | ✅   |
| `GET`  | `/copernicus_historical_latam` | **historia en diario (D) o mensual (M) para LATAM**, al elegir nivel = 'departamento' o 'municipio' se hace la agrupación deseada en la temporalidad dada | ✅   |
| `GET`  | `/copernicus_forecast_latam`   | Forecast Copernicus basado en **anomalías** para LATAM, primeros 6 meses son las predichas, después el promedio histórico de las anomalías | ✅   |

**Leyenda**
- ✅ - Endpoint validado y actualizado hasta la versión de última actualización reportada.
- ⚠️ - Método propio de la API, omitir su uso.


### Ejemplos de uso de la librería

A continuación se muestran ejemplos de cómo utilizar cada uno de los métodos disponibles en la clase `PDEXClient`, con sus parámetros y argumentos.

```python
from pdexapi  import PDEXClient

cli = PDEXClient(
    base_url="http://api.pdexapi.com",
    username="tu_usuario",
    password="tu_password",
)
```

## Endpoints
### inflacion

Obtiene la inflación diaria en un rango de fechas. Proveedor: gobierno de México.

```python
infl = cli.inflacion(
    fecha_inicio="2025-01-01",
    fecha_fin="2025-01-31",
    fecha_proceso="2025-02-01",
    as_frame=True
)
print(infl.head())
```

### inflacion_prediccion

Predicción de inflación futura. Proveedor: gobierno de México.

```python
pred = cli.inflacion_prediccion(
    fecha_inicio="2025-07-01",
    fecha_fin="2025-12-01",
    as_frame=True
)
print(pred)
```

### fc_clima_mes

Pronóstico mensual climático para una ciudad. Proveedor: WeatherAPI + Polydata.

```python
fc_mes = cli.fc_clima_mes(
    estado="Jalisco",
    ciudad="Guadalajara",
    variable="avgtemp_c",
    fecha_inicio="2025-07-01",
    fecha_fin="2025-12-31",
    as_frame=True
)
print(fc_mes)
```

### fc_clima_mes_estado 

Pronóstico mensual climático para un estado completo. Proveedor: WeatherAPI + Polydata.

```python
fc_estado = cli.fc_clima_mes_estado(
    estado="Jalisco",
    variable="avgtemp_c",
    fecha_inicio="2025-07-01",
    fecha_fin="2025-12-31",
    as_frame=True
)
print(fc_estado)
```

### fc_clima_diario 

Pronóstico diario climático para una ciudad. Proveedor: WeatherAPI + Polydata.

```python
fc_diario = cli.fc_clima_diario(
    estado="Ciudad de México",
    ciudad="Coyoacán",
    variable="avghumidity",
    fecha_inicio="2025-07-15",
    fecha_fin="2025-07-22",
    as_frame=True
)
print(fc_diario.tail())
```

### clima_historico

Clima diario histórico entre dos fechas. Proveedor: WeatherAPI.

```python
clima_hist = cli.clima_historico(
    estado="Nuevo León",
    ciudad="Monterrey",
    fecha_inicio="2024-01-01",
    fecha_fin="2024-12-31",
    variable="totalprecip_mm",
    as_frame=True
)
print(clima_hist.head())
```

### clima_historico_nacional

Clima histórico agregado a nivel nacional (todas las ciudades). Proveedor: WeatherAPI.

```python
df_nacional = cli.clima_historico_nacional(
    fecha_inicio="2023-01-01",
    fecha_fin="2023-12-31",
    variable="avgtemp_c",
    mes=True,
    as_frame=True
)
print(df_nacional.head())
```

### clima_historico_estado_mes 

Clima mensual histórico para un estado. Proveedor: WeatherAPI.

```python
df_estado = cli.clima_historico_estado_mes(
    estado="Puebla",
    fecha_inicio="2023-01-01",
    fecha_fin="2023-12-01",
    variable="avgtemp_c",
    as_frame=True
)
print(df_estado.head())
```

### cov_matrix

Matriz de covarianza de pronóstico SARIMA de tamaño `h × h`. Proveedor: Polydata.

```python
# Como DataFrame (índices/columnas 1..h)
S_df = cli.cov_matrix(
    fecha_modelo="2025-06-01",
    forecast_horizon=12,
    variable="avgtemp_c",
    estado="Jalisco",
    as_frame=True,
)
print(S_df)

# Como lista de listas (JSON nativo)
S_list = cli.cov_matrix(
    fecha_modelo="2025-06-01",
    forecast_horizon=12,
    variable="avgtemp_c",
)
print(len(S_list), "x", len(S_list[0]))

# Como numpy.ndarray (requiere `numpy`)
S_np = cli.cov_matrix(
    fecha_modelo="2025-06-01",
    forecast_horizon=12,
    variable="avgtemp_c",
    as_array=True,
)
print(S_np.shape)
```

### clima_pasado_futuro

Serie mensual que concatena pasado y futuro alrededor de `fecha_modelo` hasta `fecha_fin`, para una variable y estado dados. Devuelve lista de diccionarios o `DataFrame`. Proveedor: Polydata.

```python
# Como lista de dicts
fc = cli.clima_pasado_futuro(
    fecha_modelo="2025-01-01",
    fecha_fin="2025-06-01",
    variable="avgtemp_c",
    estado="Jalisco",
)
print(fc[:3])

# Como DataFrame
fc_df = cli.clima_pasado_futuro(
    fecha_modelo="2025-01-01",
    fecha_fin="2025-06-01",
    variable="avgtemp_c",
    estado="Jalisco",
    as_frame=True,
)
print(fc_df.head())
```

### **Copernicus Historical** 

#### temporalidad hora (H) 
En este endpoint se encuentra la mayor desagregación de clima en la base, en la cual se consultan los archivos GRIB directamente (archivos binarios optimizados para meteorología) los cuales tienen la data por horas. Si se desea usar es recomendable consultar día por día, ya que un rango de fechas amplio podría botar el timeout del sistema.

```python
df = cli.copernicus_historical(
    estado="Jalisco",
    ciudad="Guadalajara",
    fecha_inicio="2023-01-01",
    fecha_fin="2023-01-05",
    variable=["avgtemp_c", "totalprecip_mm"],
    freq="H",
    as_frame=True
)
```

#### temporalidad diaria (D)
En este endpoint se consulta la información ya depurada de los archivos GRIB en su agregación por día.

```python
df_estado = cli.copernicus_historical(
        nivel = 'estado', # nivel estado o ciudad
        freq = 'D', # freq mensual (M) o diaria (D)
        variable = "maxtemp_c",
        fecha_inicio = '2025-01-01',
        fecha_fin = '2025-11-01',
        estado='Jalisco', # si se coloca None en ciudad y estado, la api devuelve todos los estados y ciudades y nacional
        ciudad='Zapopan',
        as_frame=True
    )
```

#### temporalidad mensual (M)
En este endpoint se consulta la información ya depurada de los archivos GRIB en su agregación mensual, su actualización se hace una vez que la tabla de datos diarios esté actualizada hasta el último día del mes.

```python
df_estado = cli.copernicus_historical(
        nivel = 'estado', # nivel estado o ciudad
        freq = 'M', # freq mensual (M) o diaria (D)
        variable = "maxtemp_c",
        fecha_inicio = '2025-01-01',
        fecha_fin = '2025-11-01',
        estado=None, # si se coloca None en ciudad y estado, la api devuelve todos los estados y ciudades y nacional
        ciudad=None,
        as_frame=True
    )
```

### **Copernicus Forecast**
Este endpoint es un trabajo de Polydata en el que se complementa la información de la API para poder generar escenarios futuros. Se toman las anomalías de las variables y se agregan al promedio histórico ponderado por población, dado que la actualización de anomalías de Copernicus es hasta 6 meses en el futuro, si se hace una consulta con fh mayor a 6, a partir del mes 7 regresará el promedio de las anomalías históricas agregado al promedio histórico.

```python
fc_df = cli.copernicus_forecast(
            nivel = 'estado', # nivel estado o ciudad
            fecha_entrenamiento = '2025-11-01',
            variable = ["maxtemp_c", "avgtemp_c"],
            fh = 24,
            velocity=False,  # incluir velocidad de cambio
            anomaly=True,    # incluir anomalías
            estado = "Jalisco", # si se coloca None en ciudad y estado, la api devuelve todos los estados y ciudades y nacional
            ciudad = "Zapopan",
            as_frame=True
         )
```

Este endpoint nace de las mismas fuentes de Copernicus pero con acceso directo al servicio del ECMWF para obtener una predicción de clima diario. Mediante un algoritmo de recopilación de pasos, busca en un rango de los primeros 6 días cada tres horas el máximo de temperatura y para 6 a 14 días cada 6 horas dado los servicios propios del ECMWF (mx3 y mx6), después en la agrupación encuentra el máximo forecast por puntos de coordenadas semejante a la extracción del grib de otros servicios de Copernicus.

```python
fc_dia_df = cli.copernicus_fc_dia(
            nivel = 'ciudad', # nivel estado o ciudad
            fecha_entrenamiento = '2026-03-10',
            variable = "maxtemp_c",
            fh = 10,
            estado = "Jalisco", # si se coloca None en ciudad y estado, la api devuelve todos los estados y ciudades y nacional
            ciudad = "Zapopan",
            as_frame=True
         )
```

#### Predicción de actualización mensual con desagregación diaria y mensual.
Este endpoint usa el dataset [*Seasonal forecast daily and subdaily data on single levels*](https://cds.climate.copernicus.eu/) de Copernicus para obtener predicciones diarias de **temperatura (promedio, máxima y mínima), precipitación total, radiación solar, radiación al tope de la atmósfera, flujo de calor sensible y nubosidad**. Al igual que las anomalías, las predicciones se recopilan cada mes y se cargan entre el día 6 y el 10. El horizonte máximo es de **216 días (≈7 meses)**. Está disponible para **México** (estado / ciudad) y **Colombia** (departamento / municipio). Los datos a nivel estatal y nacional se calculan con un **promedio ponderado por población**.

Con `nivel_temporal = 'M'` los datos diarios se agregan por mes: la precipitación se **suma** y el resto de las variables se **promedia**.

```python
fc_dia_df = cli.copernicus_forecast_diario(
            pais = 'Mexico', # 'Mexico' o 'Colombia'
            nivel_geografico = 'ciudad', # 'estado' o 'ciudad'
            nivel_temporal = 'M', # 'M' mensual o 'D' diario
            fecha_entrenamiento = '2026-03-01', # Se usa el ciclo del mes (día 1)
            fh = 6, # 1–216 días si 'D', 1–7 meses si 'M'
            variable = ['totalprecip_mm', 'maxtemp_c'], # str, list o None (todas)
            estado = "Jalisco", # si estado y ciudad son None, la api devuelve todos los estados y ciudades
            ciudad = "Zapopan",
            as_frame=True
         )
```

### **Copernicus Historical LATAM**

Endpoint para consultar datos históricos de clima de Copernicus para países de Latinoamérica. Funciona de manera similar a `copernicus_historical` pero con la estructura geográfica de LATAM (país → departamento → municipio).

#### temporalidad diaria (D)

```python
df = cli.copernicus_historical_latam(
    nivel='departamento',  # nivel departamento o municipio
    freq='D',  # freq mensual (M) o diaria (D)
    variable="maxtemp_c",
    fecha_inicio='2025-01-01',
    fecha_fin='2025-11-01',
    pais='Colombia',
    departamento='Antioquia',  # si se coloca None, la api devuelve todos los departamentos
    municipio=None,
    as_frame=True
)
print(df.head())
```

#### temporalidad mensual (M)

```python
df = cli.copernicus_historical_latam(
    nivel='municipio',
    freq='M',
    variable="avgtemp_c",
    fecha_inicio='2024-01-01',
    fecha_fin='2024-12-01',
    pais='Colombia',
    departamento='Cundinamarca',
    municipio='Bogotá',
    as_frame=True
)
print(df.head())
```

#### Consulta a nivel país (todos los departamentos/municipios)

```python
df = cli.copernicus_historical_latam(
    nivel='departamento',
    freq='M',
    variable="totalprecip_mm",
    fecha_inicio='2024-01-01',
    fecha_fin='2024-12-01',
    pais='Perú',
    departamento=None,  # None devuelve todos los departamentos
    municipio=None,
    as_frame=True
)
print(df.head())
```

### **Copernicus Forecast LATAM**

Endpoint de pronóstico climático para países de Latinoamérica basado en anomalías. Similar a `copernicus_forecast` pero adaptado a la estructura geográfica de LATAM. Incluye parámetros adicionales de `velocity` y `anomaly` para controlar el tipo de salida.

Al igual que en el forecast de México, si se hace una consulta con `fh` mayor a 6, a partir del mes 7 regresará el promedio de las anomalías históricas agregado al promedio histórico.

```python
fc_df = cli.copernicus_forecast_latam(
    nivel='departamento',  # nivel departamento o municipio
    fecha_entrenamiento='2025-11-01',
    variable=["maxtemp_c", "avgtemp_c"],
    fh=24,
    velocity=False,  # incluir velocidad de cambio
    anomaly=True,    # incluir anomalías
    pais='Colombia',
    departamento='Antioquia',  # si se coloca None, la api devuelve todos
    municipio=None,
    as_frame=True
)
print(fc_df.head())
```

#### Consulta a nivel municipio

```python
fc_df = cli.copernicus_forecast_latam(
    nivel='municipio',
    fecha_entrenamiento='2025-11-01',
    variable="avgtemp_c",
    fh=12,
    velocity=True,
    anomaly=True,
    pais='Chile',
    departamento='Metropolitana',
    municipio='Santiago',
    as_frame=True
)
print(fc_df.head())
```

**Parámetros específicos LATAM:**

| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| `pais` | `str` | País de Latinoamérica (ej: 'Colombia', 'Perú', 'Chile') |
| `departamento` | `str \| None` | División administrativa nivel 1 (opcional, None devuelve todos) |
| `municipio` | `str \| None` | División administrativa nivel 2 (opcional) |
| `velocity` | `bool` | Incluir velocidad de cambio en la respuesta |
| `anomaly` | `bool` | Incluir anomalías en la respuesta |

## Manejo de errores

Se propagan como `requests.HTTPError`.

```python
try:
    cli.inflacion("2020-01-01", "2020-01-05")
except requests.HTTPError as e:
    print(e.response.text)
```

## Requisitos

- Python ≥3.11
- `requests`
- `pandas`
- `numpy` (opcional, para `as_array=True`)

© 2025 Equipo Polydata — Uso interno.
