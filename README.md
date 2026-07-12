## 💻 Running the Application Locally

### Prerequisites

Before running the project, make sure you have the following installed:

- Node.js (v16 or later recommended)
- npm (comes with Node.js)
- Git (optional, for cloning the repository)

---

### Step 1: Clone the Repository

```bash
git clone <repository-url>
cd chat-app
```

---

### Step 2: Install Dependencies

#### Install Backend Dependencies

```bash
cd server
npm install
```

#### Install Frontend Dependencies

Open a new terminal:

```bash
cd client
npm install
```

---

### Step 3: Start the Backend Server

From the `server` folder:

```bash
npm start
```

or

```bash
node index.js
```

The server will start on:

```
http://localhost:3001
```

---

### Step 4: Start the Frontend

From the `client` folder:

```bash
npm start
```

The React application will open at:

```
http://localhost:3000
```

---

### Step 5: Open the Application

1. Open your browser and visit:

```
http://localhost:3000
```

2. Enter a **Username**.
3. Enter a **Room ID**.
4. Click **Join Room**.
5. Open another browser window or tab and repeat the steps with the **same Room ID**.
6. Start sending messages in real time.

---

## 🧪 Testing Real-Time Chat

To test messaging between two users:

- Open two browser windows (or one normal window and one Incognito window).
- Join the same Room ID from both windows.
- Send messages from one window.
- Verify they appear instantly in the other window.
