# Real-Time Chat Service

## 1. Overview
A distributed, low-latency real-time chat platform capable of handling 5,000+ concurrent users with minimal message delivery delays (<100ms). The system supports public chat rooms, private messaging, and presence indicators while ensuring scalability, fault tolerance, and secure communication.

## 2. Goals & Objectives
- Deliver instant messaging between users with <100ms latency.
- Scale horizontally to support thousands of concurrent users.
- Ensure high availability with minimal downtime.
- Maintain secure communication channels.
- Deploy cost-efficiently on cloud infrastructure.

## 3. Functional Requirements
### Core Features
- **User Authentication & Sessions**
  - JWT-based authentication.
  - Secure password hashing using bcrypt.
- **Messaging**
  - Public chat rooms with real-time updates.
  - Private 1:1 messaging.
  - Delivery acknowledgment and retry mechanisms.
- **Presence Indicators**
  - Online/offline/typing status updates in real-time.

### Scalability & Performance
- Redis Pub/Sub for inter-node message broadcasting.
- Goroutines for concurrent message handling.

### Persistence
- PostgreSQL for storing user data and chat history.
- Normalized schema for optimized queries.

## 4. Non-Functional Requirements
- **Latency**: <100ms message delivery time under peak load.
- **Scalability**: Support 5,000+ concurrent users across multiple nodes.
- **Fault Tolerance**: Redis and application failover without service interruption.
- **Security**: End-to-end encryption for private chats, TLS for all connections.
- **Availability**: 99.9% uptime SLA.

## 5. System Architecture
### Components:
- **Go Backend**: Handles WebSocket connections and message routing.
- **Redis Pub/Sub**: Distributes messages across horizontally scaled server instances.
- **PostgreSQL**: Stores persistent chat history and user information.
- **AWS EC2 + Nginx Load Balancer**: Ensures high availability and load distribution.

### Flow:
1. User connects to WebSocket endpoint via Nginx load balancer.
2. Backend node manages session and subscribes to Redis channels.
3. Messages are broadcast via Redis Pub/Sub to all connected nodes.
4. PostgreSQL stores message history asynchronously.

## 6. Deployment & DevOps
- **Infrastructure**: AWS EC2 (auto-scaling group), AWS RDS (PostgreSQL), AWS ElastiCache (Redis).
- **Load Balancing**: Nginx with sticky sessions.
- **CI/CD**: GitHub Actions for automated build, test, and deploy.

## 7. Testing Plan
- **Unit Tests**: Validate WebSocket connection handling, message persistence, and authentication.
- **Load Testing**: Simulate 5,000+ concurrent users using k6.
- **Failover Testing**: Simulate Redis/node failures and verify continuity.
- **Security Testing**: Verify JWT handling, password encryption, and TLS enforcement.