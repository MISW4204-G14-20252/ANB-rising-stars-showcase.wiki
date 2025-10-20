# Documentación

## Documentación de la API

## Modelo de datos

<img alt="image" src="https://github.com/user-attachments/assets/ef6836b8-b2c5-4acf-8213-2e3c10e3e156" />

## Diagrama de componentes

<img src="https://github.com/user-attachments/assets/14f22528-f51d-4a9d-8894-7e97f5003a2c" alt="Diagrama de componentes" style="max-width: 100%; height: auto; border-radius: 10px;" />

## Diagrama de flujo de procesos

<img alt="image" src="https://github.com/user-attachments/assets/015f15ad-1062-4707-9d7b-9191dee80fe0" />


## Despliegue

La información y pasos a seguir para desplegar la aplicación se encuentran en el archivo README del repositorio.

## Reporte de análisis de SonarQube

## Pruebas de Carga

En la carpeta `docs` del repositorio se encuentra el archivo **`LoadTest.jmx`**, el cual contiene la configuración completa del plan de pruebas en **Apache JMeter**.  
Este archivo define todos los **Thread Groups**, **HTTP Samplers**, **Header Managers**, **Post Processors** y **Listeners** necesarios para ejecutar pruebas de carga sobre los distintos endpoints expuestos por la aplicación.

Para el presente análisis se seleccionó el **endpoint de carga de videos (`/api/videos/upload`)**, dado que es el más exigente en términos de uso de recursos y el que potencialmente puede generar **cuellos de botella** a nivel de red, procesamiento de archivos y acceso a disco.

---

### Configuración de la prueba

- **Número de hilos (usuarios simultáneos):** 22  
- **Tiempo de ramp-up:** 20 segundos  
- **Duración:** hasta completar todas las solicitudes configuradas  
- **Tipo de contenido:** `multipart/form-data` (subida de video y metadatos como el título)  
- **Autenticación:** mediante token JWT extraído dinámicamente tras el login  
- **Archivo cargado:** video MP4 de prueba (≈ 3 MB)  
- **Servidor:** `localhost:8000` (FastAPI + PostgreSQL + Redis)  
- **Equipo de prueba:**  
  - **Procesador:** Intel Core i9-12900  
  - **Memoria RAM:** 32 GB  
  - **Sistema operativo:** Windows 11  

---

### Resultados obtenidos

| Métrica | Valor |
|:--|:--|
| **Número total de muestras (Requests)** | 22 |
| **Tiempo promedio de respuesta (Average)** | 499 ms |
| **Tiempo mínimo (Min)** | 349 ms |
| **Tiempo máximo (Max)** | 532 ms |
| **Desviación estándar (Std Dev)** | 52.62 ms |
| **Tasa de error (Error %)** | 0.00 % |
| **Throughput (Tasa de procesamiento)** | 3.6 solicitudes/minuto |
| **Ancho de banda recibido (KB/sec)** | 0.0 |
| **Ancho de banda enviado (KB/sec)** | 10,767.85 |

---

### Interpretación de los resultados

Los resultados muestran un **comportamiento estable y consistente** durante la ejecución de las 22 solicitudes concurrentes.  
El **tiempo promedio de respuesta de 499 ms** es adecuado para un endpoint de carga de archivos de varios megabytes, indicando que el backend gestiona correctamente el procesamiento y almacenamiento de los videos.

El **Error % = 0.00%** confirma que todas las peticiones fueron procesadas exitosamente, sin fallos en autenticación, carga ni en la comunicación con la base de datos o el almacenamiento.  
La **desviación estándar de 52.62 ms** refleja una variabilidad baja, lo cual demuestra una buena **estabilidad temporal** del sistema bajo carga moderada.

Sin embargo, el **Throughput de 3.6/min** sugiere que el sistema podría alcanzar su límite de concurrencia si el número de usuarios simultáneos se incrementa significativamente.  
Este valor indica que, en promedio, el servidor procesó una solicitud de subida cada ~16 segundos, principalmente limitado por el tamaño del archivo y la latencia de escritura.

---

### Posibles cuellos de botella

1. **I/O del sistema de archivos:** el tiempo de escritura de los videos en disco o almacenamiento externo puede limitar el rendimiento cuando se incrementa la concurrencia.  
2. **Uso intensivo de CPU en el procesamiento de multipart/form-data.**  
3. **Latencia asociada a la base de datos**, especialmente si se guarda metadata del video (título, usuario, timestamps) sin índices optimizados.  

---

### Recomendaciones y mejoras propuestas

- Aplicar **balanceo de carga** con múltiples instancias del servicio FastAPI si se esperan picos altos de concurrencia.  
- Optimizar la **configuración del almacenamiento** (uso de SSD, buckets S3 o almacenamiento distribuido).  
- Monitorear el **uso de CPU y memoria** para mantenerlos por debajo del 80%, conforme a los criterios de estabilidad del sistema.  





## Video de Sustentación