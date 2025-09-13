# Microservices Chat Application

A distributed chat application built with **Node.js**, **RabbitMQ**, **Docker**, and **Nginx** to demonstrate a hands-on microservices architecture.

## Features
- **User Service**: Handles user registration, authentication (JWT), and status tracking.
- **Chat Service**: Provides real-time messaging via Socket.io and persists messages in MongoDB.
- **Notification Service**: Sends notifications when users are offline using RabbitMQ pub-sub.
- **Message Broker**: RabbitMQ for reliable, asynchronous inter-service communication.
- **Deployment**: Services containerized with Docker and routed through Nginx.

## Tech Stack
- Node.js, Express, TypeScript
- RabbitMQ
- Docker, Nginx
- MongoDB
- Socket.io
- JWT Authentication

## Getting Started
1. Clone the repository:
   ```bash
   git clone https://github.com/Saransh1524/chat-server-microservices.git
   cd chat-server-microservices
