# Diagrama de despliegue

<img src="https://github.com/user-attachments/assets/d3afa459-f3ad-4eb7-a786-7df750e1f88a" style="max-width:100%; height:auto;" alt="imagen" />

La arquitectura propuesta despliega la aplicación en Amazon Web Services (AWS) dentro de una VPC que integra los servicios requeridos para la escalabilidad de la capa web.
El tráfico proveniente de los clientes (usuarios o Postman) llega al Application Load Balancer (ALB), que distribuye las solicitudes hacia un Auto Scaling Group con hasta tres instancias EC2 configuradas con Nginx y FastAPI, garantizando la disponibilidad y el balanceo de carga de la API REST.

Los archivos de video se almacenan en Amazon S3, reemplazando el uso de NFS y permitiendo un acceso escalable y de bajo costo. El procesamiento asíncrono de videos se maneja mediante una instancia EC2 Worker con Redis, que actúa como cola de mensajes para coordinar tareas entre los web servers y el worker.

La capa de datos está soportada por Amazon RDS (PostgreSQL), que almacena la información de usuarios, videos y votos. El monitoreo y la gestión del escalamiento automático se realizan a través de Amazon CloudWatch, que recopila métricas de las instancias EC2 y ajusta la capacidad del Auto Scaling Group según la demanda.

En conjunto, esta arquitectura garantiza escalabilidad, balanceo de carga, procesamiento asíncrono y almacenamiento distribuido, cumpliendo con los requerimientos establecidos para la Entrega 3 del proyecto.

# Migración de almacenamiento local a AWS S3

## 🎯 1. Objetivo

Reemplazar el sistema de archivos local (NFS) por **Amazon S3** para almacenar videos subidos y procesados por el sistema.  
Beneficios principales:
- Escalabilidad y disponibilidad mejoradas.
- Eliminación de dependencias locales.
- Integración directa con los workers Celery distribuidos.

---

## 2. Cambios implementados

### a. Nuevo módulo de utilidades `src/utils/s3_utils.py`

Se creó un módulo centralizado para interactuar con AWS S3 usando `boto3`.

**Funciones principales:**
```python
upload_to_s3(local_path, s3_key)
download_from_s3(s3_key, local_path)
delete_from_s3(s3_key)
