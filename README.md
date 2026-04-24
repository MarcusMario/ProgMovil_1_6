# Ejercicio 6 - Aplicación Android (Detalle de Libro)

## Descripción

Aplicación desarrollada en Android Studio que muestra la información detallada de un libro, incluyendo imagen principal, portada, título, idioma, descripción y opciones de interacción mediante botones.

El diseño está implementado utilizando `ConstraintLayout` dentro de un `NestedScrollView`, permitiendo una interfaz adaptable y desplazable.

---

## Características

* Visualización de imagen principal (banner)
* Portada del libro con estilo personalizado
* Información del libro:

  * Título
  * Idioma
  * Descripción
* Botones de compra:

  * eBook
  * Versión física
* Sección de acciones:

  * Categoría
  * Relacionados
  * Editorial
* Uso de íconos vectoriales (Material Icons)

<img width="271" height="607" alt="image" src="https://github.com/user-attachments/assets/5b08dcd8-46e3-4a7b-b5e2-28bdbe8618eb" />


---

## Tecnologías utilizadas

* Kotlin
* Android Studio
* ConstraintLayout
* ViewBinding
* Material Components

---

## Estructura del proyecto

```
app/
 └── src/
     └── main/
         ├── java/mx/unam/
         │    └── MainActivity.kt
         ├── res/
         │    ├── layout/
         │    │    └── activity_main.xml
         │    ├── drawable/
         │    │    ├── libreria.png
         │    │    ├── libreria_img1.png
         │    │    ├── ic_baseline_description_24.xml
         │    │    ├── ic_baseline_groups_2_24.xml
         │    │    └── myrect.xml
         │    ├── values/
         │    │    ├── strings.xml
         │    │    └── themes.xml
         └── AndroidManifest.xml
```

---

## Configuración importante

### ViewBinding

Activado en `build.gradle.kts`:

```kotlin
buildFeatures {
    viewBinding = true
}
```

---

### Dependencias necesarias

```kotlin
implementation("androidx.constraintlayout:constraintlayout:2.1.4")
implementation("com.google.android.material:material:1.11.0")
```

---

### Tema de la aplicación

Es necesario utilizar un tema compatible con Material Components:

```xml
<style name="Theme.Laboratorio_6" parent="Theme.MaterialComponents.DayNight.NoActionBar"/>
```

---

## MainActivity

Uso de ViewBinding para manejar la interfaz:

```kotlin
private lateinit var binding: ActivityMainBinding

override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    binding = ActivityMainBinding.inflate(layoutInflater)
    setContentView(binding.root)
}
```

---

## Recursos utilizados

### Drawables

* `libreria.png` → Imagen principal
* `libreria_img1.png` → Portada del libro
* `ic_baseline_description_24.xml` → Icono de descripción
* `ic_baseline_groups_2_24.xml` → Icono de grupo
* `myrect.xml` → Fondo con bordes redondeados

---

### Strings

Definidos en `strings.xml` para mantener buenas prácticas.

---

## Conclusión

Este laboratorio permite comprender:

* Uso de layouts complejos con ConstraintLayout
* Manejo de recursos en Android (strings, drawables)
* Implementación de Material Components
* Uso de ViewBinding para mejorar la interacción con la UI

---

