# WebSocket API Reference

TMI provides a WebSocket API for real-time collaborative diagram editing. This page covers authentication, connection management, message types, and client implementation patterns.

## Overview

The WebSocket API enables real-time collaboration on data flow diagrams. It supports:

- **Real-time editing** -- Multiple users editing the same diagram simultaneously
- **Presence detection** -- See who is viewing or editing a diagram
- **Live cursors** -- Track the presenter's cursor position in real time
- **Concurrent edits** -- Operations are applied in arrival order; only structural conflicts are rejected (`operation_rejected`)
- **Undo/Redo** -- One shared operation history per session
- **Presenter mode** -- Guided walkthroughs with cursor and selection sharing

The formal machine-readable specification is the [AsyncAPI document](https://github.com/ericfitz/tmi/blob/master/docs/reference/apis/tmi-asyncapi.yml) (AsyncAPI 3.0.0, version 1.0.0). You can view it interactively in [AsyncAPI Studio](https://studio.asyncapi.com/).

## Collaboration Session REST API

<!-- Migrated from: docs/developer/integration/client-websocket-integration-guide.md on 2025-01-24 -->

Before you establish a WebSocket connection, use the REST API to create or join a collaboration session and obtain an authentication ticket.

### Discovering Sessions

**GET /me/sessions** -- List all active sessions you can access.

### Checking Session Status

**GET /threat_models/{id}/diagrams/{id}/collaborate** -- Get current session status.

- Returns `200` with session details if a session exists
- Returns `404` if no active session

### Creating or Joining a Session

**POST /threat_models/{id}/diagrams/{id}/collaborate** -- Create or get an existing session.

- Returns `201` if a new session was created
- Returns `200` if a session already exists (returns the existing session)

There is no separate PUT endpoint for joining. The POST endpoint is idempotent and returns the existing session if one already exists.

### Leaving a Session

**DELETE /threat_models/{id}/diagrams/{id}/collaborate** -- Leave the session.

### Obtaining a WebSocket Ticket

**GET /ws/ticket?session_id={session_uuid}** -- Obtain a short-lived ticket for WebSocket authentication.

- Returns `200` with `{ "ticket": "opaque-token" }`
- Ticket expires after 30 seconds and is single-use
- Requires JWT Bearer authentication (this is a REST endpoint; the WebSocket upgrade itself accepts only the ticket)
- Validates that you have read access to the session's threat model

## WebSocket Endpoint

### Connection URL

**Development**:

```text
ws://localhost:8080/threat_models/{threat_model_id}/diagrams/{diagram_id}/ws
```

**Production**:

```text
wss://api.tmi.dev/threat_models/{threat_model_id}/diagrams/{diagram_id}/ws
```

**Path Parameters**:

- `threat_model_id` (UUID) -- Threat model identifier
- `diagram_id` (UUID) -- Diagram identifier

### Authentication

TMI uses **ticket-based authentication** for WebSocket connections. JWT Bearer tokens and cookies are **not** accepted on the WebSocket endpoint itself.

**Step 1 -- Obtain a ticket** (REST call, authenticated with your JWT):

```text
GET /ws/ticket?session_id={session_uuid}
```

Returns:

```json
{
  "ticket": "short-lived-opaque-token"
}
```

Tickets expire after **30 seconds** and are single-use.

**Step 2 -- Connect with the ticket**:

```javascript
const ws = new WebSocket(
  `wss://api.tmi.dev/threat_models/${tmId}/diagrams/${diagramId}/ws?ticket=${ticket}&session_id=${sessionId}`
);
```

The `session_id` query parameter is optional but recommended. The server validates that the ticket was issued for the given session to prevent replay across sessions.

### Session Join Flow

Complete these REST API calls before establishing the WebSocket connection:

1. Call `POST /threat_models/{id}/diagrams/{id}/collaborate` to create or get an existing session
2. Extract `session_id` from the response
3. Call `GET /ws/ticket?session_id={session_id}` to obtain a ticket
4. Connect to the WebSocket with `?ticket={ticket}&session_id={session_id}` query parameters
5. Handle the initial `diagram_state` and `participants_update` messages from the server

### Authorization

**Permission levels**:

- **Reader** -- View the diagram, see other users, and receive operations
- **Writer** -- Edit the diagram, modify content, and send diagram operations
- **Owner/Host** -- Full permissions, manage the presenter, and remove participants

Users without read access to the parent threat model are disconnected with an error message and a WebSocket close frame. Users with read-only access can observe but cannot send `diagram_operation_request` messages; attempts are rejected with an `authorization_denied` message.

## Connection Flow

### 1. Establish the Connection

```javascript
const ws = new WebSocket(wsUrl);

ws.onopen = () => {
  console.log('Connected to diagram session');
};

ws.onerror = (error) => {
  console.error('WebSocket error:', error);
};

ws.onclose = (event) => {
  console.log('Connection closed:', event.code, event.reason);
};
```

### 2. Receive Initial State

Upon connection, the server sends two messages in sequence:

**diagram_state** -- The current diagram state:

```json
{
  "message_type": "diagram_state",
  "diagram_id": "550e8400-e29b-41d4-a716-446655440000",
  "update_vector": 42,
  "cells": [ /* Node and Edge objects */ ],
  "color_palette": [ /* optional */ ]
}
```

**participants_update** -- The current participants (broadcast to all clients):

```json
{
  "message_type": "participants_update",
  "participants": [
    {
      "user": {
        "principal_type": "user",
        "provider": "google",
        "provider_id": "alice@example.com",
        "display_name": "Alice Johnson",
        "email": "alice@example.com"
      },
      "permissions": "writer",
      "last_activity": "2025-01-15T12:00:00Z"
    }
  ],
  "host": {
    "principal_type": "user",
    "provider": "google",
    "provider_id": "alice@example.com",
    "display_name": "Alice Johnson",
    "email": "alice@example.com"
  },
  "current_presenter": null
}
```

### 3. Send and Receive Operations

**Sending operations** -- The client sends a `diagram_operation_request`:

```javascript
const operation = {
  message_type: 'diagram_operation_request',
  operation_id: crypto.randomUUID(),
  base_vector: 42,  // client's current update_vector
  operation: {
    type: 'patch',
    cells: [
      {
        id: 'cell-uuid-here',
        operation: 'add',
        data: {
          /* Node or Edge object with id matching above */
        }
      }
    ]
  }
};

ws.send(JSON.stringify(operation));
```

> **Note**: Do not include the `initiating_user` field in client requests. The server populates it from the authenticated connection context to prevent identity spoofing.

**Receiving operations from others** -- The server broadcasts `diagram_operation_event` messages:

```javascript
ws.onmessage = (event) => {
  const message = JSON.parse(event.data);

  switch (message.message_type) {
    case 'diagram_operation_event':
      applyOperation(message.operation, message.initiating_user);
      break;

    case 'participants_update':
      updateParticipants(message.participants, message.host, message.current_presenter);
      break;

    case 'presenter_cursor':
      updateCursor(message.cursor_position);
      break;

    case 'operation_rejected':
      handleRejection(message);
      break;

    case 'error':
      handleError(message);
      break;
  }
};
```

## Message Types

### Diagram Operations

TMI uses a **request/event** pattern for diagram operations. The client sends a `diagram_operation_request`; the server validates, persists, and broadcasts a `diagram_operation_event` to all other connected clients. If the operation is rejected, only the originating client receives an `operation_rejected` message.

#### diagram_operation_request

Requests that cell changes be applied to the diagram.

**Sent by**: Writer users (client to server)

**Structure**:

```json
{
  "message_type": "diagram_operation_request",
  "operation_id": "550e8400-e29b-41d4-a716-446655440000",
  "base_vector": 42,
  "operation": {
    "type": "patch",
    "cells": [
      {
        "id": "550e8400-e29b-41d4-a716-446655440001",
        "operation": "add",
        "data": { /* Node or Edge object */ }
      }
    ]
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `operation_id` | UUID | Yes | Client-generated unique identifier for this operation |
| `base_vector` | integer | No | Client's `update_vector` when the operation was created. Accepted but currently ignored by the server |
| `operation.type` | string | Yes | Must be `"patch"` |
| `operation.cells` | array | Yes | Array of cell operations (see below) |

Each entry in `operation.cells` contains:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | UUID | Yes | Cell identifier (must match the `id` inside `data`) |
| `operation` | string | Yes | One of `"add"`, `"update"`, or `"remove"` |
| `data` | object | Conditional | Required for `add` and `update`; must be omitted for `remove` |

#### diagram_operation_event

Broadcasts an applied diagram operation to all other clients.

**Sent by**: Server (to all clients except the originator)

**Structure**:

```json
{
  "message_type": "diagram_operation_event",
  "initiating_user": {
    "principal_type": "user",
    "provider": "google",
    "provider_id": "alice@example.com",
    "display_name": "Alice Johnson",
    "email": "alice@example.com"
  },
  "operation_id": "550e8400-e29b-41d4-a716-446655440000",
  "sequence_number": 100,
  "update_vector": 43,
  "operation": {
    "type": "patch",
    "cells": [
      {
        "id": "550e8400-e29b-41d4-a716-446655440001",
        "operation": "add",
        "data": { /* Node or Edge object */ }
      }
    ]
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `initiating_user` | User object | Server-populated from the authenticated connection context |
| `sequence_number` | integer | Server-assigned monotonically increasing number |
| `update_vector` | integer | The server's diagram update vector after this operation was applied |

**Cell operation types**:
- `add` -- Add a new cell (Node or Edge)
- `update` -- Modify an existing cell
- `remove` -- Delete a cell (no `data` field)

### Participant Management

#### participants_update

Contains the complete list of current participants, the session host, and the current presenter. This is the **only** participant-related message type -- there are no separate `participant_joined` or `participant_left` messages. The server broadcasts a full `participants_update` whenever the participant list changes (join, leave, presenter change, or permission change).

**Sent by**: Server

**Received by**: All connected users

**Structure**:

```json
{
  "message_type": "participants_update",
  "participants": [
    {
      "user": {
        "principal_type": "user",
        "provider": "google",
        "provider_id": "alice@example.com",
        "display_name": "Alice Johnson",
        "email": "alice@example.com"
      },
      "permissions": "writer",
      "last_activity": "2025-01-15T12:00:00Z"
    },
    {
      "user": {
        "principal_type": "user",
        "provider": "github",
        "provider_id": "bob@example.com",
        "display_name": "Bob Smith",
        "email": "bob@example.com"
      },
      "permissions": "writer",
      "last_activity": "2025-01-15T12:05:00Z"
    }
  ],
  "host": {
    "principal_type": "user",
    "provider": "google",
    "provider_id": "alice@example.com",
    "display_name": "Alice Johnson",
    "email": "alice@example.com"
  },
  "current_presenter": {
    "principal_type": "user",
    "provider": "google",
    "provider_id": "alice@example.com",
    "display_name": "Alice Johnson",
    "email": "alice@example.com"
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `participants[].user` | User object | Full User object (see below) |
| `participants[].permissions` | string | `"reader"` or `"writer"` |
| `participants[].last_activity` | string | ISO 8601 timestamp of last activity |
| `host` | User object | The session host (always present) |
| `current_presenter` | User object or `null` | The current presenter, or `null` if no active presenter |

**User Object**:
```json
{
  "principal_type": "user",
  "provider": "google",
  "provider_id": "alice@example.com",
  "display_name": "Alice Johnson",
  "email": "alice@example.com"
}
```

### Presenter Mode

Presenter mode follows a request/approval workflow:

1. A non-host user sends a `presenter_request`.
2. The server forwards a `presenter_request_event` to the host.
3. The host approves (via `change_presenter_request`) or denies (via `presenter_denied_request`).

If the requesting user **is** the host, presenter status is granted immediately. Current presenter information is communicated through the `current_presenter` field in `participants_update` messages -- there is no separate message type for it.

#### presenter_request

Requests presenter status for the sending user.

**Sent by**: Any user (client to server)

**Structure**:

```json
{
  "message_type": "presenter_request"
}
```

**Behavior**:
- If the requesting user is the **host**, presenter is granted immediately and a `participants_update` is broadcast.
- If the requesting user is **not the host**, a `presenter_request_event` is sent to the host for approval.
- If the user is already the presenter, the request is silently ignored.

#### presenter_request_event

Notifies the host that a participant has requested presenter mode.

**Sent by**: Server (to host only)

**Structure**:

```json
{
  "message_type": "presenter_request_event",
  "requesting_user": {
    "principal_type": "user",
    "provider": "google",
    "provider_id": "bob@example.com",
    "display_name": "Bob Smith",
    "email": "bob@example.com"
  }
}
```

#### change_presenter_request

Approves a presenter request or transfers presenter status to another user.

**Sent by**: Host (client to server)

**Structure**:

```json
{
  "message_type": "change_presenter_request",
  "new_presenter": {
    "provider_id": "bob@example.com",
    "email": "bob@example.com"
  }
}
```

After processing, the server broadcasts a `participants_update` with the updated `current_presenter`.

#### presenter_denied_request

Denies a presenter request.

**Sent by**: Host (client to server)

**Structure**:

```json
{
  "message_type": "presenter_denied_request",
  "denied_user": {
    "provider_id": "bob@example.com",
    "email": "bob@example.com"
  }
}
```

#### presenter_denied_event

Notifies the denied user that their presenter request was rejected.

**Sent by**: Server (to the denied user)

**Structure**:

```json
{
  "message_type": "presenter_denied_event",
  "denied_user": {
    "principal_type": "user",
    "provider": "google",
    "provider_id": "bob@example.com",
    "display_name": "Bob Smith",
    "email": "bob@example.com"
  }
}
```

#### remove_participant_request

Removes a participant from the session.

**Sent by**: Host (client to server)

**Structure**:

```json
{
  "message_type": "remove_participant_request",
  "removed_user": {
    "provider_id": "bob@example.com",
    "email": "bob@example.com"
  }
}
```

The removed user's connection is closed and the user is added to the session's deny list, preventing reconnection.

#### presenter_cursor

Sends the presenter's cursor position. Only the current presenter may send this message; messages from non-presenters are silently ignored.

**Sent by**: Presenter (client to server, broadcast to all others)

**Structure**:

```json
{
  "message_type": "presenter_cursor",
  "cursor_position": {
    "x": 250.0,
    "y": 180.0
  }
}
```

> **Note**: The `cursor_position` field uses float values for sub-pixel precision. There is no `user_id` field in the message -- the server identifies the sender from the authenticated connection.

#### presenter_selection

Sends the presenter's currently selected cells. Only the current presenter may send this message.

**Sent by**: Presenter (client to server, broadcast to all others)

**Structure**:

```json
{
  "message_type": "presenter_selection",
  "selected_cells": [
    "550e8400-e29b-41d4-a716-446655440001",
    "550e8400-e29b-41d4-a716-446655440002"
  ]
}
```

> **Note**: `selected_cells` contains UUIDs (not arbitrary strings). Each value must be a valid UUID.

### State Synchronization

<!-- Migrated from: docs/developer/websocket-sync-protocol.md on 2025-01-24 -->

TMI uses a multi-message synchronization protocol for efficient state management. You can check whether you are up to date without requesting the full diagram state.

#### sync_status_request

Checks the server's current update vector without receiving full state.

**Sent by**: Any user (client to server)

**Structure**:

```json
{
  "message_type": "sync_status_request"
}
```

#### sync_status_response

Returns the server's current update vector.

**Sent by**: Server (to the requesting user)

**Structure**:

```json
{
  "message_type": "sync_status_response",
  "update_vector": 42
}
```

#### sync_request

Requests the full diagram state if the client is stale. If the provided `update_vector` matches the server's current value, the server responds with a `sync_status_response` instead of the full state.

**Sent by**: Any user (client to server)

**Structure**:

```json
{
  "message_type": "sync_request",
  "update_vector": 40
}
```

#### diagram_state

Contains the full diagram state. Sent on initial connection and in response to a `sync_request` when the client is stale.

**Sent by**: Server (to the requesting user, or to a newly connected client)

**Structure**:

```json
{
  "message_type": "diagram_state",
  "diagram_id": "550e8400-e29b-41d4-a716-446655440000",
  "update_vector": 42,
  "cells": [ /* Node and Edge objects */ ],
  "color_palette": [ /* optional array of ColorPaletteEntry objects */ ]
}
```

**Sync protocol flow**:
1. The client sends `sync_status_request` to check whether it is current.
2. The server responds with `sync_status_response` containing the current `update_vector`.
3. If the client's vector differs, the client sends `sync_request` with its own vector.
4. The server sends `diagram_state` with the full state if the client is stale.

**Conflict detection**: TMI uses cell-level state validation. Operations are validated against the current diagram state (cached in the session's operation history). If an operation passes validation and results in a state change, it is persisted and broadcast. Otherwise, the originating client receives an `operation_rejected` message with a structured reason code.

### History (Undo/Redo)

#### undo_request

Requests that the server undo the most recent operation in the session (by any participant). The result is broadcast to all participants.

**Sent by**: Writer user (client to server)

**Structure**:

```json
{
  "message_type": "undo_request",
  "initiating_user": {
    "provider_id": "alice@example.com"
  }
}
```

#### redo_request

Requests that the server redo a previously undone operation.

**Sent by**: Writer user (client to server)

**Structure**:

```json
{
  "message_type": "redo_request",
  "initiating_user": {
    "provider_id": "alice@example.com"
  }
}
```

#### history_operation

Contains the result of an undo or redo operation.

**Sent by**: Server (to all connected users)

**Structure**:

```json
{
  "message_type": "history_operation",
  "operation_type": "undo",
  "message": "Operation undone successfully"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `operation_type` | string | Either `"undo"` or `"redo"` |
| `message` | string | Human-readable description of the result |

### Error Handling

#### error

A general error message.

**Sent by**: Server (to the affected user)

**Structure**:

```json
{
  "message_type": "error",
  "error": "session_terminated",
  "message": "Collaboration session has been terminated: Host has disconnected",
  "code": "SESSION_TERMINATED",
  "details": {},
  "timestamp": "2025-01-15T12:30:00Z"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `error` | string | Yes | Error identifier |
| `message` | string | Yes | Human-readable description |
| `code` | string | No | Machine-readable error code |
| `details` | object | No | Additional error context |
| `timestamp` | string | Yes | ISO 8601 timestamp of when the error occurred |

**Common `error` values**:
- `invalid_message_type` -- Client sent a server-only message type
- `unsupported_message_type` -- Message type not recognized
- `session_terminated` -- Session has ended (for example, the host disconnected)

#### operation_rejected

Sent exclusively to the originating client when a `diagram_operation_request` is rejected.

**Sent by**: Server (to the submitting user only)

**Structure**:

```json
{
  "message_type": "operation_rejected",
  "operation_id": "550e8400-e29b-41d4-a716-446655440000",
  "sequence_number": 100,
  "update_vector": 42,
  "reason": "conflict_detected",
  "message": "Operation conflicts with current diagram state for cells: [cell-uuid]",
  "details": "Additional technical details",
  "affected_cells": ["550e8400-e29b-41d4-a716-446655440001"],
  "requires_resync": true,
  "timestamp": "2025-01-15T12:30:00Z"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `operation_id` | UUID | Yes | The rejected operation's ID |
| `sequence_number` | integer | No | Server-assigned sequence, if assigned before rejection |
| `update_vector` | integer | Yes | Current server update vector |
| `reason` | string | Yes | Structured reason code (see below) |
| `message` | string | Yes | Human-readable description |
| `details` | string | No | Technical details |
| `affected_cells` | string array | No | Cell IDs involved in the rejection |
| `requires_resync` | boolean | Yes | Whether the client should request a full resync |
| `timestamp` | string | Yes | ISO 8601 timestamp of when the rejection occurred |

**Reason codes**:

| Code | Description |
|------|-------------|
| `validation_failed` | Cell operation validation failed |
| `conflict_detected` | Operation conflicts with current state (requires resync) |
| `no_state_change` | Operation resulted in no changes (idempotent or no-op) |
| `diagram_not_found` | Target diagram could not be retrieved |
| `permission_denied` | Insufficient permissions |
| `invalid_operation_type` | Operation type must be `"patch"` |
| `empty_operation` | Operation contains no cell operations |
| `save_failed` | Database persistence failed |

#### authorization_denied

Sent when a user attempts a mutation without write permissions.

**Sent by**: Server (to the affected user)

**Structure**:

```json
{
  "message_type": "authorization_denied",
  "original_operation_id": "550e8400-e29b-41d4-a716-446655440000",
  "reason": "insufficient_permissions"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `original_operation_id` | UUID | The operation that was denied |
| `reason` | string | Why the operation was denied |

### Node Position and Size Format

<!-- Migrated from: docs/developer/integration/client-websocket-integration-guide.md on 2025-01-24 -->

The API supports **two formats** for node position and size properties:

**Format 1 -- Nested (legacy)**:
```json
{
  "id": "uuid",
  "shape": "process",
  "position": { "x": 100, "y": 200 },
  "size": { "width": 80, "height": 60 }
}
```

**Format 2 -- Flat (recommended)**:
```json
{
  "id": "uuid",
  "shape": "process",
  "x": 100,
  "y": 200,
  "width": 80,
  "height": 60
}
```

| Aspect | Details |
|--------|---------|
| **Input** | The API accepts both formats when creating or updating nodes |
| **Output** | The API always returns the flat format in responses |
| **Minimum dimensions** | `width` >= 40, `height` >= 30 |
| **Migration** | Existing clients using the nested format will continue to work |

## Client Implementation

### Complete Example (JavaScript)

```javascript
class DiagramCollaborationClient {
  constructor(baseUrl, threatModelId, diagramId) {
    this.baseUrl = baseUrl;       // e.g. 'https://api.tmi.dev'
    this.threatModelId = threatModelId;
    this.diagramId = diagramId;
    this.ws = null;
    this.updateVector = 0;
    this.participants = new Map();
    this.sessionId = null;
  }

  // Step 1: Create or join a collaboration session via REST API
  async createSession(jwtToken) {
    const resp = await fetch(
      `${this.baseUrl}/threat_models/${this.threatModelId}/diagrams/${this.diagramId}/collaborate`,
      {
        method: 'POST',
        headers: { 'Authorization': `Bearer ${jwtToken}` }
      }
    );
    const session = await resp.json();
    this.sessionId = session.session_id;
    return session;
  }

  // Step 2: Obtain a short-lived WebSocket ticket
  async getTicket(jwtToken) {
    const resp = await fetch(
      `${this.baseUrl}/ws/ticket?session_id=${this.sessionId}`,
      {
        headers: { 'Authorization': `Bearer ${jwtToken}` }
      }
    );
    const { ticket } = await resp.json();
    return ticket;
  }

  // Step 3: Connect via WebSocket using the ticket
  async connect(jwtToken) {
    await this.createSession(jwtToken);
    const ticket = await this.getTicket(jwtToken);

    const wsScheme = this.baseUrl.startsWith('https') ? 'wss:' : 'ws:';
    const host = new URL(this.baseUrl).host;
    const wsUrl = `${wsScheme}//${host}/threat_models/${this.threatModelId}/diagrams/${this.diagramId}/ws?ticket=${ticket}&session_id=${this.sessionId}`;

    this.ws = new WebSocket(wsUrl);

    this.ws.onopen = () => {
      console.log('Connected to collaboration session');
      this.onConnected();
    };

    this.ws.onmessage = (event) => {
      const message = JSON.parse(event.data);
      this.handleMessage(message);
    };

    this.ws.onerror = (error) => {
      console.error('WebSocket error:', error);
      this.onError(error);
    };

    this.ws.onclose = (event) => {
      console.log('Connection closed:', event.code, event.reason);
      this.onDisconnected(event);

      // Attempt reconnection after delay (need new ticket)
      if (event.code !== 1000) {
        setTimeout(() => this.connect(jwtToken), 5000);
      }
    };
  }

  handleMessage(message) {
    switch (message.message_type) {
      case 'diagram_state':
        this.updateVector = message.update_vector;
        this.onDiagramState(message.cells, message.color_palette);
        break;

      case 'participants_update':
        this.updateParticipants(message.participants, message.host, message.current_presenter);
        break;

      case 'diagram_operation_event':
        this.updateVector = message.update_vector;
        this.applyOperation(message.operation, message.initiating_user);
        break;

      case 'presenter_cursor':
        this.onPresenterCursor(message.cursor_position);
        break;

      case 'presenter_selection':
        this.onPresenterSelection(message.selected_cells);
        break;

      case 'operation_rejected':
        this.handleRejection(message);
        if (message.requires_resync) {
          this.requestSync();
        }
        break;

      case 'sync_status_response':
        if (message.update_vector !== this.updateVector) {
          this.requestSync();
        }
        break;

      case 'history_operation':
        this.onHistoryOperation(message.operation_type, message.message);
        break;

      case 'error':
        this.handleError(message);
        break;
    }
  }

  sendOperation(cellOperations) {
    const message = {
      message_type: 'diagram_operation_request',
      operation_id: crypto.randomUUID(),
      base_vector: this.updateVector,
      operation: {
        type: 'patch',
        cells: cellOperations
      }
    };

    this.ws.send(JSON.stringify(message));
  }

  addCell(cellData) {
    this.sendOperation([{
      id: cellData.id,
      operation: 'add',
      data: cellData
    }]);
  }

  updateCell(cellData) {
    this.sendOperation([{
      id: cellData.id,
      operation: 'update',
      data: cellData
    }]);
  }

  removeCell(cellId) {
    this.sendOperation([{
      id: cellId,
      operation: 'remove'
    }]);
  }

  requestPresenter() {
    this.ws.send(JSON.stringify({
      message_type: 'presenter_request'
    }));
  }

  sendCursorPosition(x, y) {
    this.ws.send(JSON.stringify({
      message_type: 'presenter_cursor',
      cursor_position: { x, y }
    }));
  }

  requestSync() {
    this.ws.send(JSON.stringify({
      message_type: 'sync_request',
      update_vector: this.updateVector
    }));
  }

  checkSyncStatus() {
    this.ws.send(JSON.stringify({
      message_type: 'sync_status_request'
    }));
  }

  undo(providerId) {
    this.ws.send(JSON.stringify({
      message_type: 'undo_request',
      initiating_user: { provider_id: providerId }
    }));
  }

  redo(providerId) {
    this.ws.send(JSON.stringify({
      message_type: 'redo_request',
      initiating_user: { provider_id: providerId }
    }));
  }

  disconnect() {
    if (this.ws) {
      this.ws.close(1000, 'Client disconnect');
    }
  }

  // Override these methods in subclass or instance
  onConnected() {}
  onDisconnected(event) {}
  onError(error) {}
  onDiagramState(cells, colorPalette) {}
  applyOperation(operation, initiatingUser) {}
  updateParticipants(participants, host, currentPresenter) {}
  onPresenterCursor(cursorPosition) {}
  onPresenterSelection(selectedCells) {}
  onHistoryOperation(operationType, message) {}
  handleRejection(message) {}
  handleError(message) {}
}

// Usage
const client = new DiagramCollaborationClient(
  'https://api.tmi.dev',
  'threat-model-uuid',
  'diagram-uuid'
);

client.onConnected = () => {
  console.log('Ready to collaborate!');
};

client.applyOperation = (operation, initiatingUser) => {
  console.log(`${initiatingUser.display_name} made changes:`, operation);
};

client.connect('your-jwt-token');
```

## Connection Management

<!-- Migrated from: docs/reference/collaboration-protocol.md on 2025-01-24 -->

### Timeouts and Limits

| Parameter | Value |
|-----------|-------|
| Read timeout | 90 seconds (3x the ping interval) |
| Write timeout | 10 seconds per message |
| Max message size | 64 KB |
| Ping interval | 30 seconds |

### Keepalive

The server sends WebSocket ping frames every **30 seconds**. The client must respond with pong frames. If no message or pong is received within **90 seconds** (3x the ping interval), the connection is automatically closed.

> **Note**: Browser WebSocket APIs handle ping/pong frames automatically at the protocol level -- no application-level code is needed. The `ping` and `pong` events are only relevant for non-browser WebSocket clients (for example, Go or the Node.js `ws` library).

### Reconnection

Implement exponential backoff for reconnection:

```javascript
let reconnectDelay = 1000;
const maxDelay = 30000;

function reconnect() {
  setTimeout(() => {
    connect();
    reconnectDelay = Math.min(reconnectDelay * 2, maxDelay);
  }, reconnectDelay);
}

ws.onclose = (event) => {
  if (event.code !== 1000) { // Not normal closure
    reconnect();
  }
};

ws.onopen = () => {
  reconnectDelay = 1000; // Reset on successful connection
};
```

### Session Cleanup

Sessions are automatically cleaned up after **5 minutes** of inactivity by default. You can configure this via the `TMI_WEBSOCKET_INACTIVITY_TIMEOUT_SECONDS` environment variable or the `websocket.inactivity_timeout_seconds` config key (minimum 15 seconds). Empty sessions (no connected clients) are cleaned up immediately.

### Host Disconnection

When the session host disconnects:
1. The session state changes to "terminating".
2. All participants receive an error message: "Host has disconnected".
3. All participant connections are closed.
4. The session is removed from the server.

A session cannot continue without the host. This ensures the host maintains control over the collaboration session lifecycle.

### Presenter Disconnection

When the current presenter disconnects (but is not the host):
1. If the host is still connected, the host automatically becomes the new presenter.
2. If the host is not connected, the first remaining participant with write permissions on the threat model becomes presenter.
3. If no participants with write permissions remain, the presenter role is cleared.
4. A `participants_update` is broadcast to all remaining clients.

### Rate Limiting

The server may throttle clients that send messages at excessive rates. See [[API-Rate-Limiting]] for general rate limiting information.

## Best Practices

### Performance

1. **Batch operations** -- Combine multiple changes into a single operation when possible.
2. **Throttle cursor updates** -- Send cursor position at most once per 100 ms.
3. **Debounce selections** -- Delay selection updates to reduce traffic.
4. **Reuse connections** -- Reuse WebSocket connections rather than opening new ones.

### Reliability

1. **Implement reconnection** -- Always handle connection drops with exponential backoff.
2. **Store operation IDs** -- Detect and skip duplicate operations.
3. **Request resync** -- If state diverges, request a full resync.
4. **Handle errors** -- Log errors and display user-friendly messages.

### Security

1. **Validate operations** -- Validate all incoming operations before applying them.
2. **Sanitize data** -- Sanitize user-provided text and attributes.
3. **Check permissions** -- Respect read-only mode for reader users.
4. **Secure tokens** -- Store JWT tokens securely. WebSocket tickets are short-lived (30 seconds) and single-use by design.

## Troubleshooting

### Connection Fails

Verify the following:
1. The WebSocket URL format is correct (`ws://` for development, `wss://` for production)
2. The ticket is still valid (tickets expire after 30 seconds and are single-use)
3. A session exists (create one via `POST /threat_models/{id}/diagrams/{id}/collaborate` first)
4. Network connectivity and firewall/proxy settings allow WebSocket connections

### Operations Not Applied

Verify the following:
1. The user has writer permissions on the threat model
2. The operation format is valid (`type: "patch"`, valid cell UUIDs)
3. The cell IDs exist for `update` and `remove` operations
4. Check for `operation_rejected` messages and inspect their `reason` codes

### State Divergence

Request a sync check, then a full resync if needed:
```javascript
// Option 1: Check if client is stale, then request full state if needed
ws.send(JSON.stringify({ message_type: 'sync_status_request' }));
// Handle sync_status_response to compare update_vector

// Option 2: Request full state directly
ws.send(JSON.stringify({
  message_type: 'sync_request',
  update_vector: localUpdateVector  // server skips resync if vectors match
}));
```

## Echo Prevention

<!-- Migrated from: docs/developer/integration/client-websocket-integration-guide.md on 2025-01-24 -->

The server uses `broadcastToOthers` for `diagram_operation_event` messages, so the originating client does **not** receive its own operations back. However, you should still implement echo prevention in the client for cases where applying a remote operation triggers local graph events that could be re-sent:

```javascript
handleDiagramOperationEvent(message) {
  // Server already filters out our own operations, but guard against
  // the initiating_user matching our identity as a safety check
  if (message.initiating_user.provider_id === this.currentUser.provider_id) {
    return;
  }

  this.isApplyingRemoteChange = true;
  try {
    this.applyOperationToEditor(message.operation);
  } finally {
    this.isApplyingRemoteChange = false;
  }
}
```

When sending local changes, check the flag:
```javascript
diagramEditor.on('cellChanged', (change) => {
  if (this.isApplyingRemoteChange) {
    return; // Don't send WebSocket message for remote changes
  }
  this.sendOperation(change);
});
```

## TMI-UX Client Architecture

<!-- Migrated from: tmi-ux/docs/reference/architecture/dfd-change-propagation/collaborative-operations-flow.md on 2025-01-25 -->

This section describes the internal architecture of the TMI-UX Angular client for handling collaborative diagram operations. It is primarily useful for contributors working on the TMI-UX codebase.

### Service Architecture

The TMI-UX client uses a layered architecture for WebSocket communication:

| Layer | Service | Responsibility |
|-------|---------|----------------|
| **Core** | `WebSocketAdapter` | Low-level WebSocket connection management |
| **Infrastructure** | `InfraWebsocketCollaborationAdapter` | Diagram operation sending, permission checks, deduplication |
| **Application** | `AppStateService` | State management, event coordination, sync handling |
| **Application** | `AppRemoteOperationHandler` | Processing incoming remote operations |
| **Application** | `AppDiagramResyncService` | Debounced resynchronization from REST API |
| **Presentation** | `UiPresenterCursorService` | Presenter cursor broadcasting |
| **Presentation** | `UiPresenterSelectionService` | Presenter selection sync |

### Outgoing Operations Flow

When a local user makes a diagram change:

1. **X6 Graph Event** - The AntV X6 graph library emits a cell change event
2. **Event Handler** - `AppEventHandlersService` captures the event
3. **Visual Filter** - Visual-only changes (e.g., hover effects) are filtered out
4. **Permission Check** - `InfraWebsocketCollaborationAdapter.sendDiagramOperation()` verifies:
   - If collaborating: checks `DfdCollaborationService.hasPermission('edit')`
   - Fallback to threat model permission while collaboration permissions load
   - If solo: checks threat model permission (writer required)
5. **Deduplication** - Multiple operations on the same cell are merged:
   - `remove` operations take precedence over any other
   - `add + update` merges into single `add` with combined data
   - `update + update` merges data objects
6. **Message Creation** - Creates `diagram_operation_request` with UUID and `base_vector`
7. **WebSocket Send** - `WebSocketAdapter.sendTMIMessage()` transmits to server
8. **Queue Handling** - If disconnected, operation is queued for retry when connection restores

### Incoming Operations Flow

When a remote operation is received:

1. **WebSocket Message** - `InfraDfdWebsocketAdapter` receives `diagram_operation_event` message
2. **Self-Filter** - Operations from the current user are skipped (echo prevention)
3. **Event Emission** - `AppStateService` emits `applyBatchedOperationsEvent$`
4. **Remote Handler** - `AppRemoteOperationHandler` subscribes and processes:
   - Sets `isApplyingRemoteChange = true` to prevent re-broadcasting
   - Converts `CellOperation` (WebSocket format) to `GraphOperation` (internal format)
   - Executes through `AppGraphOperationManager`
5. **History Suppression** - `AppOperationStateManager.executeRemoteOperation()` temporarily disables X6 history plugin
6. **Graph Update** - Cell is added/updated/removed in the X6 graph
7. **Visual Effects** - Remote creations show green highlight (vs blue for local)
8. **Flag Reset** - `isApplyingRemoteChange = false` restored

### State Correction and Resync

When the client detects state divergence:

1. **Sync Check** - `sync_status_response` received with different `update_vector`
2. **Trigger** - `AppStateService` emits `triggerResyncEvent$`
3. **Debounce** - `AppDiagramResyncService` debounces multiple triggers (1 second default)
4. **REST Fetch** - Latest diagram fetched via `ThreatModelService.getDiagramById()`
5. **Graph Clear** - Current graph cells cleared
6. **Reload** - Fresh cells loaded through `AppDiagramLoadingService`
7. **Vector Update** - Local `update_vector` set to server's value
8. **Complete** - `AppStateService.resyncComplete()` marks sync as successful

### Presenter Mode

When presenter mode is active:

**Cursor Broadcasting** (`UiPresenterCursorService`):
1. Mouse movement tracked on graph container
2. Throttled to configured interval (50ms default)
3. Position filtered if outside viewport
4. Significant movement threshold applied (5px)
5. Graph coordinates computed via `graph.clientToGraph()`
6. `presenter_cursor` message sent via `InfraWebsocketCollaborationAdapter`

**Selection Sync** (`UiPresenterSelectionService`):
1. Listens to X6 `selection:changed` events
2. Only broadcasts if current user is presenter and mode is active
3. Sends `presenter_selection` message with selected cell IDs
4. Non-presenters receive and apply selection to their graph

### Key Message Types Summary

| Category | Message Type | Direction | Description |
|----------|--------------|-----------|-------------|
| **Diagram** | `diagram_operation_request` | Client -> Server | Cell add/update/remove operations |
| **Diagram** | `diagram_operation_event` | Server -> All Others | Broadcast of applied operation |
| **History** | `undo_request` | Client -> Server | Request server-side undo |
| **History** | `redo_request` | Client -> Server | Request server-side redo |
| **History** | `history_operation` | Server -> Client | Undo/redo result |
| **Sync** | `sync_request` | Client -> Server | Request full diagram state if stale |
| **Sync** | `sync_status_request` | Client -> Server | Check current update vector |
| **Sync** | `sync_status_response` | Server -> Client | Current server update vector |
| **Sync** | `diagram_state` | Server -> Client | Full diagram state |
| **Presenter** | `presenter_cursor` | Presenter -> All Others | Presenter cursor position |
| **Presenter** | `presenter_selection` | Presenter -> All Others | Presenter selection changes |
| **Presenter** | `presenter_request` | Client -> Server | Request to become presenter |
| **Presenter** | `presenter_request_event` | Server -> Host | Notify host of presenter request |
| **Presenter** | `change_presenter_request` | Host -> Server | Host grants/changes presenter |
| **Presenter** | `presenter_denied_request` | Host -> Server | Host denies presenter request |
| **Presenter** | `presenter_denied_event` | Server -> Client | Notify user their request was denied |
| **Session** | `participants_update` | Server -> All | Full participant list, host, and presenter |
| **Session** | `remove_participant_request` | Host -> Server | Host removes a participant |
| **Error** | `authorization_denied` | Server -> Client | Operation rejected due to permissions |
| **Error** | `operation_rejected` | Server -> Client | Diagram operation rejected with details |
| **Error** | `error` | Server -> Client | General error message |

### Error Handling Strategy

The client implements graceful degradation:

1. **Retryable Errors** (network, timeout):
   - Operations queued with configurable retry count (default 3)
   - Processed when connection restores
   - Old operations (>5 minutes) discarded

2. **Permission Errors** (401, 403):
   - Not retried
   - Error propagated to user
   - UI updated to read-only if needed

3. **WebSocket Fallback**:
   - If WebSocket operation fails, REST API fallback attempted
   - Full diagram state saved via PATCH endpoint
   - Ensures data persistence even during connection issues

## Related Documentation

- [[API-Overview]] -- API authentication and design
- [[REST-API-Reference]] -- REST API endpoints
- [[API-Workflows]] -- Common usage patterns
- [[API-Rate-Limiting]] -- Rate limiting details
- [[Working-with-Data-Flow-Diagrams]] -- Diagram editing guide
- [[Collaborative-Threat-Modeling]] -- Collaboration features
- [[WebSocket-Test-Harness]] -- Go-based tool for testing WebSocket collaboration
- [AsyncAPI Specification](https://github.com/ericfitz/tmi/blob/master/docs/reference/apis/tmi-asyncapi.yml) -- Machine-readable protocol definition
- [Collaboration Protocol Flow](https://github.com/ericfitz/tmi/blob/master/docs/migrated/reference/collaboration-protocol.md) -- Detailed protocol documentation with message sequences
- [Client WebSocket Integration Guide](https://github.com/ericfitz/tmi/blob/master/docs/migrated/developer/integration/client-websocket-integration-guide.md) -- Comprehensive client implementation patterns
