# Clasificación de la Taxonomía de Elasticidad

> **Basado en:** *Elasticity in Cloud Computing: State of the Art and Research Challenges (Al-Dhuraibi et al., 2018)*.

Como parte del diseño de la solución para el Auto-Scaling Controller, a continuación se presenta la clasificación del sistema desarrollado según las dimensiones relevantes de la taxonomía de elasticidad.

---

### 1. Tipo y Dirección de Elasticidad (Type and Direction)
*   **Clasificación:** Elasticidad Horizontal (Scale-out / Scale-in).
*   **Justificación:** El controlador modifica la *cantidad* de recursos provisionados (número de instancias EC2 en el Auto Scaling Group) para absorber la demanda. Si la carga aumenta, hace *scale-out* (agrega instancias); si disminuye sostenidamente, hace *scale-in* (elimina instancias). No se realiza elasticidad vertical (cambio de tamaño de instancia).
*   **Imposición del reto:** El reto exigía explícitamente "focuses on horizontal scaling".

### 2. Recursos Escalados (Resources being scaled)
*   **Clasificación:** Infraestructura como Servicio (IaaS) - Máquinas Virtuales (Amazon EC2).
*   **Justificación:** El objeto de control sobre el cual actúa el controlador son las instancias EC2 que corren detrás de un balanceador de carga. 
*   **Imposición del reto:** El enunciado define que "The application will run on Amazon EC2 instances".

### 3. Alcance del Mecanismo (Scope of the elasticity mechanism)
*   **Clasificación:** Nivel de Aplicación (Application-level).
*   **Justificación:** Aunque manipula recursos IaaS, las decisiones del controlador se basan en métricas de la capa de aplicación (errores 5XX, Peticiones por Target, y Latencia P95) provistas por el Application Load Balancer. Escala la capa web de una aplicación específica, no la infraestructura genérica de un clúster entero de múltiples servicios.

### 4. Propósito del Mecanismo (Purpose of the mechanism)
*   **Clasificación:** Balanceo entre Rendimiento y Costo (Performance / Cost trade-off).
*   **Justificación:** El controlador busca evitar la degradación del servicio mediante la monitorización de la latencia (Performance) y, al mismo tiempo, reduce la capacidad de instancias a su límite mínimo posible durante periodos de carga baja para evitar sobre-provisionamiento (Costo).

### 5. Modo de Operación (Mode of operation)
*   **Clasificación:** Reactivo (Reactive).
*   **Justificación:** El controlador actúa en respuesta a eventos pasados que ya ocurrieron y fueron observados en la ventana de monitoreo (métricas de los últimos minutos). No utiliza algoritmos de Machine Learning ni pronósticos de series de tiempo para predecir (Predictive) la carga futura, sino que responde a condiciones observadas de umbrales rotos durante $N$ periodos consecutivos.

### 6. Método de Toma de Decisiones (Decision-making method)
*   **Clasificación:** Basado en Umbrales y Reglas (Rule-based / Threshold-based).
*   **Justificación:** La lógica implementada en `src/policy.py` utiliza un algoritmo determinista basado en umbrales estáticos (`HIGH_LOAD_THRESHOLD`, `LOW_LOAD_THRESHOLD`, latencia máxima, etc.). Si los promedios superan estos límites superiores o inferiores repetidamente, se dispara una regla condicional fija (`INCREASE_CAPACITY` o `REDUCE_CAPACITY`).

### 7. Arquitectura del Controlador (Controller architecture)
*   **Clasificación:** Centralizada (Centralized).
*   **Justificación:** Existe un único componente lógico (la función AWS Lambda) que recolecta todas las métricas globalmente y decide sobre el Auto Scaling Group global. Aunque la invocación puede darse concurrentemente, se utiliza un bloqueo optimista en DynamoDB (Lock) para garantizar que, en cualquier momento dado, el controlador actúe como un único cerebro (Single Point of Decision).

### 8. Alcance del Proveedor Cloud (Cloud-provider scope)
*   **Clasificación:** Nube Única (Single Cloud).
*   **Justificación:** El controlador está completamente acoplado al ecosistema de Amazon Web Services. Interactúa exclusivamente con AWS CloudWatch para la observabilidad y con AWS EC2 Auto Scaling para la actuación (provisión y terminación).
