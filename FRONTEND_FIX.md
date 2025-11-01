# 🔧 Fix Frontend - Recibir RoomID

## Problema
El frontend no recibía el `roomId` después de crear la sala porque no estaba suscrito todavía.

## ✅ Solución Implementada

El backend ahora envía la respuesta de `createRoom` directamente al usuario que la creó usando **user queue**.

## 📝 Cómo actualizar tu Frontend React

### 1. Suscribirse al `/user/queue/reply` al conectar

```javascript
useEffect(() => {
    const socket = new SockJS('http://localhost:8080/ws/tictactoe');
    const client = Stomp.over(socket);
    
    client.connect({}, (frame) => {
        console.log('Connected');
        setStompClient(client);
        
        // NUEVO: Suscribirse a respuestas personales
        client.subscribe('/user/queue/reply', (message) => {
            const data = JSON.parse(message.body);
            console.log('Personal reply:', data);
            handleServerMessage(data);
        });
    });
    
    return () => {
        if (client) client.disconnect();
    };
}, []);
```

### 2. Manejar la respuesta de `roomCreated`

```javascript
const handleServerMessage = (data) => {
    console.log('Received:', data);
    
    switch(data.action) {
        case 'roomCreated':
            // Guardar info de la sala
            setRoomId(data.roomId);
            setPlayerId(data.playerId);
            setMySymbol(data.symbol); // 'X'
            setIsMyTurn(true);
            
            // IMPORTANTE: Ahora sí, suscribirse a la sala
            stompClient.subscribe(`/topic/room/${data.roomId}`, (message) => {
                const roomData = JSON.parse(message.body);
                handleRoomMessage(roomData);
            });
            
            console.log('Room created! Code:', data.roomId);
            break;
            
        // ... otros casos
    }
};
```

### 3. Manejar mensajes de la sala (cuando el otro jugador se une o hace moves)

```javascript
const handleRoomMessage = (data) => {
    console.log('Room message:', data);
    
    switch(data.action) {
        case 'playerJoined':
            setOpponentConnected(true);
            console.log('Opponent joined!');
            break;
            
        case 'makeMove':
            // Ignorar tus propios movimientos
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
            console.error('Room error:', data.message);
            break;
    }
};
```

### 4. Crear sala (sin cambios)

```javascript
const handleCreateRoom = () => {
    if (stompClient && stompClient.connected) {
        stompClient.send("/app/createRoom", {}, JSON.stringify({
            playerName: "Player1"
        }));
        // La respuesta llegará a /user/queue/reply
    }
};
```

### 5. Unirse a sala

```javascript
const handleJoinRoom = (roomCode) => {
    if (stompClient && stompClient.connected) {
        setRoomId(roomCode);
        
        // Suscribirse primero a la sala
        stompClient.subscribe(`/topic/room/${roomCode}`, (message) => {
            const data = JSON.parse(message.body);
            handleRoomMessage(data);
        });
        
        // Luego enviar join
        stompClient.send("/app/joinRoom", {}, JSON.stringify({
            roomId: roomCode,
            playerName: "Player2"
        }));
    }
};
```

## 🎯 Flujo Completo Actualizado

```
Frontend                    Backend                     Frontend
  |                           |                            |
  |--- createRoom ----------->|                            |
  |<-- roomCreated -----------|                            |
  |  (via /user/queue/reply)  |                            |
  |                           |                            |
  | [subscribe /topic/room/abc123]                         |
  |                           |                            |
  |                           |<--- joinRoom --------------|
  |<-- playerJoined ----------|--- playerJoined --------->|
  |  (via /topic/room/abc123) |  (via /topic/room/abc123)  |
```

## 🔑 Puntos Clave

1. **Al conectar**: Suscríbete a `/user/queue/reply` para respuestas personales
2. **Al crear sala**: Recibes `roomCreated` en `/user/queue/reply`
3. **Después de recibir roomId**: Suscríbete a `/topic/room/{roomId}`
4. **Al unirse**: Primero suscríbete, luego envía `joinRoom`
5. **Mensajes de sala**: Van a `/topic/room/{roomId}` (ambos jugadores)

## 🚀 Reinicia el Backend

```bash
# Detener el servidor actual (Ctrl+C)
mvn spring-boot:run
```

¡Ahora debería funcionar correctamente! 🎉
