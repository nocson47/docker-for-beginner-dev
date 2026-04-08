# Todo App - Docker Setup Guide

## Overview
This is a full-stack Todo application with:
- **Frontend**: Next.js 16 with React 19
- **Backend**: Next.js API Routes
- **Database**: MongoDB
- **Containerization**: Docker & Docker Compose

## Project Structure
```
multi-container/
├── my-app/                         # Next.js application
│   ├── src/
│   │   ├── app/
│   │   │   ├── page.tsx           # Main Todo UI
│   │   │   ├── api/todos/
│   │   │   │   ├── route.ts       # Get all & Create todos
│   │   │   │   └── [id]/route.ts  # Get, Update, Delete single todo
│   │   ├── lib/
│   │   │   └── mongodb.ts         # MongoDB connection
│   │   └── models/
│   │       └── Todo.ts            # Todo schema
│   ├── Dockerfile                 # Docker image config
│   └── package.json               # Dependencies
├── docker-compose.yml             # Multi-container orchestration
└── ...
```

## Technologies
- **Node.js 18 Alpine**: Lightweight Node runtime
- **Next.js 16.2.2**: React framework with SSR & API routes
- **Mongoose 8.0**: MongoDB ODM
- **MongoDB Latest**: NoSQL database
- **Axios**: HTTP client
- **Tailwind CSS**: Styling
- **TypeScript**: Type-safe development

## API Endpoints

### GET /api/todos
Fetch all todos
```bash
curl http://localhost:3000/api/todos
```

### POST /api/todos
Create a new todo
```bash
curl -X POST http://localhost:3000/api/todos \
  -H "Content-Type: application/json" \
  -d '{"title":"My Todo","description":"Details here"}'
```

### GET /api/todos/:id
Get a specific todo
```bash
curl http://localhost:3000/api/todos/{id}
```

### PUT /api/todos/:id
Update a todo
```bash
curl -X PUT http://localhost:3000/api/todos/{id} \
  -H "Content-Type: application/json" \
  -d '{"title":"Updated","completed":true}'
```

### DELETE /api/todos/:id
Delete a todo
```bash
curl -X DELETE http://localhost:3000/api/todos/{id}
```

## Getting Started

### Prerequisites
- Docker & Docker Compose installed
- macOS/Linux/Windows with Docker Desktop

### Running the Application

1. **Navigate to the project directory**
   ```bash
   cd /Users/forson47/docker-for-beginner-dev/multi-container
   ```

2. **Start all services**
   ```bash
   docker-compose up -d
   ```

3. **Access the application**
   - Application: http://localhost:3000
   - MongoDB: localhost:27017

4. **View logs**
   ```bash
   docker-compose logs -f
   ```

5. **Stop services**
   ```bash
   docker-compose down
   ```

### Environment Variables
```env
MONGODB_URI=mongodb://admin:password@mongo:27017/todoapp?authSource=admin
NODE_ENV=production
```

### MongoDB Credentials
- **Username**: admin
- **Password**: password
- **Database**: todoapp
- **Connection URL**: mongodb://admin:password@mongo:27017/todoapp?authSource=admin

## Development

### Install Dependencies
```bash
cd my-app
pnpm install
```

### Run Development Server
```bash
pnpm dev
```

### Build for Production
```bash
pnpm build
```

### Run Production Build
```bash
pnpm start
```

## Docker Commands

### Build Image
```bash
docker build -t todoapp:latest ./my-app
```

### View Container Logs
```bash
docker-compose logs next-app    # Next.js logs
docker-compose logs mongo        # MongoDB logs
```

### Access MongoDB Shell
```bash
docker exec -it todoapp-mongo mongosh -u admin -p password --authenticationDatabase admin
```

### Rebuild Containers
```bash
docker-compose down
docker-compose up -d --build
```

## Features
- ✅ Create todos with title and description
- ✅ View all todos
- ✅ Mark todos as complete/incomplete
- ✅ Delete todos
- ✅ Persistent MongoDB storage
- ✅ Type-safe API with TypeScript
- ✅ Beautiful Tailwind UI
- ✅ Docker containerization
- ✅ Multi-container orchestration

## Troubleshooting

### MongoDB Connection Error
- Ensure MongoDB container is running: `docker-compose ps`
- Check logs: `docker-compose logs mongo`
- Wait for health check to pass (10-15 seconds)

### Port Already in Use
- Change ports in docker-compose.yml:
  ```yaml
  ports:
    - "3001:3000"  # Change left port to avoid conflicts
    - "27018:27017"
  ```

### Clear Database
```bash
docker volume rm multi-container_mongo_data
docker-compose up -d
```

## Additional Resources
- [Next.js Documentation](https://nextjs.org/docs)
- [MongoDB Documentation](https://docs.mongodb.com)
- [Docker Documentation](https://docs.docker.com)
- [TypeScript Documentation](https://www.typescriptlang.org)
