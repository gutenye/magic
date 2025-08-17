
## Start

```
cd config
cp .env_magic_gateway.example .env_magic_gateway
cp .env_sandbox_gateway.example .env_sandbox_gateway
cp .env_super_magic.example .env_super_magic
cp config.yaml.example config.yaml

docker compose up 
```

## 聊天出错

```
docker compose logs -f sandbox-gateway

sandbox-gateway  | 2025-08-17 19:35:14,350 | INFO     | sandbox_gateway:sandbox_service.py:680 - 沙箱WebSocket连接已接受，连接到沙箱: 6d1cfb22
sandbox-gateway  | 2025-08-17 19:35:14,356 | DEBUG    | sandbox_gateway:sandbox_service.py:159 - 容器 sandbox-agent-6d1cfb22 启动时间: 1755430182.3562095
sandbox-gateway  | 2025-08-17 19:35:14,356 | INFO     | sandbox_gateway:sandbox_service.py:703 - 连接到容器 WebSocket: ws://192.168.183.16:8002/ws, 沙箱ID: 6d1cfb22
sandbox-gateway  | DEBUG:    > HTTP/1.1 101 Switching Protocols
sandbox-gateway  | DEBUG:    > Upgrade: websocket
sandbox-gateway  | DEBUG:    > Connection: Upgrade
sandbox-gateway  | DEBUG:    > Sec-WebSocket-Accept: qPukhLmT9/LW6dCzmQUMrdjLiDI=
sandbox-gateway  | DEBUG:    > date: Sun, 17 Aug 2025 11:35:13 GMT
sandbox-gateway  | DEBUG:    > server: uvicorn
sandbox-gateway  | INFO:     connection open
sandbox-gateway  | DEBUG:    = connection is OPEN
sandbox-gateway  | DEBUG:    < TEXT '{"message_id":"815668456258117633","user_id":"u...:[],"task_mode":"plan"}' [209 bytes]
sandbox-gateway  | 2025-08-17 19:35:34,361 | ERROR    | sandbox_gateway:sandbox_service.py:719 - WebSocket代理出错: , 沙箱ID: 6d1cfb22
sandbox-gateway  | DEBUG:    > TEXT '{"type": "error", "error": "WebSocket\\u4ee3\\u...99\\u7bb1ID: 6d1cfb22"}' [91 bytes]
sandbox-gateway  | DEBUG:    = connection is CLOSING
sandbox-gateway  | DEBUG:    > CLOSE 1000 (OK) [2 bytes]
sandbox-gateway  | DEBUG:    = connection is CLOSED
sandbox-gateway  | DEBUG:    ! failing connection with code 1006
sandbox-gateway  | DEBUG:    x half-closing TCP connection
sandbox-gateway  | 2025-08-17 19:35:34,439 | INFO     | sandbox_gateway:sandbox_service.py:733 - WebSocket连接已关闭，沙箱ID: 6d1cfb22
sandbox-gateway  | INFO:     connection closed
```