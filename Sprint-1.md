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

## Pruebas de carga

En la carpeta docs del repositorio, se encuentra el archivo LoadTest.jmx que posee toda la estructura necesaria para poder ejecutar las pruebas de carga en casa uno de los endpoints que posee la aplicación. Para este análisis sólo se tomará en consideración el endpoint de cargar videos ya que este es el más pesado y el que más cuellos de botella podría llegar a ocasionar. Para este, se tomó un un número de hilos de 22 y tiempo de ramp-up de 20 segundos. El resumen del reporte dado por JMeter se puede apreciar a continuación:


<img alt="image" src="https://github.com/user-attachments/assets/67728345-8932-44de-aa8b-333603a4c0ac" />

## Video de Sustentación