# SirejApp - Kotlin Multiplatform

## Integrantes del grupo

- Inti Francisco Padilla Castro
- Weymar Daygor Choque Taquichiri
- Porfidia Maturano Trigo
- Jorge Armando Postigo Barja
- Joseline Díaz Jiménez
- Carmen Verónica Rodríguez Vaca

## 1. Descripción del proyecto

SirejApp es una aplicación desarrollada con Kotlin
Multiplatform (KMP), orientada a la gestión de procesos
judiciales, compatible con Android e iOS.

El proyecto utiliza una arquitectura limpia, separando
las responsabilidades en las capas de dominio, datos
y presentación.

## 2. Tecnologías utilizadas

- Kotlin Multiplatform (KMP).
- Compose Multiplatform.
- Material 3.
- SQLDelight.
- SQLite.
- Koin.
- Ktor Client.
- Open-Meteo API.
- Gradle.
- Git y GitHub.

## 3. Opción seleccionada

### Opción 1: SQLDelight - Ampliación del modelo de datos

Se incorporó el campo `juezAsignado` al modelo de
procesos judiciales, con la finalidad de identificar
al juez asignado a cada proceso registrado.

El campo es opcional y, cuando no se proporciona
información, se establece el valor "Sin asignar".

## 4. Archivos modificados

| Archivo | Descripción de la modificación |
|---|---|
| JudicialCase.sq | Incorporación del campo en SQLite y actualización de INSERT y UPDATE. |
| JudicialCase.kt | Ampliación del modelo de dominio. |
| SqlDelightCaseRepository.kt | Registro, actualización y recuperación del nuevo campo. |
| CaseFormUiState.kt | Incorporación del campo al estado del formulario. |
| CaseFormViewModel.kt | Gestión del campo durante el registro y edición. |
| CaseFormScreen.kt | Incorporación de un campo de texto mediante Material 3. |
| CaseCard.kt | Visualización del juez asignado en el listado de procesos. |

## 5. Funcionalidades implementadas

- Registro del juez asignado a un proceso judicial.
- Edición del juez asignado.
- Visualización del juez en el listado principal.
- Almacenamiento persistente en SQLite.
- Asignación de un valor predeterminado cuando
  el campo se encuentra vacío.
