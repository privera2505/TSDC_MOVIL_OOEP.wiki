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

# Prevención de ANR's
<details>
    <summary>Acciones desarrolladas para evitar ANR's</summary>

## Análisis de ANR con Firebase Test Lab

**Objetivo**  
Utilizar Firebase Test Lab para detectar y prevenir errores de **ANR** (Application Not Responding) en la aplicación móvil.

---

### Herramienta empleada  
- **Firebase Test Lab**: plataforma de pruebas automatizadas que permite subir la APK y ejecutar tests en dispositivos reales y emuladores.

---

### Metodología  
1. Se carga el **APK** en Test Lab.  
2. Se ejecutan pruebas **Robo** e **instrumentadas** para cubrir todos los flujos de uso.  
3. Se analizan los informes generados para identificar posibles ANR y cuellos de botella.

---

### Resultados obtenidos  
Firebase Test Lab produce los siguientes artefactos por ejecución:

- **Gráfico de rastreo**  
- **Problemas encontrados** durante las pruebas (excepciones, errores críticos)  
- **Registros (logs)** detallados de la ejecución  
- **Capturas de pantalla** de los distintos flujos  
- **Videos** de interacción generados por el “Ripper”  
- **Métricas de rendimiento** (CPU, memoria, tiempos de respuesta)  
- **Puntos de mejora en accesibilidad**, con recomendaciones para optimizar la experiencia de usuarios con necesidades especiales  

---

### Beneficios clave  
- Prevención temprana de ANR antes de la publicación.  
- Detección automática de regresiones en flujos críticos.  
- Artefactos visuales y métricos que facilitan la corrección y la mejora continua.

![image](https://github.com/user-attachments/assets/2d19e0c9-9e93-4957-b252-9e4e5eaa5860)

![image](https://github.com/user-attachments/assets/6a15472a-846c-4905-a92d-54110a54e45c)

https://github.com/user-attachments/assets/c575f8c3-2fd7-4977-9154-4f532d5a7db5

![image](https://github.com/user-attachments/assets/2dcdc96e-5d5a-451e-bf43-2348ed91e577)

![image](https://github.com/user-attachments/assets/f1a471fc-1772-4386-a8f2-43aa6864e7f6)



## Estrategia de consumo concurrente con Kotlin Coroutines

**Objetivo**  
Evitar el bloqueo del hilo principal al realizar llamadas de red, garantizando una interfaz fluida y libre de ANR.

---

### Implementación

1. **Scope ligado al ciclo de vida**  
   - Se utiliza `viewModelScope` (o `lifecycleScope` en Activities/Fragments) para lanzar corrutinas que se cancelan automáticamente cuando el componente se destruye:
     ```kotlin
     viewModelScope.launch {
         // Trabajo en segundo plano
     }
     ```

2. **Dispatcher especializado para E/S**  
   - Todas las operaciones de red se ejecutan en `Dispatchers.IO`, optimizado para llamadas de entrada/salida:
     ```kotlin
     viewModelScope.launch(Dispatchers.IO) {
         val resultado = apiService.fetchData()
         // Procesamiento de la respuesta
     }
     ```
   - Con este enfoque, el hilo principal permanece libre y no se bloquea durante la ejecución de la petición.

---

### Beneficios

- **UI reactiva**: el hilo principal nunca se ve comprometido, evitando ANR y manteniendo transiciones y animaciones fluidas.  
- **Manejo automático de cancelaciones**: al usar `viewModelScope`, las corrutinas se cancelan cuando el ViewModel deja de existir, previniendo fugas de memoria.  
- **Simplicidad y claridad**: separar el contexto de ejecución (`Dispatcher.IO`) del hilo de presentación (`Dispatcher.Main`) facilita la lectura y el mantenimiento del código.  


</details>

# Buenas prácticas para consumo de memoria
<details>
    <summary>Acciones desarrolladas para optimizar el consumo de memoria</summary>

## **Objetivo**  
Optimizar la app **Vinilos** integrando una capa de persistencia local mediante **Room**, sincronizada con datos obtenidos desde la API REST (Retrofit), usando una arquitectura limpia y moderna soportada por **Hilt** para la inyección de dependencias.

## Cambios Realizados

###  1. Integración de Room para almacenamiento local
- Se crearon entidades
- Se implementaron DAOs con métodos de acceso a datos.
- Se crearon clases de relación


![image](https://github.com/user-attachments/assets/cd8ad6cc-e5dc-4fd3-b25e-0f7e9e757bca)

###  2. Separación de capas con Clean Architecture
- Se definieron las capas: `data`, `domain` y `presentation`.
- Se agregaron mappers para convertir datos entre capas.
- Se creo base de datos local

![image](https://github.com/user-attachments/assets/3d957939-fa14-4d40-bae5-10fbd31fb225)

###  3. Sincronización cache–API en `AlbumRepository`
- Se implementa estrategia "cache first, network fallback":
- Se usa Room si hay datos locales.
- Se consulta la API solo si es necesario, luego cachea.

![image](https://github.com/user-attachments/assets/432de607-22bd-404e-951e-ff47334690e4)


## Beneficios Obtenidos

| Rendimiento          | Menor tiempo de carga al evitar llamadas innecesarias a la red. |

| Modo offline         | Soporte a uso sin conexión.                                     |

| Mantenibilidad       | Código modular y fácil de testear.                              |

| Uso eficiente de red | Reducción de consumo de datos.                                  |

</details>