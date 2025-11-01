# Backend Multijugador Tic-Tac-Toe - Guía de Integración

## 🚀 Endpoints WebSocket

**URL de conexión:** `ws://localhost:8080/ws/tictactoe`

## 📡 Mensajes del Cliente → Servidor

### 1. Crear Sala
```javascript
stompClient.send("/app/createRoom", {}, JSON.stringify({
    playerName: "Juan"
}));
```

**Respuesta:**
```json
{
    "action": "roomCreated",
    "roomId": "abc123",
    "playerId": "p1",
    "symbol": "X"
}
```

### 2. Unirse a Sala
```javascript
stompClient.send("/app/joinRoom", {}, JSON.stringify({
    roomId: "abc123",
    playerName: "Pedro"
}));
```

**Respuesta:**
```json
{
    "action": "playerJoined",
    "roomId": "abc123",
    "playerId": "p2",
    "symbol": "O"
}
```

Seguido de:
```json
{
    "action": "gameState",
    "board": [null, null, null, null, null, null, null, null, null],
    "turn": "p1",
    "winner": null,
    "state": "playing"
}
```

### 3. Hacer Movimiento
```javascript
stompClient.send("/app/makeMove", {}, JSON.stringify({
    roomId: "abc123",
    playerId: "p1",
    position: 4
}));
```

**Respuesta:**
```json
{
    "action": "gameState",
    "board": ["X", null, "O", null, "X", null, null, null, null],
    "turn": "p2",
    "winner": null,
    "state": "playing"
}
```

Si hay ganador:
```json
{
    "action": "gameOver",
    "winner": "p1",
    "board": ["X", "X", "X", "O", "O", null, null, null, null]
}
```

Para empate:
```json
{
    "action": "gameOver",
    "winner": "draw",
    "board": ["X", "O", "X", "O", "X", "O", "O", "X", "O"]
}
```

## 🔌 Conexión desde React

### Instalación de dependencias
```bash
npm install sockjs-client @stomp/stompjs
```

### Ejemplo de código React

```javascript
import SockJS from 'sockjs-client';
import { Stomp } from '@stomp/stompjs';

// Conectar
const socket = new SockJS('http://localhost:8080/ws/tictactoe');
const stompClient = Stomp.over(socket);

stompClient.connect({}, (frame) => {
    console.log('Connected: ' + frame);
    
    // Suscribirse a una sala
    stompClient.subscribe('/topic/room/' + roomId, (message) => {
        const data = JSON.parse(message.body);
        console.log('Received:', data);
        
        switch(data.action) {
            case 'roomCreated':
                // Manejar sala creada
                break;
            case 'playerJoined':
                // Manejar jugador unido
                break;
            case 'gameState':
                // Actualizar tablero
                break;
            case 'gameOver':
                // Mostrar ganador
                break;
        }
    });
});

// Crear sala
stompClient.send("/app/createRoom", {}, JSON.stringify({
    playerName: "Juan"
}));

// Unirse a sala
stompClient.send("/app/joinRoom", {}, JSON.stringify({
    roomId: roomId,
    playerName: "Pedro"
}));

// Hacer movimiento
stompClient.send("/app/makeMove", {}, JSON.stringify({
    roomId: roomId,
    playerId: playerId,
    position: position
}));
```

## 🎯 Posiciones del Tablero

```
0 | 1 | 2
---------
3 | 4 | 5
---------
6 | 7 | 8
```

## ✅ Validaciones

- Solo 2 jugadores por sala
- Solo el jugador en turno puede mover
- No se puede jugar en celdas ocupadas
- El backend detecta ganador automáticamente
- Estados de sala: `waiting`, `playing`, `finished`

## 🏃 Ejecutar el Backend

```bash
./mvnw spring-boot:run
```

El servidor estará disponible en: `http://localhost:8080`

## 🧪 Probar el Backend

Abre en el navegador: `http://localhost:8080/index.html`

## 📝 CORS

El backend ya tiene configurado `setAllowedOrigins("*")` para permitir conexiones desde cualquier origen durante el desarrollo. Para producción, configura los orígenes específicos.

## 🔍 Estructura del Proyecto

```
src/main/java/edu/eci/arsw/parcial/
├── model/
│   ├── Player.java         # Modelo de jugador
│   ├── Room.java          # Modelo de sala
│   └── Message.java       # Modelo de mensaje
├── service/
│   └── GameService.java   # Lógica del juego
├── controller/
│   └── TicTacToeController.java  # Controlador WebSocket
└── config/
    └── WebSocketConfig.java      # Configuración WebSocket
```
