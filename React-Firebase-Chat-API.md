Welcome to the documentation for the React Firebase Chat API. This API enables you to build real-time chat functionality into your React applications using Firebase as the backend.
# Authentication
Authentication is required to use this API. You must sign in with your google account to access chat features.
# Authentication Flow
1. Use Firebase Authentication to authenticate users via Google.
2. Obtain an authentication token (UID) after successful authentication.
# Endpoints
The following endpoints are available for managing chat functionality:
## 'GET /api/chat/messages'
Retrieve chat messages for a specific user.
## Request:
'UID' : The unique identifier for the user.
## Response:
* 200 OK - Successful response containing an array of chat messages.
* 401 Unauthorized - Authentication failure.
* 404 Not Found - User ID not found.
## 'POST /api/chat/messages'
Send a new chat message to a specific user.
## Request:
'UID': The unique identifier for the user.
'message' (Request Body): JSON object with the text property containing the message text.
## Response:
* 200 OK - Successful response containing an array of chat messages.
* 401 Unauthorized - Authentication failure.
* 404 Not Found - User ID not found.
# Real-time Updates
The React Firebase Chat API provides real-time updates for new messages. You can listen for changes to chat rooms using Firebase Realtime Database or Firestore.
