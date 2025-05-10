## Arquitectura de la aplicación

### Diagrama de arquitectura

![Arquitectura Apps - Marco 1](https://github.com/user-attachments/assets/cc23e2cd-b4d5-4f8f-9d76-825ee429e653)

### Diagrama de contexto

![Arquitectura Apps - Diagrama de contexto](https://github.com/user-attachments/assets/b861c45f-592f-45cd-b66e-00b109c286e8)

### Diagrama de clases

![Clases](https://github.com/user-attachments/assets/13a76ce0-d059-4940-bef4-b2dfe52d780f)

### Diagrama de componentes

![Componentes](https://github.com/user-attachments/assets/c4ac9d4c-f87f-417b-8579-b54ac2b8c891)

### Diagrama de paquetes

![Paquetes](https://github.com/user-attachments/assets/60ec3153-8b1a-41c2-a1f3-4c757ddb6b07)

## Estrategia de pruebas

- [Estrategia](https://docs.google.com/document/d/1wCbXwYll5YlUlBj6UDtJOGkUsACY57r5/edit?usp=sharing&ouid=102525886413869954115&rtpof=true&sd=true)

## Retrospectiva Inception
![Retrospectiva - Móvil - W5](https://github.com/user-attachments/assets/b13ed53d-a539-480d-91ec-636dea30fd6a)

- [Tablero retrospectiva](https://miro.com/app/board/uXjVI81F0Zo=/)

## Retrospectiva estimación Sprint #1

<details>
<summary>Retrospectiva Sprint #1</summary>

### Burndown chart (Velocidad)
![image](https://github.com/user-attachments/assets/2dfd92ed-a161-4795-ab05-843b89052395)

### Reflexión 
Al observar el burndown chart correspondiente a este sprint, se puede apreciar que la velocidad del equipo se mantuvo alineada con la velocidad esperada, lo cual es un claro indicio de una planificación adecuada y de un compromiso sostenido por parte de todos los miembros del equipo. Esta consistencia en el ritmo de trabajo no solo refleja una buena capacidad de estimación y ejecución, sino también una comunicación fluida y una gestión efectiva de los impedimentos que pudieron haberse presentado.
Además, es importante mencionar que todas las historias de usuario previstas para el sprint 1 se cumplieron, lo que representa un avance tangible en el producto que se esta desarrollando y una buena planificación de la capacidad del equipo. 

</details>

# Micro optimizaciones
<details>
    <summary>Detalle Micro optimizaciones realizadas</summary>

## Resumen de cambios realizados
Se eliminaron todas las líneas de importación no utilizadas y el código comentado en diferentes clases del proyecto, con el fin de mejorar la legibilidad y reducir el “ruido” en el código base.

### Herramienta y metodología empleadas

- SonarLint: se utilizó esta extensión IDE para escanear de forma continua cada archivo del proyecto.

- Categorías de impacto: SonarLint clasifica sus recomendaciones en grupos según su criticidad y tipo de mejora (calidad de código, mantenibilidad, etc.).

### Alcance e impacto

* Archivos analizados: 6 archivos principales fueron afectados por las recomendaciones.

* Cambios aplicados: un total de 21 modificaciones sugeridas por SonarLint, abarcando:

- Eliminación de imports innecesarios.

- Limpieza de secciones de código comentado.

- Ajustes de formato y estructura para cumplir con estándares de estilo.

### Revisión adicional de concurrencia
Se evaluó la implementación de hilos múltiples en el consumo de datos desde la API, para garantizar que:

- El hilo principal de ejecución permanezca desbloqueado.

- Se ofrezca una experiencia de usuario más fluida y reactiva.

### Artefactos de soporte
Adjunto a este informe encontrará capturas de pantalla que muestran:

- Las recomendaciones detalladas de SonarLint.

![image](https://github.com/user-attachments/assets/47a700cf-65a1-4d21-bb8c-a4e20ad35518)

![image](https://github.com/user-attachments/assets/2d785985-6769-45f0-b0d8-54154924a01e)

![image](https://github.com/user-attachments/assets/c74279d0-1671-4f2b-a6e3-8793d3b7d52d)

![image](https://github.com/user-attachments/assets/931c6b1b-692c-4bf2-9b8c-4f3e1e529b9d)

![image](https://github.com/user-attachments/assets/f7d243ce-fd00-4f7b-93a4-4280bcf7df26)

![image](https://github.com/user-attachments/assets/123ee42b-ff40-48b0-9dfc-fc2241e71a5e)


</details>
