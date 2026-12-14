# SIRA: Sistema Integral de Reservas Aéreas

Aplicación de consola en C++ (Programación Orientada a Objetos) que simula la gestión de vuelos, reservas y listas de espera de una aerolínea, llamada en el programa **Quetzal Air**.

Proyecto final de la materia Programación y Estructura de Datos (COM104), Universidad Panamericana, Campus Mixcoac. Desarrollado en equipo de cuatro personas, usando únicamente las bibliotecas `iostream` y `string`.

## Qué resuelve

- Evita la sobreventa de asientos al respetar la capacidad de cada vuelo.
- Atiende a los pasajeros en orden de llegada cuando un vuelo está lleno.
- Promueve automáticamente al primer pasajero en espera cuando se cancela una reserva.
- Guarda un historial de operaciones y permite deshacer las últimas.

## Estructuras de datos

| Estructura | Archivos | Uso |
| --- | --- | --- |
| Lista ligada | `ListaVuelos`, `ListaPasajeros` | Vuelos disponibles y pasajeros confirmados de cada vuelo |
| Cola (FIFO) | `ColaEspera` | Lista de espera de cada vuelo |
| Pila (LIFO) | `PilaHistorial` | Historial de operaciones y deshacer |

La clase `Aerolinea` coordina todo el sistema y `Pasajero` guarda la cédula y el nombre.

## Menú principal

1. Registrar vuelo
2. Reservar asiento
3. Cancelar reserva
4. Consultar vuelo
5. Buscar pasajero
6. Listar vuelos
7. Reporte de ocupación
8. Ver historial
9. Deshacer operaciones
10. Cargar datos de prueba
11. Salir

## Cómo ejecutarlo

1. Abre `Quetzal_Reservas.sln` con Visual Studio.
2. Compila y ejecuta (Ctrl + F5).
3. Usa la opción 10 para cargar datos de prueba y explorar el sistema.

## Equipo

- Francisco Bañuelos Ávila
- Santiago Cortés Pacheco
- Paola Meguro Tsuchiya
- Judith Nayeli Puente Cavazos
