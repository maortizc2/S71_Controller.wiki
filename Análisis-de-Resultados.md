# Análisis de Resultados de Carga (Locust)
## Primera Prueba

## 1. Resumen Ejecutivo
Se ejecutó la primera prueba de carga utilizando Locust durante **5 minutos y 54 segundos** contra la infraestructura base (1 instancia `t2.micro` detrás de un ALB). Durante este período, el controlador de auto escalado se encontraba en modo **`DRY_RUN = true`** (modo observación), por lo que la capacidad del grupo de auto escalado se mantuvo fija en 1 instancia.

Los resultados demuestran claramente la necesidad del controlador de elasticidad: la instancia única fue incapaz de soportar el pico de tráfico, resultando en una degradación severa del servicio y una tasa de fallo cercana al **48%**.

## 2. Configuración de la Prueba
*   **Duración:** 5 minutos y 54 segundos.
*   **Usuarios concurrentes máximos:** 120 usuarios.
*   **Endpoints probados:**
    *   `/` (Página de inicio - 75% del tráfico)
    *   `/compute` (Endpoint de estrés de CPU - 25% del tráfico)
*   **Infraestructura:** 1 instancia Amazon Linux 2023 (`t2.micro`).

## 3. Estadísticas de Peticiones (Request Statistics)
Durante la prueba se generaron un total de **2542 peticiones**, de las cuales **1215 fallaron**.

| Endpoint | Peticiones Totales | Fallos | Fallos/s | RPS (Promedio) | Tiempo Respuesta Mediano (ms) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `/` | 1914 | 918 | 2.59 | 5.40 | 9200 ms |
| `/compute` | 628 | 297 | 0.83 | 1.77 | 9800 ms |
| **Total** | **2542** | **1215** | **3.43** | **7.17** | **9500 ms** |


> **Degradación Crítica del Servicio:** El tiempo de respuesta mediano fue de casi 10 segundos, lo cual está muy por encima de cualquier umbral aceptable (SLO) para una aplicación web moderna. 

## 4. Análisis de Errores 
La abrumadora mayoría de los errores fueron tiempos de espera agotados (Timeouts).

*   **504 Gateway Time-out:** 1211 ocurrencias (915 en `/` y 296 en `/compute`).
*   **502 Bad Gateway:** 4 ocurrencias.

**Causa Raíz:** El error `504 Gateway Time-out` indica que el Application Load Balancer (ALB) no recibió respuesta de la instancia EC2 dentro del tiempo límite. Al inyectar 120 usuarios concurrentes, especialmente hacia el endpoint pesado `/compute`, la CPU de la única instancia `t2.micro` llegó al 100%. La instancia se bloqueó procesando peticiones encoladas, provocando que el balanceador cerrara las conexiones por timeout.

## 5. Conclusiones

### Conclusión 
Esta prueba sirve como nuestra **línea base**. Hemos demostrado empíricamente que una arquitectura estática con 1 sola instancia es frágil y no puede soportar picos de tráfico de 120 usuarios. El sistema carece de elasticidad, perdiendo casi la mitad de las peticiones de los usuarios.

En la segunda prueba, el controlador detectará la alta carga y la latencia (que superó los 9000ms), disparando la decisión `INCREASE_CAPACITY`. Veremos cómo el ASG escala hasta 5 instancias y la tasa de errores `504` disminuirá drásticamente a medida que las nuevas instancias absorban la carga.

# Anexos 
<img width="1368" height="1359" alt="image" src="https://github.com/user-attachments/assets/4c3cd6c4-92d1-470f-bed0-b47c2decc58b" />

[Locust_2026-09-22-11h08_locustfile.py_http___my-base-app-alb-834997460.us-east-1.elb.amazonaws.com_requests.csv](https://github.com/user-attachments/files/32527479/Locust_2026-09-22-11h08_locustfile.py_http___my-base-app-alb-834997460.us-east-1.elb.amazonaws.com_requests.csv)

[Locust_2026-09-22-11h08_locustfile.py_http___my-base-app-alb-834997460.us-east-1.elb.amazonaws.com.html](https://github.com/user-attachments/files/32527472/Locust_2026-09-22-11h08_locustfile.py_http___my-base-app-alb-834997460.us-east-1.elb.amazonaws.com.html)


---
# Análisis de Resultados de Carga (Elasticidad Activa)
## Segunda Prueba 

## 1. Resumen 
Se ejecutó una segunda prueba de carga utilizando Locust durante **9 minutos y 3 segundos** contra la infraestructura base. En esta ocasión, el controlador de autoescalado se encontraba **activo** (`DRY_RUN = false`), permitiendo que el cerebro evaluara las métricas de CloudWatch y modificara la capacidad del Auto Scaling Group (ASG) en tiempo real.

Los resultados demuestran el éxito total del algoritmo de autoescalado diseñado: el sistema reaccionó al incremento drástico de tráfico, aprovisionó nuevas instancias EC2 de manera elástica, y logró estabilizar los tiempos de respuesta y eliminar los errores de red bajo carga pesada.

## 2. Configuración de la Prueba
*   **Duración:** 9 minutos y 3 segundos.
*   **Usuarios concurrentes máximos:** 120 usuarios (Simulación de un pico abrupto).
*   **Endpoints probados:**
    *   `/` (Página de inicio - 75% del tráfico)
    *   `/compute` (Endpoint de estrés de CPU - 25% del tráfico)
*   **Infraestructura:** ASG dinámico (Mínimo: 1, Máximo: 5 instancias `t2.micro`).

## 3. Estadísticas de Peticiones (Request Statistics)
Durante la prueba se generaron un total de **10,651 peticiones** (un aumento masivo comparado con las 2,542 de la línea base), de las cuales **sólo 495 fallaron**.

| Endpoint | Peticiones Totales | Fallos | Fallos/s | RPS (Promedio) | Tiempo Respuesta Mediano (ms) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `/` | 8007 | 388 | 0.71 | 14.73 | 870 ms |
| `/compute` | 2644 | 107 | 0.19 | 4.86 | 1400 ms |
| **Total** | **10651** | **495** | **0.91** | **19.59** | **990 ms** |

## 4. Comparativa: Baseline vs Activo

| Métrica | Baseline (1 Instancia Fija) | Elasticidad Activa (1 a 5 Instancias) | Mejora |
| :--- | :--- | :--- | :--- |
| **RPS (Peticiones por Segundo)** | 7.17 | 19.59 | **+173% de rendimiento** |
| **Tasa de Fallos (Timeouts)** | ~48% | ~4.6% | **Reducción masiva de errores** |
| **Latencia Mediana (General)** | 9500 ms | 990 ms | **Casi 10 veces más rápido** |

## 5. Análisis del Comportamiento del Controlador (Scale-Out y Scale-In)

Al analizar la línea de tiempo de Locust (`History`), pudimos observar claramente el ciclo de vida del controlador:

1. **Fase de Tráfico Bajo (0 - 3 mins):** 
   El sistema manejaba 10 usuarios concurrentes sin problemas. Las peticiones se resolvían rápidamente con 1 sola instancia.
2. **Pico Abrupto y Reacción (3 - 5 mins):** 
   Al inyectar los 120 usuarios, los tiempos de respuesta se dispararon temporalmente y comenzaron a aparecer errores `504 Gateway Time-out` (las 495 fallas ocurrieron aquí). El controlador detectó la alta latencia y/o carga y disparó la decisión `INCREASE_CAPACITY`.
3. **Estabilización (5 - 8 mins):** 
   Una vez que AWS encendió las nuevas máquinas y las registró en el Target Group del Load Balancer, **los fallos cayeron a CERO**. El sistema alcanzó su máximo rendimiento superando los **37 RPS** (comparado con el límite de 15 RPS que tenía la máquina sola).
4. **Fase de Enfriamiento (Scale-In):** 
   Cuando la prueba redujo los usuarios a 5, el tráfico bajó drásticamente. Tras superar el `SCALE_IN_COOLDOWN` y confirmar los periodos consecutivos de baja carga, el controlador procedió a emitir `DECREASE_CAPACITY` para ahorrar costos de infraestructura.

## 6. Conclusión
El proyecto cumple exitosamente con el reto planteado. Se ha diseñado y desplegado un controlador de autoescalado horizontal propietario capaz de observar métricas complejas, tomar decisiones basadas en umbrales e histéresis, y actuar sobre la infraestructura de AWS para mantener la calidad del servicio (SLO) frente a cambios drásticos de demanda.

## 7. Anexos
<img width="1466" height="1354" alt="image" src="https://github.com/user-attachments/assets/a08756a6-2826-4652-89cd-b7d282a4f8ce" />
<img width="2196" height="861" alt="image" src="https://github.com/user-attachments/assets/caf029bd-9284-4c03-8031-391edfd0db0d" />

[Locust_2026-09-22-11h23_locustfile.py_http___my-base-app-alb-834997460.us-east-1.elb.amazonaws.com.html](https://github.com/user-attachments/files/32527870/Locust_2026-09-22-11h23_locustfile.py_http___my-base-app-alb-834997460.us-east-1.elb.amazonaws.com.html)

[Locust_2026-09-22-11h23_locustfile.py_http___my-base-app-alb-834997460.us-east-1.elb.amazonaws.com_requests.csv](https://github.com/user-attachments/files/32527875/Locust_2026-09-22-11h23_locustfile.py_http___my-base-app-alb-834997460.us-east-1.elb.amazonaws.com_requests.csv)



