# 💬 Messenger — Mobile System Design

> A 1:1 chat application system design for iOS, covering requirements, data models, API contracts, architecture, and engineering trade-offs.

---

## Table of Contents

- [Functional Requirements](#functional-requirements)
- [Non-Functional Requirements](#non-functional-requirements)
- [Data Models](#data-models)
- [API Contract](#api-contract)
- [Architecture Overview](#architecture-overview)
- [Layer-by-Layer Breakdown](#layer-by-layer-breakdown)
- [Key Engineering Decisions](#key-engineering-decisions)
- [Trade-offs & Considerations](#trade-offs--considerations)

---

## Functional Requirements

| # | Requirement |
|---|-------------|
| 1 | Send and receive text messages |
| 2 | Send and receive files & images |
| 3 | Support 1:1 chats only (no group chat) |
| 4 | View chats while offline |
| 5 | Support low-res and high-res profile pictures |
| 6 | Show online/offline presence for users |

> **Note on group chat:** The `Chat.user` field is typed as `[UserObj]` (an array) intentionally — this future-proofs the schema for group chat without a breaking data model change.

---

## Non-Functional Requirements

| # | Requirement |
|---|-------------|
| 1 | Offline support — queued messages must be delivered when connectivity is restored |
| 2 | Optimised for slow networks and battery-constrained devices |

---

## Data Models

### `Chat`

```
Chat {
  chat_id:       UUID
  users:         [UserObj]          // Array — forward-compatible with group chat
  status:        "read" | "unread"
  preview:       String             // Last message sent/received
  last_activity: Timestamp
}
```

### `User`

```
User {
  user_id:         UUID
  image_thumbnail: ImageURL         // Low resolution — used in chat list
  image_full_res:  ImageURL         // High resolution — used in profile view
  first_name:      String
  last_name:       String
}
```

> Two image fields are intentional. The chat list displays dozens of avatars simultaneously; loading full-res images there would waste bandwidth and memory. Thumbnail is loaded eagerly; full-res is loaded lazily on profile open.

### `Message`

```
Message {
  id:            UUID               // Idempotency key — prevents duplicate delivery
  text:          String
  attachments:   [AttachmentObject]
  sent_time:     Timestamp          // Set on client — used for offline ordering
  received_time: Timestamp
  read_time:     Timestamp
  sent:          Bool               // false = queued locally, not yet ACKed by server
  read:          Bool
}
```

> `sent_time` is set by the client at the moment the user taps send, not when the server receives the message. This allows correct chronological ordering during offline sync.

### `Attachment`

```
Attachment {
  type: "image" | "video" | "pdf" | ...
  url:  String
}
```

---

## API Contract

### Pagination Strategy — Cursor-Based

All list endpoints use **opaque cursor tokens** rather than offset/page numbers or raw sequence IDs. The cursor is an envelope — it abstracts the underlying implementation so the backend can change its pagination strategy (sequence ID, timestamp, keyset) without a client-side API change.

```
GET /chats
```
Initial load. Returns the latest chats plus bidirectional cursors.

**Response:**
```json
{
  "chats": [...],
  "next_cursor": "<opaque_token>",
  "prev_cursor": "<opaque_token>"
}
```

| Endpoint | Direction | Use case |
|----------|-----------|----------|
| `GET /chats` | — | Initial load, latest chats |
| `GET /chats?after={next_cursor}&count=15` | Older | Scroll down / load more history |
| `GET /chats?before={prev_cursor}&count=15` | Newer | Reconnect, pull-to-refresh |

> `count` is a **hint**, not a contract. The backend may return fewer items (e.g. at the end of history). Clients must handle partial pages.

---

### Message Endpoints

```
GET /chats/{id}/messages
```
Initial load. Returns the latest 50 messages plus cursors.

**Response:**
```json
{
  "messages": [...],
  "next_cursor": "<opaque_token>",
  "prev_cursor": "<opaque_token>"
}
```

| Endpoint | Direction | Use case |
|----------|-----------|----------|
| `GET /chats/{id}/messages` | — | Initial load, latest messages |
| `GET /chats/{id}/messages?after={cursor}&count=50` | Older | Scroll up (pagination) |
| `GET /chats/{id}/messages?before={cursor}&count=50` | Newer | Reconnect / background wake |

```
POST /chats/{id}/messages
```
Send a message. The `id` field in the request body doubles as an **idempotency key** to prevent duplicate delivery in the event of a retry.

**Header:**
```
Idempotency-Key: {message.id}
```

> The same UUID is used for both the message `id` and the `Idempotency-Key` header — no duplication of concepts.

---

### Attachment Upload

```
POST /upload/presigned
```
Request a pre-signed S3 (or equivalent) URL **before** sending the message. The client uploads the attachment directly to object storage, then includes the resulting URL in the message payload. This keeps large binary payloads off your application servers.

**Flow:**
```
Client → POST /upload/presigned → Server returns { upload_url, attachment_url }
Client → PUT {upload_url} (direct to object storage)
Client → POST /chats/{id}/messages with attachment_url in body
```

---

### WebSocket

```
WS /chats/{id}
```
Real-time event stream. All events share a **typed envelope** to allow safe client-side dispatch without `instanceof` checks or duck typing.

**Event envelope:**
```json
{
  "type": "new_message" | "typing" | "read_receipt" | "user_online",
  "payload": { ... }
}
```

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│  UI                                                         │
│  ChatListView                      ChatThreadView           │
└──────────────┬─────────────────────────────┬───────────────┘
               │                             │
┌──────────────▼─────────────────────────────▼───────────────┐
│  ViewModel                                                  │
│  ChatList VM (observes DB + service)                        │
│  ChatThread VM (observes DB + service)                      │
└──────────────┬─────────────────────────────┬───────────────┘
               │                             │
┌──────────────▼─────────────────────────────▼───────────────┐
│  Nav                                                        │
│  NavigationCoordinator (navigation · deep links · routing)  │
└──────────────┬─────────────────────────────┬───────────────┘
               │                             │
┌──────────────▼──────┐  ┌───────────┐  ┌───▼────────────────┐
│  ChatListService    │  │ Offline   │  │ ChatThreadService  │
│  unread·mute·sort   │  │  Sync     │  │ send·typing·       │
│  owns ChatListRepo  │  │  Manager  │  │ read receipts      │
└──────────────┬──────┘  └─────┬─────┘  └───┬────────────────┘
               │               │             │
┌──────────────▼──────┐        │        ┌───▼────────────────┐
│  ChatListRepo       │        │        │  ChatThreadRepo    │
│  upserts → DB       │        │        │  upserts → DB      │
│  CachePolicy        │        │        │  CachePolicy       │
└──────────────┬──────┘        │        └───┬────────────────┘
               │               │             │
┌──────────────▼───────────────▼─────────────▼───────────────┐
│  Sources                                                    │
│  RemoteDataSource    WS DataSource     LocalDataSource           │
│  (wraps APIClient)   (wraps WSManager) (wraps CoreData/upsert)  │
└──────────────┬───────────────┬─────────────┬───────────────┘
               │               │             │
┌──────────────▼───────────────▼─────────────▼───────────────┐
│  Infrastructure                                             │
│  APIClient           WebSocketManager   CoreData DB              │
│  (cursor pagination) (backoff·heartbeat) (source of truth)       │
│                      NSFetchedResultsController                   │
│                      (drives VM updates) SDWebImage               │
│                                         (mem + disk cache)        │
└─────────────────────────────────────────────────────────────┘
```

---

<img width="618" height="710" alt="Screenshot 2026-03-25 at 2 13 55 PM" src="https://github.com/user-attachments/assets/6bb4c0f7-096f-4eb6-957c-2d1f7d6ddc35" />


## Layer-by-Layer Breakdown

### UI Layer — SwiftUI Views

- `ChatListView` renders the conversation list, driven entirely by its ViewModel.
- `ChatThreadView` renders the message thread, driven entirely by its ViewModel.
- Views hold **zero business logic**. They observe Published properties and call ViewModel methods.

---

### ViewModel Layer — Combine / ObservableObject

- Observes the local **CoreData** store as the single source of truth, driven by `NSFetchedResultsController`.
- Does not call the API directly. Delegates to the Service layer.
- Exposes `@Published` state for the View to observe.

---

### Navigation Layer — NavigationCoordinator

The `NavigationCoordinator` handles **navigation logic only**: push/pop, deep link routing, and push notification routing. It does **not** orchestrate data fetching or service calls.

> ⚠️ Do not confuse this with a data Coordinator. In MVVM-C, the Coordinator is purely a navigation concern. Data coordination belongs in the Repository.

---

### Service Layer

| Service | Responsibility |
|---------|---------------|
| `ChatListService` | Unread counts, mute state, sort order. Owns `ChatListRepo`. |
| `ChatThreadService` | Sending messages, emitting typing indicators, managing read receipts. Owns `ChatThreadRepo`. |
| `OfflineSyncManager` | Driven by `NWPathMonitor`. Flushes the local outbound queue when connectivity is restored. |

---

### Repository Layer

The Repository is the **coordination hub** between the WebSocket, REST API, and local database.

**Responsibilities:**
- Fetches from `RemoteDataSource` or `WS DataSource` as appropriate.
- Writes all incoming data to `LocalDataSource` via **upsert** (insert-or-update) to deduplicate.
- Applies `CachePolicy` (TTL, disk budget) to decide when to hit the network vs. serve from cache.
- The DB is the single source of truth. ViewModels only ever read from DB, never from in-flight API responses.

---

### Data Sources Layer

| Source | Wraps | Role |
|--------|-------|------|
| `RemoteDataSource` | `APIClient` | REST calls with cursor pagination |
| `WS DataSource` | `WebSocketManager` | Real-time event delivery |
| `LocalDataSource` | CoreData (upsert) | Persistent local storage |

---

### Infrastructure Layer

**`APIClient`**
- Handles cursor-based pagination.
- Attaches `Idempotency-Key` headers on message POST requests.

**`WebSocketManager`**
- Manages the WebSocket lifecycle explicitly:
  - **Backgrounding:** Close the socket when the app backgrounds. The OS will kill it anyway; a clean close avoids half-open connections. Use **silent push notifications** (APNs data push) to wake the app and fetch missed messages via REST.
  - **Network changes (Wi-Fi → Cellular):** IP address changes break the underlying TCP connection. On `onClose`, reconnect with **exponential backoff** (e.g. 1s → 2s → 4s → 8s, capped at 60s).
  - **Heartbeat / ping-pong:** Keep the connection alive and detect silent failures.
  - **Polling interval:** Choose heartbeat intervals that balance real-time responsiveness against battery drain.

**`CoreData`**
- Source of truth for all UI state.
- All writes use `NSMergeByPropertyObjectTrumpMergePolicy` to achieve upsert semantics — safely handling duplicate deliveries from both WebSocket and REST catch-up fetches.
- `sent_time` on `Message` ensures correct chronological ordering after offline sync.

**`NSFetchedResultsController`**
- Sits between CoreData and the ViewModels. Observes the persistent store and delivers batched, diffable change notifications via its delegate.
- `ChatList VM` and `ChatThread VM` each hold their own `NSFetchedResultsController` instance, scoped to their relevant fetch request (all chats vs. messages for a given `chat_id`).
- This eliminates the need for ViewModels to poll or manually re-fetch — CoreData pushes changes up automatically whenever the store is written to.

**`SDWebImage`**
- Provides a two-tier cache: **memory cache** (fast, limited) → **disk cache** (persistent).
- Automatically falls back to a network fetch on cache miss.
- Respects TTL and enforces a total disk budget — avoiding excessive storage growth.
- Used for both chat list thumbnails and full-res images in the thread.

> **Why image caching matters beyond performance:** If your app grows to consume significant device storage, users scanning their storage list will target it for deletion. Monitoring and capping disk usage is a strategic product concern, not just an engineering one.

---

## Key Engineering Decisions

### 1. Cursor Pagination vs. Sequence ID

**Decision:** Expose an opaque `next_cursor` / `prev_cursor` rather than raw sequence IDs.

**Why:** The cursor is an envelope. The backend can change the underlying mechanism (sequence ID → timestamp → keyset index) without any client-side change. Sequence IDs leak implementation details and create tight coupling.

```
GET /chats?after={next_cursor}&count=15   // Older
GET /chats?before={prev_cursor}&count=15  // Newer
GET /chats                                // Latest (no cursor param)
```

---

### 2. Idempotent Message Delivery

**Decision:** Use the client-generated `Message.id` UUID as the `Idempotency-Key` header on `POST /chats/{id}/messages`.

**Why:** Mobile networks are unreliable. A message POST may time out, leaving the client uncertain whether the server received it. On retry, the server uses the idempotency key to recognise the duplicate and return the original result without creating a second message.

---

### 3. Repository as the Coordination Hub

**Decision:** The Repository, not a Coordinator or ViewModel, coordinates between WebSocket events, REST fetches, and local DB writes.

**Why:** The Repository has the full context of what's in the cache, what's in-flight, and what's pending local write. Putting this logic in a ViewModel couples UI lifecycle to data coordination. Putting it in a Coordinator mixes navigation and data concerns.

---

### 4. Pre-signed URLs for Attachments

**Decision:** Clients request a pre-signed URL from the server, then upload directly to object storage (S3/GCS/etc.).

**Why:** Routing large binary uploads through application servers wastes server resources and increases latency. Pre-signed URLs let clients upload directly at full bandwidth while the server retains access control.

---

### 5. WebSocket Lifecycle Management

**Decision:** Explicitly close the WebSocket on app background; reconnect with exponential backoff on network change.

**Why:**
- **Background:** iOS will suspend and eventually kill background sockets. A clean close avoids the server holding stale connections. Silent APNs pushes replace the real-time stream while backgrounded.
- **Network change:** The IP address is part of the TCP 4-tuple. A Wi-Fi → Cellular switch changes the IP, which tears the TCP connection. The `onClose` handler must detect this and reconnect.

---

## Trade-offs & Considerations

| Topic | Trade-off |
|-------|-----------|
| **Offline message ordering** | `sent_time` is client-set, so clock skew between devices is possible. Consider server-assigned `sequence_number` for strict ordering if accuracy is critical. |
| **Cursor pagination + new messages** | Inserting new messages at the top of a live list while the user is paginating can cause items to shift. Clients should use the `prev_cursor` (before) endpoint on reconnect rather than re-fetching from scratch. |
| **Upsert deduplication** | Upsert by `Message.id` handles duplicate deliveries from both WebSocket and REST. The same message may arrive via WS in real-time and then again via a REST catch-up fetch — `NSMergeByPropertyObjectTrumpMergePolicy` ensures only one copy exists in CoreData. |
| **Disk cache budget** | SDWebImage enforces a maximum disk size, but the app should also monitor total CoreData store size. Large chat histories with many attachments can grow unexpectedly. |
| **Group chat migration** | `Chat.users: [UserObj]` is already an array. Migrating to group chat requires backend changes (group naming, admin roles, etc.) but **no data model migration** on the client. |
| **Typing indicators** | Sent over WebSocket only. Never persisted. If the WebSocket is down, typing indicators are silently dropped — this is acceptable; they are ephemeral UX signals. |

---

## Tech Stack (iOS)

| Concern | Technology |
|---------|-----------|
| UI | SwiftUI |
| Reactive bindings | Combine |
| Local persistence | CoreData |
| DB → VM observation | NSFetchedResultsController |
| Image caching | SDWebImage |
| Network monitoring | NWPathMonitor |
| Real-time | WebSocket (URLSessionWebSocketTask) |
| REST | URLSession + Codable |

---


## Resources
 
- [iOS Messenger System Design Interview](https://www.youtube.com/watch?v=m6ab37t2ypQ) — YouTube
 
---
 
*This document reflects the design decisions from a system design interview session, incorporating feedback on cursor pagination, WebSocket lifecycle management, Repository pattern ownership, and image caching strategy.*
