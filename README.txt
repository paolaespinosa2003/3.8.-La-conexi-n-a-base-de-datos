# Proyecto Unity 2D - Actividad 3.7 Efectos de Acción

Este proyecto implementa los efectos de acción del videojuego 2D, específicamente el disparo de una bala o misil con trayectoria lineal.

## Características
- La bala **no está afectada por la gravedad** (`gravityScale = 0`).
- La **trayectoria de la bala es lineal y constante**.
- El **disparo se activa al presionar la tecla Espacio**.
- La **cantidad de balas** es uniforme, evitando superposición.

## Archivos principales
- `Assets/Scripts/Bullet.cs` → Controla el movimiento y destrucción de la bala.
- `Assets/Scripts/PlayerShoot.cs` → Controla el disparo manual con Espacio.
- `Assets/Scenes/Level1.txt` → Escena simulada con el jugador y las balas.

