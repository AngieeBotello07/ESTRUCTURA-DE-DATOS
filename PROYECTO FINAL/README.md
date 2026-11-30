# 🚀 Proyecto Integrador de Cierre de Curso: Mini-Buscador de Productos con Duelo de Búsquedas en Java

> **📌 PRÁCTICA FINAL DE CIERRE DE CURSO — UNIDAD 6: MÉTODOS DE BÚSQUEDA (TABLAS HASH)**

---

## 🏛️ Datos Institucionales y de Cátedra

* **Institución:** Instituto Tecnológico Superior de Xalapa (ITSX) — Tecnológico Nacional de México
* **Carrera:** Ingeniería en Sistemas Computacionales (ISC)
* **Asignatura:** AED-1026 Estructura de Datos (Sistema Sabatino)
* **Semestre y Grupo:** 3° Semestre — Grupo `"B"`
* **Docente Titular de la Cátedra:** **Ing. Víctor Hugo Vásquez Herrera**
* **Tipo de Evaluación:** Proyecto Integrador en Clase (Cierre de Curso — Unidad 6)

### 👥 Auditoría y Práctica de los Alumnos (Bajo la Cátedra del Ing. Víctor Hugo Vásquez Herrera)

Este repositorio y su implementación en Java fueron desarrollados, probados y auditados colaborativamente por los estudiantes:

1. **Óscar Lozada Vargas** 
2. **María Fátima Sánchez Landa** 
3. **María de los Angeles Rocha Botello** 

---

## 🎯 Objetivo del Proyecto

Aplicar los fundamentos de **Tablas Hash** y **Exploración Lineal (*Linear Probing*)** completando el código base en Java sobre arreglos estáticos tradicionales (`Producto[]`), sin utilizar `HashMap`, `Hashtable` ni librerías integradas de búsqueda, para medir y comparar su velocidad real en nanosegundos (`System.nanoTime()`) frente a la **Búsqueda Secuencial** y la **Búsqueda Binaria** sobre un catálogo de **10,000 productos**.

---

## 📂 Estructura del Proyecto

```text
├── Producto.java    # Clase modelo con atributos codigo, nombre y precio
├── TablaHash.java   # Implementación de Tabla Hash (TAM = 15013) y Exploración Lineal (TODO 1, 2 y 3)
└── Main.java        # Menú interactivo, Búsqueda Secuencial, Binaria y Duelo de Velocidad (TODO 4, 5 y 6)
```

---

---
## 🚀 Instrucciones de Compilación y Ejecución

**Requisitos previos**

Tener instalado el Java Development Kit (JDK 8 o superior).

**Pasos desde la Terminal**
Clonar o descargar los archivos del repositorio en una misma carpeta.

**Compilar el archivo fuente:**
```

[(https://github.com/AngieeBotello07/ESTRUCTURA-DE-DATOS/tree/main/B%C3%9ASQUEDA%20POR%20FUNCIONES%20HASH)](https://github.com/AngieeBotello07/ESTRUCTURA-DE-DATOS/tree/main/PROYECTO%20FINAL)
Ejecutar el programa:
java BusquedaHashPractica

---
## ⚙️ Bloques Implementados (`// TODO`)

### 1. En `TablaHash.java`
* **`TODO 1` (`funcionHash`):** Cálculo de índice mediante aritmética modular segura `Math.abs(codigo) % TAM`.
* **`TODO 2` (`insertar`):** Manejo de colisiones por **Exploración Lineal** con avance circular `indice = (indice + 1) % TAM` y conteo exacto de colisiones (`totalColisiones`).
* **`TODO 3` (`buscar`):** Localización directa recalculando el índice hash y avanzando circularmente hasta encontrar el código o topar con `null` (con control `intentos < TAM` para evitar ciclos infinitos).

### 2. En `Main.java`
* **`TODO 4` (`busquedaSecuencial`):** Recorrido lineal $O(n)$ sobre `Producto[]`.
* **`TODO 5` (`busquedaBinaria`):** Búsqueda dicotómica $O(\log n)$ aprovechando que los códigos generados son estrictamente crecientes.
* **`TODO 6` (Duelo de Velocidad - Opción 3):** Medición comparativa en nanosegundos mediante `System.nanoTime()` para los tres métodos de búsqueda.

---

## 📊 Análisis de Defensa en Clase (`TAM = 15013` vs `TAM = 10007`)

| Métrica | `TAM = 15013` (Óptimo) | `TAM = 10007` (Estrés) |
| :--- | :--- | :--- |
| **Productos almacenados ($N$)** | `10,000` | `10,000` |
| **Factor de carga ($\alpha = N / \text{TAM}$)** | `0.666` (66.6% ocupación) | `0.9993` (99.93% ocupación) |
| **Espacios libres** | `5,013` celdas disponibles | Solo `7` celdas disponibles |
| **Comportamiento** | Dispersión uniforme, acceso promedio $O(1)$ | *Agrupamiento primario* severo, las colisiones se disparan y el tiempo degrada hacia $O(n)$ |

---

## ▶️ Ejecución

```bash
javac Producto.java TablaHash.java Main.java
java Main
```

---
*Proyecto elaborado como cierre oficial de la materia **AED-1026 Estructura de Datos** bajo la dirección académica del **Ing. Víctor Hugo Vásquez Herrera** — ITSX, Noviembre 2026.*
