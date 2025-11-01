# 🎮 Guía de Integración Frontend - Tic-Tac-Toe Multiplayer

## 📌 Concepto Clave

El **backend solo actúa como mensajero**. Tu lógica del juego (validaciones, turnos, ganador) sigue en el frontend. El backend solo:
1. Gestiona salas (crear/unirse)
2. Asigna símbolos (X/O)
3. **Retransmite los movimientos** entre los dos jugadores

---

## 🔌 1. Instalación de Dependencias

```bash
npm install sockjs-client @stomp/stompjs
```

---

## 🚀 2. Conectar al Backend

```javascript
import SockJS from 'sockjs-client';
import { Stomp } from '@stomp/stompjs';

// Estado del juego
const [stompClient, setStompClient] = useState(null);
const [roomId, setRoomId] = useState(null);
const [playerId, setPlayerId] = useState(null);
const [mySymbol, setMySymbol] = useState(null); // 'X' o 'O'
const [opponentConnected, setOpponentConnected] = useState(false);

// Conectar al WebSocket
const connectWebSocket = () => {
    const socket = new SockJS('http://localhost:8080/ws/tictactoe');
    const client = Stomp.over(socket);
    
    client.connect({}, (frame) => {
        console.log('Connected:', frame);
        setStompClient(client);
    }, (error) => {
        console.error('Connection error:', error);
    });
};

useEffect(() => {
    connectWebSocket();
    
    return () => {
        if (stompClient) {
            stompClient.disconnect();
        }
    };
}, []);
```

---

## 🏠 3. Crear una Sala (Host)

```javascript
const createRoom = (playerName) => {
    if (!stompClient || !stompClient.connected) {
        console.error('Not connected');
        return;
    }
    
    // Enviar solicitud para crear sala
    stompClient.send("/app/createRoom", {}, JSON.stringify({
        playerName: playerName
    }));
};
```

**Respuesta del servidor:**
```json
{
    "action": "roomCreated",
    "roomId": "a1b2c3d4",
    "playerId": "p1",
    "symbol": "X"
}
```

**Qué hacer con la respuesta:**
```javascript
// Suscribirte a la sala ANTES de crear
const subscribeToRoom = (roomId) => {
    stompClient.subscribe(`/topic/room/${roomId}`, (message) => {
        const data = JSON.parse(message.body);
        handleMessage(data);
    });
};

const handleMessage = (data) => {
    switch(data.action) {
        case 'roomCreated':
            setRoomId(data.roomId);
            setPlayerId(data.playerId);
            setMySymbol(data.symbol); // 'X'
            subscribeToRoom(data.roomId);
            // Mostrar código de sala al usuario para compartir
            break;
            
        case 'playerJoined':
            setOpponentConnected(true);
            // Ambos jugadores conectados, iniciar juego
            // Tu lógica de iniciar juego aquí
            break;
            
        case 'makeMove':
            // Recibiste un movimiento del oponente
            handleOpponentMove(data);
            break;
    }
};
```

---

## 🚪 4. Unirse a una Sala (Guest)

```javascript
const joinRoom = (roomCode, playerName) => {
    if (!stompClient || !stompClient.connected) {
        console.error('Not connected');
        return;
    }
    
    // Primero suscribirse a la sala
    subscribeToRoom(roomCode);
    
    // Luego enviar solicitud para unirse
    stompClient.send("/app/joinRoom", {}, JSON.stringify({
        roomId: roomCode,
        playerName: playerName
    }));
};
```

**Respuesta del servidor:**
```json
{
    "action": "playerJoined",
    "roomId": "a1b2c3d4",
    "playerId": "p2",
    "symbol": "O"
}
```

**Qué hacer:**
```javascript
case 'playerJoined':
    if (data.playerId !== playerId) {
        // El oponente se unió
        setOpponentConnected(true);
    } else {
        // Tú te uniste
        setPlayerId(data.playerId);
        setMySymbol(data.symbol); // 'O'
        setRoomId(data.roomId);
    }
    // Iniciar el juego
    break;
```

---

## 🎯 5. Hacer un Movimiento (LO IMPORTANTE)

Cuando un jugador hace clic en una celda:

```javascript
const handleCellClick = (index) => {
    // 1. TU LÓGICA EXISTENTE (no cambiar)
    if (!isMyTurn || board[index] !== null || winner) {
        return; // Validaciones locales
    }
    
    // 2. Actualizar tu estado local
    const newBoard = [...board];
    newBoard[index] = mySymbol;
    setBoard(newBoard);
    
    // 3. Cambiar turno localmente
    setIsMyTurn(false);
    
    // 4. Verificar ganador localmente
    const gameWinner = checkWinner(newBoard);
    if (gameWinner) {
        setWinner(gameWinner);
    }
    
    // 5. NUEVO: Enviar el movimiento al oponente
    stompClient.send("/app/makeMove", {}, JSON.stringify({
        action: "makeMove",
        roomId: roomId,
        playerId: playerId,
        position: index,
        symbol: mySymbol,
        board: newBoard,  // Opcional: enviar todo el tablero actualizado
        winner: gameWinner // Opcional: si detectaste ganador
    }));
};
```

---

## 📥 6. Recibir Movimiento del Oponente

```javascript
const handleOpponentMove = (data) => {
    // El backend retransmitió el movimiento del oponente
    
    // Ignorar tus propios movimientos
    if (data.playerId === playerId) {
        return;
    }
    
    // Actualizar el tablero con el movimiento del oponente
    const newBoard = [...board];
    newBoard[data.position] = data.symbol;
    setBoard(newBoard);
    
    // Es tu turno ahora
    setIsMyTurn(true);
    
    // Si el oponente envió el ganador
    if (data.winner) {
        setWinner(data.winner);
    }
};
```

---

## 📋 Estructura Completa de un Componente React

```javascript
import React, { useState, useEffect } from 'react';
import SockJS from 'sockjs-client';
import { Stomp } from '@stomp/stompjs';

function TicTacToe() {
    // WebSocket
    const [stompClient, setStompClient] = useState(null);
    const [roomId, setRoomId] = useState(null);
    const [playerId, setPlayerId] = useState(null);
    const [mySymbol, setMySymbol] = useState(null);
    const [opponentConnected, setOpponentConnected] = useState(false);
    
    // Tu lógica existente del juego
    const [board, setBoard] = useState(Array(9).fill(null));
    const [isMyTurn, setIsMyTurn] = useState(false);
    const [winner, setWinner] = useState(null);
    
    // Conectar WebSocket al cargar
    useEffect(() => {
        const socket = new SockJS('http://localhost:8080/ws/tictactoe');
        const client = Stomp.over(socket);
        
        client.connect({}, (frame) => {
            console.log('Connected');
            setStompClient(client);
        });
        
        return () => {
            if (client) client.disconnect();
        };
    }, []);
    
    // Suscribirse a sala
    const subscribeToRoom = (roomId) => {
        if (stompClient && stompClient.connected) {
            stompClient.subscribe(`/topic/room/${roomId}`, (message) => {
                const data = JSON.parse(message.body);
                handleServerMessage(data);
            });
        }
    };
    
    // Manejar mensajes del servidor
    const handleServerMessage = (data) => {
        console.log('Received:', data);
        
        switch(data.action) {
            case 'roomCreated':
                setRoomId(data.roomId);
                setPlayerId(data.playerId);
                setMySymbol(data.symbol);
                setIsMyTurn(true); // X empieza
                subscribeToRoom(data.roomId);
                break;
                
            case 'playerJoined':
                if (data.playerId !== playerId) {
                    setOpponentConnected(true);
                } else {
                    setPlayerId(data.playerId);
                    setMySymbol(data.symbol);
                    setRoomId(data.roomId);
                    setIsMyTurn(false); // O espera
                }
                break;
                
            case 'makeMove':
                // Movimiento del oponente
                if (data.playerId !== playerId) {
                    const newBoard = [...board];
                    newBoard[data.position] = data.symbol;
                    setBoard(newBoard);
                    setIsMyTurn(true);
                    
                    if (data.winner) {
                        setWinner(data.winner);
                    }
                }
                break;
                
            case 'error':
                console.error('Server error:', data.message);
                break;
        }
    };
    
    // Crear sala
    const handleCreateRoom = () => {
        if (stompClient && stompClient.connected) {
            stompClient.send("/app/createRoom", {}, JSON.stringify({
                playerName: "Player1"
            }));
        }
    };
    
    // Unirse a sala
    const handleJoinRoom = (code) => {
        if (stompClient && stompClient.connected) {
            subscribeToRoom(code);
            stompClient.send("/app/joinRoom", {}, JSON.stringify({
                roomId: code,
                playerName: "Player2"
            }));
        }
    };
    
    // Tu función de checkWinner existente
    const checkWinner = (board) => {
        const lines = [
            [0, 1, 2], [3, 4, 5], [6, 7, 8],
            [0, 3, 6], [1, 4, 7], [2, 5, 8],
            [0, 4, 8], [2, 4, 6]
        ];
        
        for (let line of lines) {
            const [a, b, c] = line;
            if (board[a] && board[a] === board[b] && board[a] === board[c]) {
                return board[a];
            }
        }
        
        if (board.every(cell => cell !== null)) {
            return 'draw';
        }
        
        return null;
    };
    
    // Click en celda
    const handleCellClick = (index) => {
        if (!isMyTurn || board[index] || winner || !opponentConnected) {
            return;
        }
        
        // Actualizar local
        const newBoard = [...board];
        newBoard[index] = mySymbol;
        setBoard(newBoard);
        setIsMyTurn(false);
        
        const gameWinner = checkWinner(newBoard);
        if (gameWinner) {
            setWinner(gameWinner);
        }
        
        // Enviar al servidor
        if (stompClient && stompClient.connected) {
            stompClient.send("/app/makeMove", {}, JSON.stringify({
                action: "makeMove",
                roomId: roomId,
                playerId: playerId,
                position: index,
                symbol: mySymbol,
                winner: gameWinner
            }));
        }
    };
    
    return (
        <div>
            <h1>Tic-Tac-Toe Multiplayer</h1>
            
            {!roomId && (
                <div>
                    <button onClick={handleCreateRoom}>Create Room</button>
                    <input 
                        placeholder="Room Code" 
                        onKeyPress={(e) => {
                            if (e.key === 'Enter') {
                                handleJoinRoom(e.target.value);
                            }
                        }}
                    />
                </div>
            )}
            
            {roomId && (
                <div>
                    <p>Room Code: <strong>{roomId}</strong></p>
                    <p>You are: <strong>{mySymbol}</strong></p>
                    <p>Opponent: {opponentConnected ? '✅ Connected' : '⏳ Waiting...'}</p>
                    <p>{isMyTurn ? '🎮 Your turn' : '⏳ Opponent turn'}</p>
                </div>
            )}
            
            <div className="board">
                {board.map((cell, index) => (
                    <button 
                        key={index}
                        onClick={() => handleCellClick(index)}
                        disabled={!isMyTurn || !opponentConnected}
                    >
                        {cell}
                    </button>
                ))}
            </div>
            
            {winner && (
                <div>
                    {winner === 'draw' ? 'Draw!' : 
                     winner === mySymbol ? 'You Won! 🎉' : 'You Lost 😢'}
                </div>
            )}
        </div>
    );
}

export default TicTacToe;
```

---

## 🔑 Puntos Clave

1. **Tu lógica NO cambia**: Sigues validando turnos, ganador, etc. localmente
2. **El backend solo retransmite**: Lo que envías en `makeMove` llega tal cual al otro jugador
3. **Sincronización**: Cada jugador actualiza su tablero al recibir movimientos
4. **Símbolos**: X siempre es p1 (host), O siempre es p2 (guest)
5. **Turnos**: X empieza primero

---

## 🎯 Flujo Completo

```
Jugador 1 (Host)                Backend                 Jugador 2 (Guest)
     |                            |                            |
     |--- createRoom ------------>|                            |
     |<-- roomCreated ------------|                            |
     |    (roomId: abc123)        |                            |
     |                            |                            |
     |                            |<--- joinRoom -------------|
     |<-- playerJoined -----------|--- playerJoined --------->|
     |                            |                            |
     |--- makeMove -------------->|                            |
     |    (position: 4)           |--- makeMove ------------->|
     |                            |    (position: 4)           |
     |                            |                            |
     |                            |<--- makeMove -------------|
     |<-- makeMove ---------------|    (position: 2)           |
     |    (position: 2)           |                            |
```

---

## ⚠️ Importante

- **SIEMPRE suscríbete ANTES de enviar mensajes**
- El `roomId` debe compartirse entre jugadores (UI para copiar/pegar)
- Valida `playerId` para ignorar tus propios mensajes
- Maneja desconexiones con `stompClient.disconnect()`

---

## 🐛 Debug

```javascript
// En handleServerMessage
console.log('Message received:', data);

// Al enviar
console.log('Sending move:', { roomId, playerId, position });

// Verificar conexión
if (!stompClient?.connected) {
    console.error('Not connected to WebSocket');
}
```

---

¡Eso es todo! Tu frontend mantiene toda la lógica, el backend solo conecta a los dos jugadores. 🚀
