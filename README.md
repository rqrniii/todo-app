# Task Management

TaskGenius is a full-stack application with AI-powered task generation, deployed on a self-managed Kubernetes. The application demonstrates modern cloud-native architecture with microservices, container orchestration, and CI/CD automation.

- User Authentication - Secure JWT-based authentication
- Task Management - Full CRUD operations for todos
- AI Integration - OpenAI GPT-4 powered task generation
- Cloud Native - Deployed on Kubernetes with high availability
- Auto-scaling - Multiple replicas with load balancing

# Local Development 

Backend Services
**Auth Service**
```bash
cd services/auth-service
go run main.go
```

**Todo Service**
```bash
cd services/todo-service
go run main.go
```

**AI Service**
```bash
cd services/ai-service
go run main.go
```

**Frontend**
```bash
cd services/frontend
bun install
bun run dev
```