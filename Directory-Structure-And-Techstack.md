# Directory Structure

```
root/
|-- backend/
|   |-- api/
|   |-- rl/
|   |   |-- agents/
|   |   |-- models/
|   |   '-- trainers/
|   |-- envs/
|   |-- utils/
|   |-- main.py
|   '-- requirements.txt
|-- frontend/
|   |-- public/
|   |-- src/
|   |   |-- components/
|   |   |-- pages/
|   |   |-- api/
|   |   |-- App.jsx
|   |   '-- index.css
|   |-- package.json
|   '-- config.js
'-- README.md
```

# Considerations

- React frontend
- Python backend
- REST API using FastAPI for communication of control actions between frontend and backend (i.e., start or stop training, etc.)
- Websocket server to communicate live training progress and gameplay demo to frontend