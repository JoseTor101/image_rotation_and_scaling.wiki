## Wiki del Proyecto

## Equipo
- Valeria Corrales Hoyos (vcorrales1@eafit.edu.co)
- Juan Andrés Montoya (jamontoya2@eafit.edu.co)
- José Alejandro Tordecilla (jatordeciz@eafit.edu.co)

## Resumen

Como equipo optamos por la metodología ágil **Scrum**, en el cual:
- El **Product Owner** es nuestro docente Edison Valencia.
- **Scrum Master**: Jose Tordecilla.
- **Weekly Meetings**: Se realizarán los martes.

## Estructura de Ramas en GitHub

Utilizamos la estrategia de **Git Flow**, la cual define la siguiente estructura de ramas:
- **`master`**: Contiene la versión estable del proyecto.
- **`develop`**: Rama de desarrollo donde se integran nuevas funcionalidades.
- **`feature/*`**: Ramas creadas para el desarrollo de nuevas características antes de fusionarlas en `develop`.

## Requerimientos

### Story Mapping
Para la construcción del backlog utilizamos el artefacto de **story mapping** para identificar los requerimientos más importantes.

![story_mapping](https://github.com/user-attachments/assets/13137b0f-bf03-4593-86b9-33619ad54ee8)

### Requisitos Funcionales
- [HU01] **Estado del arte** - Investigación y documentación sobre procesamiento de imágenes y gestión de memoria. [(Ver Issue)](https://github.com/JoseTor101/image_rotation_and_scaling/issues/1)
- [HU02] **Cargar imagen** - Permitir la carga de imágenes desde un archivo. [(Ver Issue)](https://github.com/JoseTor101/image_rotation_and_scaling/issues/2)
- [HU03] **Implementar rotación de imagen** - Aplicar rotación sobre el centro de la imagen utilizando interpolación bilineal. [(Ver Issue)](https://github.com/JoseTor101/image_rotation_and_scaling/issues/3)
- [HU04] **Escalar imagen** - Redimensionar la imagen manteniendo la proporción. [(Ver Issue)](https://github.com/JoseTor101/image_rotation_and_scaling/issues/4)
- [HU05] **Modo almacenamiento convencional** - Implementar la asignación de memoria mediante `new/delete`. [(Ver Issue)](https://github.com/JoseTor101/image_rotation_and_scaling/issues/5)
- [HU06] **Asignar memoria mediante Buddy System** - Implementar una gestión de memoria optimizada. [(Ver Issue)](https://github.com/JoseTor101/image_rotation_and_scaling/issues/6)
- [HU07] **Reporte del tiempo de procesamiento** - Medir el tiempo de ejecución de la rotación y escalado con `std::chrono`. [(Ver Issue)](https://github.com/JoseTor101/image_rotation_and_scaling/issues/7)
- [HU08] **Reporte del uso de memoria** - Medir el consumo de memoria con `mallinfo()` o `getrusage()`. [(Ver Issue)](https://github.com/JoseTor101/image_rotation_and_scaling/issues/8)
- [HU09] **Mostrar datos por consola** - Imprimir detalles sobre cada operación en la terminal. [(Ver Issue)](https://github.com/JoseTor101/image_rotation_and_scaling/issues/9)


### Requisitos No Funcionales
- Eficiencia en el uso de memoria y procesamiento.
- Salida de datos clara y detallada.
- Implementación modular y bien documentada.
- Manejo de errores.

## Sprints

El proyecto se desarrollará del **18 de marzo al 11 de abril**, dividiéndose en **tres sprints**:

### Sprint 1: 18 - 25 marzo
- Estudio del estado del arte.
- Exploración de herramientas y conceptos clave.

### Sprint 2: 26 marzo - 4 abril
- Implementación del núcleo del proyecto.
- Desarrollo del procesamiento de imágenes.
- Implementación del **Buddy System**.

### Sprint 3: 5 - 11 abril
- Refinamiento del núcleo.
- Estandarización de salidas esperadas.
- Comparación de rendimiento y memoria.
