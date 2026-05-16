# Stage 1

## Overview

The Campus Notification Platform allows students to receive real-time updates for:

- Placements
- Results
- Events

The system supports:
- Fetching notifications
- Marking notifications as read
- Real-time notification delivery
- Filtering notifications

---

## Base URL

```http
/api/v1
```

---

## 1. Get Notifications

### Endpoint

```http
GET /api/v1/notifications
```

### Query Parameters

| Parameter | Type | Description |
|---|---|---|
| page | integer | Page number |
| limit | integer | Number of notifications |
| unread | boolean | Filter unread notifications |
| type | string | Placement/Event/Result |

### Request Headers

```json
{
  "Authorization": "Bearer <token>"
}
```

### Response

```json
{
  "notifications": [
    {
      "id": "uuid",
      "type": "Placement",
      "message": "Google hiring for SDE",
      "isRead": false,
      "createdAt": "2026-05-16T10:30:00Z"
    }
  ]
}
```

---

## 2. Mark Notification as Read

### Endpoint

```http
PATCH /api/v1/notifications/{id}/read
```

### Response

```json
{
  "message": "Notification marked as read"
}
```

---

## 3. Mark All Notifications as Read

### Endpoint

```http
PATCH /api/v1/notifications/read-all
```

---

## 4. Real-Time Notifications

The system uses WebSockets for real-time notifications.

### WebSocket Endpoint

```text
ws://domain.com/ws/notifications
```

When a new notification is created, the server pushes the event instantly to connected students.

Example Event:

```json
{
  "event": "NEW_NOTIFICATION",
  "data": {
    "id": "uuid",
    "type": "Placement",
    "message": "Microsoft hiring"
  }
}
```