# Documentación

## Documentación de la API

## Modelo de datos

<img alt="image" src="https://github.com/user-attachments/assets/ef6836b8-b2c5-4acf-8213-2e3c10e3e156" />

## Diagrama de componentes

<img src="https://github.com/user-attachments/assets/14f22528-f51d-4a9d-8894-7e97f5003a2c" alt="Diagrama de componentes" style="max-width: 100%; height: auto; border-radius: 10px;" />

## Diagrama de flujo de procesos

flowchart LR
    %% ==== ENTIDADES PRINCIPALES ====
    A[Cliente] -->|Carga un video| B[FastAPI]
    A -->|Consulta estado| B
    
    %% ==== COLA DE MENSAJES ====
    B -->|Encola tarea| C[Cola de Mensajes Redis]
    C -->|Entrega tarea| D[Worker Asincrono Celery]
    
    %% ==== PROCESAMIENTO ====
    D -->|Accede al archivo| E[Almacenamiento de Archivos]
    D -->|Actualiza estado a procesado| F[Base de Datos PostgreSQL]
    
    %% ==== CONSULTAS ====
    B -->|Lee estado actual| F
    F -->|Devuelve resultado| B
    B -->|Responde al cliente| A
    
    %% ==== AGRUPACIÓN VISUAL ====
    subgraph Sistema
        B
        C
        D
        E
        F
    end
    
    %% ==== CLASES DE ESTILO ====
    classDef process fill:#c3e6cb,stroke:#2e7d32,stroke-width:1px;
    classDef data fill:#b3e5fc,stroke:#0277bd,stroke-width:1px;
    classDef user fill:#fff9c4,stroke:#fbc02d,stroke-width:1px;
    
    class A user;
    class B,C,D process;
    class E,F data;


## Despliegue

## Reporte de análisis de SonarQube