# Tarea 29

El servidor deja jugar a varios clientes a la vez. Cada uno adivina su propio número del 1 al 100.
Se usa un `ExecutorService` con un pool de 10 hilos para reutilizarlos y limitar las conexiones activas, en vez de crear un `Thread` nuevo por cliente.

## Servidor

```
Esperando en el puerto 5002
[Cliente 1] Conectado
[Cliente 1] hola
[Cliente 1] 50
[Cliente 2] Conectado
[Cliente 2] 10
[Cliente 1] 25
[Cliente 2] 90
[Cliente 1] Acertó en 2 intentos
[Cliente 1] Cliente desconectado
[Cliente 1] Conexión cerrada
[Cliente 2] 50
[Cliente 2] 30
[Cliente 2] 20
[Cliente 2] 15
[Cliente 2] 12
[Cliente 2] 11
[Cliente 2] Acertó en 8 intentos
[Cliente 2] ADIOS
[Cliente 2] Conexión cerrada
```

## Cliente 1

```
Adivina un número del 1 al 100. Escribe ADIOS para salir.
ERR Comando no válido
MENOR
ACIERTO en 2 intentos
```

## Cliente 2

```
Adivina un número del 1 al 100. Escribe ADIOS para salir.
MAYOR
MENOR
MENOR
MENOR
MENOR
MENOR
MENOR
ACIERTO en 8 intentos
OK Hasta luego
```
