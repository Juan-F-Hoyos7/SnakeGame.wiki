# Reporte de Pruebas y Calidad de Código (Snake Project)

> **Estado del Proyecto:** Estable / Blindado con Diseño Defensivo  
> **Tecnologías:** Java 17, JUnit 5, JDBC, SQLite (`snake_ranking.db`)

---

## Resumen Ejecutivo de Pruebas

| Clase Evaluada | Total Pruebas | Exitosas | Fallidas | Tipo de Validación |
| :--- | :---: | :---: | :---: | :--- |
| **`SerpienteTest`** | 8 | 5 | 3 | Lógica, Movimiento y Restricciones |
| **`SnakeControllerTest`** | 7 | 4 | 3 | Controlador, Colisiones y Estados |
| **`GestorRankingTest`** | 6 | 4 | 2 | Gestión de Datos y Ranking |
| **`persistenciaTests`** | 2 | 2 | 0 | Conexión BD y Seguridad DAO |
| **Total General** | **23** | **15** | **8** | **Cobertura Integral y Rigurosidad** |

---

## 1. Pruebas de la Clase `SerpienteTest`
Se evaluaron 8 casos de prueba en total (5 exitosos y 3 con fallo), validando la creación inicial de la serpiente, su desplazamiento en el plano, el crecimiento y las restricciones lógicas de movimiento.

> **Evidencia de ejecución (`SerpienteTest`):**

<img width="1917" height="500" alt="image" src="https://github.com/user-attachments/assets/67c55dd2-6a84-479e-baa0-3e57d2415631" />

---

## 2. Pruebas de la Clase `SnakeControllerTest`
Se ejecutaron 7 casos de prueba en total (4 exitosos y 3 con fallo controlado), comprobando la inicialización del controlador, el ciclo de vida del juego, la detección de colisiones con los bordes y el manejo de estados.

> **Evidencia de ejecución (`SnakeControllerTest`):**

<img width="1917" height="500" alt="image" src="https://github.com/user-attachments/assets/d8c5ba1a-7ea2-4324-b801-669793e11a75" />

---

## 3. Pruebas de la Clase `GestorRankingTest`
Se validaron 6 casos de prueba en total (4 exitosos y 2 con fallo) enfocados en el registro seguro de puntuaciones, la recuperación ordenada del ranking y el tratamiento defensivo ante nulos.

> **Evidencia de ejecución (`GestorRankingTest`):**

<img width="1917" height="500" alt="image" src="https://github.com/user-attachments/assets/d604396b-2b88-4802-bf0d-fb530fa6b320" />

---

## 4. Pruebas de Integración y Persistencia (`persistenciaTests`)
Garantizan la estabilidad del almacenamiento local mediante SQLite, asegurando conexiones limpias y transacciones DAO seguras.

* **Clases evaluadas:** `ConexionBDTest`, `PuntuacionDaoImplTest`.

> **Evidencia de persistencia:**

### ConexionBDTest
<img width="1917" height="500" alt="image" src="https://github.com/user-attachments/assets/e712d3cd-3940-404a-8135-a454490ddb6e" />

### PuntuacionDaoImplTest
<img width="1917" height="500" alt="image" src="https://github.com/user-attachments/assets/f93fae1b-5044-4ad1-863c-056f0eae5b37" />

