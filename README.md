# Node Test API with Docker

## Objective

Create a minimal Node.js API to verify Docker image build and container execution locally.

---

## Project Structure

```
TestApi/
│── Dockerfile
│── package.json
│── server.js
```

---

## 1. Initialize Project

```bash
npm init -y
npm install express
```

---

## 2. Create API Server

**server.js**

```js
const express = require("express");

const app = express();
const PORT = 3000;

app.get("/", (req, res) => {
  res.json({ message: "Docker test API is running" });
});

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

---

## 3. Update package.json

```json
"scripts": {
  "start": "node server.js"
}
```

---

## 4. Create Dockerfile

```Dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

---

## 5. Build Docker Image

```bash
docker build -t test-api .
```

---

## 6. Run Container

```bash
docker run -p 3000:3000 test-api
```

---

## 7. Verify API

Open browser or use curl:

```bash
curl http://localhost:3000
```

Expected response:

```json
{
  "message": "Docker test API is running"
}
```

---

## 8. Debugging

**Check running containers**

```bash
docker ps
```

**View logs**

```bash
docker logs <container_id>
```

**Stop container**

```bash
docker stop <container_id>
```

---

## 9. Optimization (Optional)

Use smaller image:

```Dockerfile
FROM node:18-alpine
```

Ignore unnecessary files:

**.dockerignore**

```
node_modules
npm-debug.log
.git
```

---

## Result

A lightweight Node.js API running inside a Docker container, confirming successful image build and runtime behavior.
