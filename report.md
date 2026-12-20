# Отчет по ДЗ 5

Я нарешал на **4**

## 4. ping на localhost

### initialize

```bash
curl http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{
  "jsonrpc": "2.0",
  "method": "initialize",
  "id": 1,
  "params": {
    "protocolVersion": "2025-11-25",
    "capabilities": {},
    "clientInfo": {
      "name": "curl",
      "version": "8.x"
    }
  }
}'
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "capabilities": {
      "prompts": {
        "listChanged": false
      },
      "resources": {
        "listChanged": false,
        "subscribe": false
      },
      "tools": {
        "listChanged": false
      }
    },
    "protocolVersion": "2025-11-25",
    "serverInfo": {
      "name": "Клубное расписание",
      "version": "0.1.0"
    }
  }
}
```

### notifications/initialized

```bash
curl http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' -i \
  -d '{
  "jsonrpc": "2.0",
  "method": "notifications/initialized"
}'
```

```
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 15:14:47 GMT
server: uvicorn
content-type: application/json
content-length: 0

```

### tools/list

```bash
curl http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{
  "jsonrpc": "2.0",
  "method": "tools/list",
  "id": 2
}'
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "pingOutput"
        }
      }
    ]
  }
}
```

В inputSchema у ping нет полей в properties и нет required, поэтому я передал {}.

### tools/call

```bash
curl http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "id": 3,
  "params": {
    "name": "ping",
    "arguments": {}
  }
}'
```

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "text": "pong",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "pong"
    }
  }
}
```

## 6. Поиск аудитории на localhost

- Вывод тестов:
- Список инструментов после регистрации поиска:
- Мои вызовы для `orbit` и `ORBIT` и оба результата:

## 8. Контейнер на ВМ

- Мои команды сборки и запуска:
- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:

## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:
