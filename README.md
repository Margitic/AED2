# BerretaCoin: diseño e implementación de estructuras de datos en Java

Trabajo Práctico 2 de **Algoritmos y Estructuras de Datos** (1.er cuatrimestre 2025), Licenciatura en Ciencias de Datos, FCEN – UBA.

Hecho en conjunto por Francisco Margitic y Alessia Lima.

## Problema

Hay que implementar el TAD de una criptomoneda ficticia, *BerretaCoin*, que guarda una cadena de bloques de transacciones y los saldos de cada usuario. Cada operación tiene que cumplir una complejidad temporal fija, donde **P** es la cantidad de usuarios y **nb** la cantidad de transacciones del bloque:

| Operación | Complejidad exigida |
|---|---|
| `Berretacoin(n_usuarios)` | O(P) |
| `agregarBloque(transacciones)` | O(nb · log P) |
| `txMayorValorUltimoBloque()` | O(1) |
| `txUltimoBloque()` | O(nb) |
| `maximoTenedor()` | O(1) |
| `montoMedioUltimoBloque()` | O(1) |
| `hackearTx()`: extrae la transacción de mayor monto | O(log nb + log P) |

## Solución

Combinamos cuatro estructuras que se mantienen sincronizadas con *handles*, es decir, referencias a la posición de cada elemento dentro de otra estructura:

- **Heap máximo de usuarios por saldo:** devuelve el máximo tenedor en O(1) y actualiza saldos en O(log P).
- **Arreglo de usuarios con handles al heap:** permite encontrar a cada usuario en O(1) para modificar su saldo.
- **Lista enlazada del último bloque:** guarda las transacciones en orden de id, junto con la cantidad y el monto total. Así el promedio se calcula en O(1).
- **Heap máximo de transacciones por monto:** sus handles apuntan a los nodos de la lista, de modo que `hackearTx` elimina la transacción del heap y de la lista en tiempo logarítmico.

El heap es genérico (`HeapGenerico<T>`) y lo implementamos desde cero, sin usar las colecciones de Java.

## Estructura

```
AED2/
├── prototipoCorregido/   # Versión final entregada
│   ├── Berretacoin.java
│   ├── HeapGenerico.java, HeapHandle.java
│   ├── ListaEnlazada.java, UltimoBloque.java
│   └── Transaccion.java, Usuario.java
├── tests/                # Tests unitarios propios (JUnit)
├── TEST.java             # Tests de Berretacoin (JUnit)
├── testPropiosBerretacoin  # Casos de test propios para agregar a TEST.java
├── enunciadoTP2.pdf
├── clases/, archivos/    # Versiones de trabajo previas
└── *.zip                 # Entregas comprimidas
```

## Tecnologías

Java · JUnit · heaps con handles · listas enlazadas · análisis de complejidad
