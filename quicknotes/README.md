
# QuickNotes
## A simple note-taking app built with React and Node.js, allowing users to create, view, and delete notes.

## 1. How does React communicate with Node.js?

React sends HTTP requests (using Axios) to the Node.js backend. The backend (using Express) processes the request, performs actions like saving or fetching notes, and sends a response back. This follows a simple request-response pattern.

---

## 2. What’s the difference between REST APIs and WebSockets?

- **REST APIs**: One-way communication. Client sends a request, server responds. Best for basic CRUD operations.
- **WebSockets**: Two-way communication. Server and client stay connected for real-time updates. Great for chat apps or live data.

---

## 3. What does the event loop do in Node.js?

Node.js uses a single-threaded event loop to handle asynchronous operations.
Instead of blocking on I/O tasks, it offloads them and continues executing other code, making it non-blocking and efficient.
---

## 4. How did you handle async calls and state in React?

Using React Hooks:
- `useState` to manage things like notes and input.
- `useEffect` to fetch data when the app loads.

Async functions (with Axios) are used to call the backend and update state based on the response.

---

## 5. What can be improved for production?

- **Database**: Use MongoDB or PostgreSQL instead of in-memory storage.
- **Auth**: Add login and protect routes.
- **Error Handling**: Show better error messages and logs.
- **Security**: Use HTTPS, validate inputs, and secure the API.
- **Deployment**: Host on platforms like Vercel (frontend) and Render or Railway (backend).
