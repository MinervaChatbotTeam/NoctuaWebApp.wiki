# Noctua Wiki

Welcome to the **Noctua**!

This wiki serves as a centralized hub for documentation, project management, and team collaboration. Use the links below to navigate through the various sections related to this project.

## Table of Contents
- [Project Overview](#project-overview)
- [Development Guide](#development-guide)
- [API Documentation](#api-documentation)
- [Contributing Guidelines](#contributing-guidelines)
- [Team Roles](#team-roles)
- [Version History](#version-history)

---

## Project Overview
- **Project Name**: Noctua
- **Objective**: Briefly describe the purpose of this project.
  - Example: "This project is designed to create an intuitive and interactive chatbot frontend with LLM integration for Minerva students."
- **Tech Stack**: 
  - `React`
  - `Next.js`
  - `Firebase`
  - `Node.js`
- **Current Status**: 
  - Example: "Currently in development, with the integration of Firebase for data management."

---

## Development Guide
### Setting Up the Project
- Clone the repo and install dependencies:
  ```bash
  git clone https://github.com/YourRepo/webappfrontend.git
  cd webappfrontend
  npm install


### Folder Structure
- `pages/`: Contains all the frontend pages.
- `components/`: Reusable React components.
- `api/`: API endpoints.
- `firebase.js`: Firebase integration and configuration.

## API Documentation

### `GET /api/chat/getMessages?chatId=chat1`
- Retrieves all messages for a given chat ID.

#### Parameters:
- **chatId** (string): The unique identifier of the conversation.

#### Response:
```json
{
  "messages": [
    {
      "content": "Hello",
      "role": "user",
      "timestamp": "2024-10-06T00:10:13.144Z"
    }
  ]
}
```


### `GET /api/chat/getMessages?chatId=chat1`
- Retrieves all messages for a given chat ID.


### 'POST/ /api/chat/sendMessage'
- Sends a new message and receives an AI response.

#### Request body:
```json
{
  "chatId": "chat1",
  "message": "Hello"
}
```
### Repsonse:

```json
{
  "messages": [
    {
      "content": "Hello",
      "role": "user",
      "timestamp": "2024-10-06T00:10:13.144Z"
    },
    {
      "content": "Hello, how can I assist you?",
      "role": "assistant",
      "timestamp": "2024-10-06T00:10:13.144Z"
    }
  ]
}
```


