# Docker for Beginner Dev - Todo App Project

A comprehensive full-stack Todo application demonstrating Docker and containerization best practices for beginners.

## 📁 Project Structure

```
docker-for-beginner-dev/
├── multi-container/                    # Main application directory
│   ├── my-app/                         # Next.js application
│   │   ├── src/
│   │   │   ├── app/
│   │   │   │   ├── page.tsx           # Main Todo UI
│   │   │   │   ├── layout.tsx         # Layout wrapper
│   │   │   │   ├── globals.css        # Global styles
│   │   │   │   └── api/todos/
│   │   │   │       ├── route.ts       # GET all & POST new todos
│   │   │   │       └── [id]/route.ts  # GET, PUT, DELETE single todo
│   │   │   ├── lib/
│   │   │   │   └── mongodb.ts         # MongoDB connection handler
│   │   │   └── models/
│   │   │       └── Todo.ts            # Todo schema & validation
│   │   ├── public/                    # Static assets
│   │   ├── Dockerfile                 # Multi-stage build config
│   │   ├── package.json               # Dependencies
│   │   ├── tsconfig.json              # TypeScript config
│   │   ├── next.config.ts             # Next.js config
│   │   └── .env.local                 # Local environment (git-ignored)
│   ├── docker-compose.yml             # Multi-container orchestration
│   ├── .env                           # Docker environment (git-ignored)
│   ├── .env.example                   # Environment template
│   ├── .gitignore                     # Git ignore rules
│   └── README.md                      # Detailed project documentation
└── README.md                          # This file
```

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose installed
- macOS/Linux/Windows with Docker Desktop

### Step 1: Clone or Navigate to Project
```bash
cd docker-for-beginner-dev/multi-container
```

### Step 2: Configure Environment
```bash
# Copy the example environment file
cp .env.example .env

# Update credentials if needed (optional for local dev)
# Default: admin / password
```

### Step 3: Start Services
```bash
docker-compose up -d
```

### Step 4: Access Application
- **Todo App**: http://localhost:3000
- **MongoDB**: localhost:27017

### Step 5: View Logs
```bash
docker-compose logs -f
```

### Step 6: Stop Services
```bash
docker-compose down
```

## 📦 What's Included

### Frontend
- **Next.js 16.2.2** - React framework with SSR & API routes
- **React 19.2.4** - UI building library
- **Tailwind CSS 4** - Utility-first CSS framework
- **TypeScript 5** - Type-safe development

### Backend
- **Node.js 18 Alpine** - Lightweight runtime
- **Next.js API Routes** - Serverless backend
- **Mongoose 8.0** - MongoDB ODM with validation

### Database
- **MongoDB Latest** - NoSQL database
- **Persistent volumes** - Data survives container restarts

### DevOps
- **Docker** - Container runtime
- **Docker Compose** - Multi-container orchestration
- **pnpm** - Fast package manager

## 🔌 API Reference

### Get All Todos
```bash
curl http://localhost:3000/api/todos
```

### Create Todo
```bash
curl -X POST http://localhost:3000/api/todos \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Learn Docker",
    "description": "Complete Docker for beginners guide"
  }'
```

### Get Single Todo
```bash
curl http://localhost:3000/api/todos/{id}
```

### Update Todo
```bash
curl -X PUT http://localhost:3000/api/todos/{id} \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Updated Title",
    "completed": true
  }'
```

### Delete Todo
```bash
curl -X DELETE http://localhost:3000/api/todos/{id}
```

## 🗄️ Database

### MongoDB Details
- **Host**: mongo (in Docker network)
- **Port**: 27017
- **Username**: admin (configurable)
- **Password**: password (configurable)
- **Database**: todoapp
- **URL**: `mongodb://admin:password@mongo:27017/todoapp?authSource=admin`

### Access MongoDB Shell
```bash
docker exec -it todoapp-mongo mongosh -u admin -p password --authenticationDatabase admin

# Inside MongoDB shell
use todoapp
db.todos.find()
```

## 📝 Todo Model Structure

```typescript
{
  _id: ObjectId,
  title: string,           // Required, max 100 chars
  description?: string,    // Optional, max 500 chars
  completed: boolean,      // Default: false
  createdAt: Date,
  updatedAt: Date
}
```

## 🐳 Docker Commands

### View Container Status
```bash
docker-compose ps
```

### View Logs
```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f next-app
docker-compose logs -f mongo
```

### Rebuild Images
```bash
docker-compose down
docker-compose up -d --build
```

### Access Container Shell
```bash
# Next.js app
docker exec -it todoapp-next sh

# MongoDB
docker exec -it todoapp-mongo mongosh -u admin -p password --authenticationDatabase admin
```

### Remove Everything (Clean Slate)
```bash
docker-compose down -v
# -v flag removes volumes (database data)
```

## 🔧 Development

### Local Development (Without Docker)

#### Install Dependencies
```bash
cd multi-container/my-app
pnpm install
```

#### Start Development Server
```bash
pnpm dev
```
- App: http://localhost:3000
- Requires MongoDB running separately

#### Build for Production
```bash
pnpm build
pnpm start
```

### Environment Variables

#### `.env.local` (My App)
```env
MONGODB_URI=mongodb://admin:password@mongo:27017/todoapp?authSource=admin
NODE_ENV=development
NEXT_PUBLIC_API_URL=http://localhost:3000
```

#### `.env` (Root - Docker Compose)
```env
MONGO_INITDB_ROOT_USERNAME=admin
MONGO_INITDB_ROOT_PASSWORD=password
MONGO_INITDB_DATABASE=todoapp
MONGODB_URI=mongodb://admin:password@mongo:27017/todoapp?authSource=admin
NODE_ENV=production
NEXT_PUBLIC_API_URL=http://localhost:3000
```

## ⚠️ Troubleshooting

### MongoDB Connection Error
```bash
# Check if MongoDB is running
docker-compose ps

# View MongoDB logs
docker-compose logs mongo

# Wait for health check to pass
docker-compose logs mongo | grep "health"
```

### Port Already in Use
```bash
# Change ports in docker-compose.yml
# Application port: 3000 → 3001
# MongoDB port: 27017 → 27018

docker-compose down
docker-compose up -d
```

### Cannot Connect to MongoDB
```bash
# Verify network connectivity
docker network ls
docker network inspect todoapp-network

# Check environment variables
docker exec todoapp-next env | grep MONGODB
```

### Clear Database
```bash
docker volume rm multi-container_mongo_data
docker-compose up -d
```

### Build Failures
```bash
# Clean and rebuild
docker-compose down -v
rm my-app/node_modules
pnpm install
docker-compose up -d --build
```

## 📚 Learning Resources

### Docker
- [Docker Documentation](https://docs.docker.com)
- [Docker Compose Guide](https://docs.docker.com/compose)
- [Dockerfile Best Practices](https://docs.docker.com/develop/dev-best-practices/dockerfile_best-practices)

### Next.js
- [Next.js Documentation](https://nextjs.org/docs)
- [API Routes](https://nextjs.org/docs/app/building-your-application/routing/route-handlers)
- [Environment Variables](https://nextjs.org/docs/app/building-your-application/configuring/environment-variables)

### MongoDB
- [MongoDB Documentation](https://docs.mongodb.com)
- [Mongoose ODM](https://mongoosejs.com)
- [Schema Validation](https://mongoosejs.com/docs/validation.html)

### TypeScript
- [TypeScript Handbook](https://www.typescriptlang.org/docs)
- [React + TypeScript](https://react.dev/learn/typescript)

## ✨ Features

- ✅ Full-stack JavaScript/TypeScript application
- ✅ RESTful API with CRUD operations
- ✅ MongoDB persistence with Mongoose validation
- ✅ Modern React with hooks
- ✅ Responsive Tailwind CSS design
- ✅ Type-safe development
- ✅ Docker containerization
- ✅ Multi-container orchestration
- ✅ Environment variable configuration
- ✅ Production-ready setup

## 🔐 Security Notes

### Development
- Default credentials safe for local development
- `.env` files git-ignored automatically
- No sensitive data in source code

### Production
⚠️ **Before deploying to production:**
1. Change MongoDB credentials in `.env`
2. Use strong passwords
3. Enable MongoDB authentication
4. Use HTTPS for API endpoints
5. Implement rate limiting
6. Add CORS configuration
7. Use environment-specific configs
8. Never commit `.env` files
9. Use Docker secrets or external secret management
10. Enable MongoDB encryption at rest

## 📄 License

This project is created for educational purposes.

## 🤝 Contributing

To improve this beginner-friendly project, feel free to:
1. Report issues
2. Suggest improvements
3. Add more learning resources
4. Enhance documentation

## 📧 Support

For issues or questions:
1. Check the troubleshooting section
2. Review Docker and Next.js documentation
3. Check container logs: `docker-compose logs -f`
4. Verify environment variables are set correctly

---

**Start building with Docker today!** 🐳
