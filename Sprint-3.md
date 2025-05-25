## Arquitectura de la aplicación

### Diagrama de arquitectura

![Arquitectura Apps - Marco 1](https://github.com/user-attachments/assets/cc23e2cd-b4d5-4f8f-9d76-825ee429e653)

### Diagrama de contexto

![Arquitectura Apps - Diagrama de contexto](https://github.com/user-attachments/assets/b861c45f-592f-45cd-b66e-00b109c286e8)

### Diagrama de clases

![Arquitectura Apps - Diagrama de clases (2)](https://github.com/user-attachments/assets/4c48dda3-1716-4c6b-8419-c34e971ae97a)

### Diagrama de componentes

![Arquitectura Apps - Diagrama de componentes](https://github.com/user-attachments/assets/b3c3d549-ad9f-4127-b811-12a351de88c2)

### Diagrama de paquetes

![Arquitectura Apps - Diagrama de paquetes (2)](https://github.com/user-attachments/assets/f05bab72-ce7b-4591-98fa-66123c186bc0)

## Estrategia de pruebas

- [Estrategia](https://docs.google.com/document/d/1zkCl3SkB2goouLqryrXAIMd8NIvxeUEX/edit)

## Retrospectiva Sprint 2
![Retrospectiva - Movil - W6](https://github.com/user-attachments/assets/f3b2aab5-b153-453c-970b-674275cc6338)


- [Tablero retrospectiva](https://miro.com/app/board/uXjVI25ekq0=/)

## Retrospectiva estimación Sprint #2

<details>
<summary>Retrospectiva Sprint #2</summary>

### Burndown chart (Velocidad)
![image](https://github.com/user-attachments/assets/8031ec6f-aa21-446d-a39c-b123a7d7a4a5)

### Reflexión 
Al observar el burndown chart correspondiente a este sprint, se puede apreciar que la velocidad del equipo se mantuvo alineada con la velocidad esperada, lo cual es un claro indicio de una planificación adecuada y de un compromiso sostenido por parte de todos los miembros del equipo. Esta consistencia en el ritmo de trabajo no solo refleja una buena capacidad de estimación y ejecución, sino también una comunicación fluida y una gestión efectiva de los impedimentos que pudieron haberse presentado.
Además, es importante mencionar que todas las historias de usuario previstas para el sprint 1 se cumplieron, lo que representa un avance tangible en el producto que se esta desarrollando y una buena planificación de la capacidad del equipo. 

</details>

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

* Archivos analizados: 5 archivos principales fueron afectados por las recomendaciones.

* Cambios aplicados: un total de 12 modificaciones sugeridas por SonarLint, abarcando:

- Eliminación de imports innecesarios.

- Limpieza de secciones de código comentado.

### Revisión adicional de concurrencia
Se evaluó la implementación de hilos múltiples en el consumo de datos desde la API, para garantizar que:

- El hilo principal de ejecución permanezca desbloqueado.

- Se ofrezca una experiencia de usuario más fluida y reactiva.

### Artefactos de soporte
Adjunto a este informe encontrará capturas de pantalla que muestran:

- Las recomendaciones detalladas de SonarLint.

![image](https://github.com/user-attachments/assets/ea0be02a-e4fd-420d-9f91-6f87555e712a)


</details>

<details>
    <summary>Perfilamiento de la aplicación</summary>


</details>