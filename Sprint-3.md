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
Funcionalidades que se incluyeron en el perfilamiento:
- Consultar catálogo de álbumes: Ver lista de álbumes disponibles
- Consultar información de un álbum: Ver detalles de un álbum específico 
- Consultar catálogo de artistas: Ver lista de artistas disponibles   
- Consultar información de un artista: Ver detalle de un artista           
- Consultar catálogo de coleccionistas: Ver lista de coleccionistas         
- Consultar información de un coleccionista: Ver detalle de un coleccionista     
- Consultar catálogo de premios: Ver lista de premios                
- Agregar un premio a un artista: sociar un premio a un artista

Se adjuntan las evidencias de perfilamiento de la aplicación donde se evidencian varios factores durante la ejecución de la aplicación.
Perfilamiento sin caché:
![Sin Cache](https://github.com/user-attachments/assets/72d158c9-eac3-4c02-8e0f-b9e59c206644)

En esta imagen se puede evidenciar que los picos verdes en CPU son un poco más altos en cada una de las interacciones marcadas de color rosa en la parte superior de la gráfica con un circulo. 

Una vez inicia el caché el consumo se evidencia mucho más bajo en las tareas ejecutadas por la aplicación siguiendo un flujo similar al de la primera gráfica.

![Con cache](https://github.com/user-attachments/assets/5108d678-05b5-4ccc-825a-01a006c68ef2)

Las sombras grises detrás de la ejecución de aplicación hace referencia a otros procesos del dispositivo mientras se realiza la ejecución de la aplicación. La línea discontinua al 50 % marca un umbral visual: todos los picos de CPU siguen por debajo de él, lo que indica que la aplicación no está saturando la CPU principal.

En cuanto al consumo de memoria, tendencia general la gráfica apilada muestra varios segmentos (Java heap, Native heap, Graphics, Code, otros). Como  punto de liberación a mitad de la captura se ve una caída brusca de ~30 MB: corresponde a una recolección de basura (GC) que liberó objetos en memoria.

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
- Se creo base de datos local

![image](https://github.com/user-attachments/assets/cd8ad6cc-e5dc-4fd3-b25e-0f7e9e757bca)

###  2. Separación de capas con Clean Architecture
- Se definieron las capas: `data`, `domain` y `presentation`.
- Se agregaron mappers para convertir datos entre capas.

![image](https://github.com/user-attachments/assets/dfc5eabb-ea17-46e4-a67f-0702720824b4)


###  3. Sincronización cache–API 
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

# Prevención de ANR's y mejorar accesibilidad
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

![MapaDeInterfaces](https://github.com/user-attachments/assets/6b9fef10-33bc-442b-abd6-26d31bbb21a9)

![image](https://github.com/user-attachments/assets/bc15dd84-af86-49cd-aad6-d6f8e19d2a3f)

https://github.com/user-attachments/assets/5e67ed66-e139-4595-bad8-ff5de5b8c705

Problemas de accesibilidad:

![image](https://github.com/user-attachments/assets/12c46f79-1a9c-4fd1-9ab9-a40ec526105d)

![image](https://github.com/user-attachments/assets/0a938fe8-3170-482a-a64b-0da37eb34f7c)

![image](https://github.com/user-attachments/assets/d11e0989-5db2-4255-a59e-4b5ecd0e84b1)

![image](https://github.com/user-attachments/assets/ecd01232-faee-432e-b7dd-5f170abb7d84)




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

<details>
    <summary>Acciones desarrolladas para mejorar accesibilidad</summary>

## Buenas Prácticas Implementadas

### 1. Altura mínima táctil de los elementos interactivos
- **Descripción**: Se aseguró que todos los elementos interactivos como botones, campos de texto y selectores tengan una altura mínima de **48dp**, según lo recomendado por las pautas de accesibilidad de Android.
- **Beneficio**: Esto mejora la experiencia de usuarios con movilidad reducida o dificultades para interactuar con pantallas táctiles, facilitando su manipulación sin errores.

---

### 2. Contraste adecuado de colores
- **Descripción**: Se garantizó que todos los textos y elementos visuales tengan un **contraste mínimo de 3:1** respecto al fondo, especialmente para textos pequeños y elementos importantes.
- **Beneficio**: Asegura la legibilidad para personas con baja visión o deficiencias visuales como el daltonismo, mejorando la comprensión del contenido.

---

### 3. Uso de descripciones de contenido (`contentDescription`)
- **Descripción**: Todos los elementos visuales no textuales, como íconos, imágenes decorativas y botones, cuentan con un atributo `contentDescription`.
- **Beneficio**: Permite que lectores de pantalla describan adecuadamente los elementos, brindando contexto a usuarios con discapacidad visual.

---

</details>