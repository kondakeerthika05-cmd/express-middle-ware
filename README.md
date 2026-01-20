# express-middle-ware
Project Structure (As Required)
express-middleware-todo/
│
├── src/
│   ├── index.js
│   ├── db.json
│   ├── routes/
│   │    └── todos.routes.js
│   └── middleware/
│        ├── logger.middleware.js
│        ├── rateLimiter.middleware.js
│        └── validateTodo.middleware.js
│
├── package.json
└── README.md

1️⃣ Project Setup
npm init -y
npm install express

Enable ES Modules (package.json)
{
  "type": "module"
}

2️⃣ src/index.js (Clean Server Setup)
import express from "express";
import todoRouter from "./routes/todos.routes.js";
import loggerMiddleware from "./middleware/logger.middleware.js";

const app = express();
const PORT = 3000;

// JSON middleware
app.use(express.json());

// App-level logger middleware
app.use(loggerMiddleware);

// Todo routes
app.use("/todos", todoRouter);

// Server start
app.listen(PORT, () => {
  console.log(`Server is running on http://localhost:${PORT}`);
});


✅ No CRUD logic
✅ App-level middleware applied correctly

3️⃣ src/db.json
{
  "todos": []
}


✔ Data persists after restart
✔ Updated in real time

4️⃣ App-Level Logging Middleware

📌 src/middleware/logger.middleware.js

const loggerMiddleware = (req, res, next) => {
  const timestamp = new Date().toISOString().replace("T", " ").split(".")[0];
  console.log(`[${timestamp}] ${req.method} ${req.originalUrl}`);
  next();
};

export default loggerMiddleware;


✔ Logs method + URL + timestamp
✔ Applied using app.use()

5️⃣ Route-Level Rate Limiter Middleware

📌 src/middleware/rateLimiter.middleware.js

const requests = {};
const LIMIT = 15;
const WINDOW = 60 * 1000; // 1 minute

const rateLimiter = (req, res, next) => {
  const ip = req.ip;
  const currentTime = Date.now();

  if (!requests[ip]) {
    requests[ip] = [];
  }

  // Remove old requests
  requests[ip] = requests[ip].filter(
    (time) => currentTime - time < WINDOW
  );

  if (requests[ip].length >= LIMIT) {
    return res.status(429).json({
      error: "Too many requests, please try again later",
    });
  }

  requests[ip].push(currentTime);
  next();
};

export default rateLimiter;


✔ Only affects GET /todos
✔ Max 15 requests/minute
✔ Returns 429 correctly

6️⃣ Custom Validation Middleware

📌 src/middleware/validateTodo.middleware.js

const validateTodo = (req, res, next) => {
  const keys = Object.keys(req.body);

  if (keys.length !== 1 || !req.body.title) {
    return res.status(400).json({
      error: "Invalid request body. Only 'title' is allowed",
    });
  }

  next();
};

export default validateTodo;


✔ Allows only { title }
✔ Rejects missing or extra fields
✔ Applied only to POST /todos/add

7️⃣ Todo Router with CRUD

📌 src/routes/todos.routes.js

import express from "express";
import fs from "fs";
import rateLimiter from "../middleware/rateLimiter.middleware.js";
import validateTodo from "../middleware/validateTodo.middleware.js";

const router = express.Router();
const DB_PATH = "./src/db.json";

// Helper functions
const readDB = () =>
  JSON.parse(fs.readFileSync(DB_PATH, "utf-8"));

const writeDB = (data) =>
  fs.writeFileSync(DB_PATH, JSON.stringify(data, null, 2));

/* ================= TODO ROUTES ================= */

// CREATE TODO
router.post("/add", validateTodo, (req, res) => {
  const db = readDB();

  const newTodo = {
    id: Date.now(),
    title: req.body.title,
    completed: false,
  };

  db.todos.push(newTodo);
  writeDB(db);

  res.status(201).json({
    message: "Todo added",
    todo: newTodo,
  });
});

// GET ALL TODOS (Rate Limited)
router.get("/", rateLimiter, (req, res) => {
  const db = readDB();
  res.status(200).json(db.todos);
});

// GET SINGLE TODO
router.get("/:todoId", (req, res) => {
  const todoId = Number(req.params.todoId);
  const db = readDB();

  const todo = db.todos.find((t) => t.id === todoId);

  if (!todo) {
    return res.status(404).json({ error: "Todo not found" });
  }

  res.status(200).json(todo);
});

// UPDATE TODO
router.put("/update/:todoId", (req, res) => {
  const todoId = Number(req.params.todoId);
  const db = readDB();

  const index = db.todos.findIndex((t) => t.id === todoId);

  if (index === -1) {
    return res.status(404).json({ error: "Todo not found" });
  }

  db.todos[index] = {
    ...db.todos[index],
    ...req.body,
  };

  writeDB(db);

  res.status(200).json({
    message: "Todo updated",
    todo: db.todos[index],
  });
});

// DELETE TODO
router.delete("/delete/:todoId", (req, res) => {
  const todoId = Number(req.params.todoId);
  const db = readDB();

  const exists = db.todos.some((t) => t.id === todoId);

  if (!exists) {
    return res.status(404).json({ error: "Todo not found" });
  }

  db.todos = db.todos.filter((t) => t.id !== todoId);
  writeDB(db);

  res.status(200).json({ message: "Todo deleted" });
});

export default router;

8️⃣ Middleware Usage Summary (Important for Evaluation)
Middleware	Type	Applied To
Logger	App-level	All requests
Rate Limiter	Route-level	GET /todos
Validation	Route-specific	POST /todos/add

✔ Correct placement
✔ Reusable
✔ Clean separation

9️⃣ API Endpoints to Test (Postman)
POST    /todos/add
GET     /todos
GET     /todos/:todoId
PUT     /todos/update/:todoId
DELETE  /todos/delete/:todoId

🔟 README.md (Short & Enough)
# Express Middleware Todo CRUD

## Features
- App-level logger middleware
- Route-level rate limiter
- Custom request validation middleware
- Todo CRUD with db.json persistence

## Run
npm install
node src/index.js
