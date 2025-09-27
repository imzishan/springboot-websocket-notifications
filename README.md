🔔 Spring Boot WebSocket Notification System
This project is a real-time notification system built using Spring Boot and WebSockets, with a simple HTML/JavaScript frontend for testing.
It demonstrates how to establish live, bidirectional communication between a backend service and multiple clients without page refreshes.

🚀 Features
Real-time notifications using raw WebSocket protocol

Broadcast messages to all connected clients

Lightweight HTML/JS test client (no frameworks required)

Clean and extensible Spring Boot backend

📂 Project Structure
Backend: Spring Boot application with a plain WebSocket handler

Frontend: index.html file for sending and receiving live notifications

▶️ How to Run
Clone the repository:

git clone https://github.com/imzishan/springboot-websocket-notifications.git
cd springboot-websocket-notifications
Start the backend:

mvn spring-boot:run
Open index.html in your browser.

Type a message → all connected clients receive it instantly.

💡 Use Cases
Notification popups for web apps

Real-time chat applications

System alerts or broadcast messages
