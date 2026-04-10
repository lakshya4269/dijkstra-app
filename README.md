# Dijkstra Shortest Path Visualizer

A full-stack mini project — Node.js backend + vanilla HTML/CSS/JS frontend using vis.js for graph rendering.

---

## Folder Structure
```
dijkstra-app/
├── backend/
│   ├── server.js        ← Express API + Dijkstra algorithm
│   └── package.json
└── frontend/
    └── index.html       ← Complete UI (HTML + CSS + JS)
```

---

## How to Run

### 1 — Install backend dependencies
```bash
cd dijkstra-app/backend
npm install
```

### 2 — Start the backend
```bash
node server.js
# Output: ✅ Dijkstra backend running → http://localhost:3001
```

### 3 — Open the frontend
Open `dijkstra-app/frontend/index.html` directly in your browser.
No build step needed — pure HTML/JS.

> The frontend calls http://localhost:3001 so the backend must be running first.

---

## REST API Reference

| Method | Endpoint       | Body                   | Description     |
|--------|----------------|------------------------|-----------------|
| POST   | /addNode       | { id, label }          | Add a node/city |
| POST   | /addEdge       | { from, to, weight }   | Add an edge     |
| POST   | /shortest-path | { source, target }     | Run Dijkstra    |
| GET    | /graph         | —                      | View graph      |
| DELETE | /reset         | —                      | Clear graph     |

---

## Sample Input / Output

Graph auto-loads on start with 5 Indian cities.

Request: POST /shortest-path { "source":"A", "target":"E" }

Response:
{
  "path": ["A","B","D","E"],
  "distance": 12,
  "steps": [ ...step objects... ],
  "complexity": { "time": "O((V+E)logV)", "space": "O(V)" }
}

---

## Algorithm Complexity

Time  : O((V + E) log V)
Space : O(V)

Where V = number of nodes, E = number of edges.
