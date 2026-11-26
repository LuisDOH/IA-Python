Modelar un problema del mundo real como un grafo (conocido como abstracción de dominio) requiere decidir qué representa un estado o entidad (nodo), qué representa una transición o relación (arista), si el grafo es dirigido y qué métrica cuantifica el costo de moverse entre dos estados (peso).

## Ejercicio 1: Enrutamiento en Red de Telecomunicaciones (Confiabilidad)

## 1. Planteamiento del Problema
Una empresa de telecomunicaciones necesita enviar tráfico crítico entre sus servidores principales (enrutadores). Cada enlace de fibra óptica entre dos servidores tiene una **probabilidad de éxito** en la transmisión (por ejemplo, `0.95` significa un 95% de probabilidad de que el paquete llegue sin pérdida). Los enlaces son dirigidos y cada sentido puede tener distinta saturación.

**Objetivo:** Encontrar la ruta más **confiable** (mayor probabilidad acumulada de éxito) entre un servidor origen (`R1`) y uno destino (`R5`).

---

## 2. Proceso de Abstracción (Del Problema al Grafo)
* **Nodos ($V$):** Cada servidor o enrutador de la red (`id`, `ip`, `ubicacion`).
* **Aristas ($E$):** Enlaces dirigidos entre enrutadores.
* **Transformación Matemática de los Pesos ($w$):**
  * La confiabilidad de una ruta es el **producto** de las probabilidades individuales:
    $$P_{\text{total}} = p_1 \times p_2 \times \dots \times p_k$$
  * Como Dijkstra **suma** pesos y busca el **mínimo**, se realiza una modificacion para hacer compatible el problema. Aplicamos el logaritmo natural negativo a cada probabilidad:
    $$w(e) = -\ln(p_e)$$
  * Dado que $0 < p_e \le 1$, el resultado siempre es $w(e) \ge 0$ (cumpliendo la restricción de no negatividad de Dijkstra) y minimizar la suma equivale a maximizar el producto.
  * Para recuperar la probabilidad real al final:
    $$P_{\text{total}} = e^{-\text{costo\_total}}$$

---

## 3. Datos del problema

### Nodos (Enrutadores)
| ID | IP | Ubicación |
| :--- | :--- | :--- |
| `R1` | `10.0.1.1` | Nodo Central Madrid |
| `R2` | `10.0.2.1` | Subestación Barcelona |
| `R3` | `10.0.3.1` | Enlace Valencia |
| `R4` | `10.0.4.1` | Servidor Sevilla |
| `R5` | `10.0.5.1` | Destino Bilbao |

### Aristas Dirigidas (Enlaces de Fibra)
| Origen | Destino | Ancho de Banda (Mbps) | Probabilidad de Éxito ($p$) |
| :--- | :--- | :---: | :---: | 
| `R1` | `R2` | 1000 | `0.95` | 
| `R1` | `R3` | 500 | `0.90` | 
| `R2` | `R3` | 1000 | `0.98` |
| `R2` | `R4` | 250 | `0.80` |
| `R3` | `R4` | 1000 | `0.96` |
| `R3` | `R5` | 500 | `0.85` |
| `R4` | `R5` | 1000 | `0.97` |

---

## 4. Implementación

Para el problema planteado, implemente el algoritmo de Dijkstra para calcular la ruta de mayor confiabilidad entre un servidor origen (`R1`) y uno destino (`R5`), y calcule cual es la probabilidad real de la comunicación.
En el reporte final, se debe mostrar el camino completo de las rutas con su IP correspondiente y la probabilidad intermedia entre cada uno. 


## Ejercicio 2: Planificación de Vuelos con Escalas (Grafo de Estados)

## 1. Planteamiento del Problema
Un sistema de reservas aéreas debe encontrar el itinerario que permita a un pasajero llegar **lo más temprano posible** a su destino final (`JFK`). No basta con sumar la duración en el aire de cada vuelo:
* Cada vuelo tiene una hora programada de salida y de llegada.
* Al aterrizar en un aeropuerto de escala, el pasajero necesita un **tiempo mínimo de transbordo** (`45` minutos) antes de poder abordar el siguiente vuelo.

**Objetivo:** Encontrar la secuencia válida de vuelos que minimice el tiempo total transcurrido desde que el pasajero llega al aeropuerto de origen hasta que aterriza en el destino final.

---

## 2. Proceso de Abstracción (Del Problema al Grafo)
* **Nodos ($V$):** Cada **Vuelo programado** (`codigo`, `origen`, `destino`, `salida_min`, `llegada_min`), además de dos nodos virtuales: `INICIO` y `FIN`. *(Convertir todas las horas a minutos desde medianoche simplifica los cálculos).*
* **Aristas ($E$):** Es un **Grafo Dirigido Acíclico (DAG)**. Se crea una arista dirigida del `Vuelo A` al `Vuelo B` únicamente si se cumplen dos condiciones:
  1. `Vuelo A.destino == Vuelo B.origen`
  2. `Vuelo B.salida_min >= Vuelo A.llegada_min + 45`, para garantizar que el usuario llegue antes de que el vuelo despegue.
* **Cálculo de los Pesos ($w$):**
  * Desde `INICIO` hacia un vuelo de salida válido:
    $$w(\text{INICIO} \to V) = \text{Llegada}_V - \text{Hora\_Llegada\_Aeropuerto}$$
  * Entre dos vuelos conectados ($A \to B$):
    $$w(A \to B) = (\text{Salida}_B - \text{Llegada}_A) + \text{Duración}_B = \text{Llegada}_B - \text{Llegada}_A$$
  * Desde cualquier vuelo cuyo destino sea `JFK` hacia `FIN`:
    $$w(V \to \text{FIN}) = 0$$

---

## 3. Datos del problema

### Parámetros Globales
* **Tiempo mínimo de transbordo:** `45` minutos.
* **Aeropuerto de partida (`INICIO`):** El usuario esta listo para salid desde `MEX`, a las `07:30` (`450` minutos desde las 00:00).
* **Aeropuerto destino:** `JFK`.

### Nodos (Vuelos Programados)
| Código Vuelo | Origen | Destino | Salida (HH:MM) | Llegada (HH:MM) | Salida (min) | Llegada (min) |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| `V101` | `MEX` | `MTY` | 08:00 | 09:30 | `480` | `570` |
| `V102` | `MEX` | `CUN` | 08:30 | 10:45 | `510` | `645` |
| `V201` | `MTY` | `JFK` | 10:00 | 15:00 | `600` | `900` |
| `V202` | `MTY` | `IAH` | 10:30 | 12:00 | `630` | `720` |
| `V203` | `CUN` | `JFK` | 11:45 | 15:30 | `705` | `930` |
| `V301` | `IAH` | `JFK` | 13:00 | 16:30 | `780` | `990` |

# 4. Implementacion

* Desarrolle una tabla para establecer los caminos validos entre los diferentes vuelos.
* Implemente el grafo e identifique el intinerario que minimice el tiempo de trayecto.

