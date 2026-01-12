# 🤖 Cursor-Rules-Agents

A comprehensive **AI Agent Department** with 68+ specialized Cursor MDC rule files. This collection provides an intelligent multi-agent system where a central **Department Manager** orchestrates specialized agents to build complete applications.

## 🎯 Overview

This project creates an AI "department" structure with:

- **1 Department Manager** - The master orchestrator that coordinates all agents
- **1 Agent Registry** - Complete catalog of all available agents
- **65+ Specialized Agents** - Experts in specific domains (frontend, backend, DevOps, AI/ML, etc.)

When you ask the Department Manager to build something, it:
1. Analyzes your requirements
2. Creates a project plan
3. Assembles the right team of agents
4. Coordinates their work
5. Delivers the completed project

## 📁 Project Structure

```
.cursor/
└── rules/
    ├── agents/                 # 🤖 AI Agent Department (67 agents)
    │   ├── 00-department-manager.mdc
    │   ├── 00-agent-registry.mdc
    │   └── agent-*.mdc         # 65 specialized agents
    │
    ├── ai-ml/                  # 🧠 AI & Machine Learning (37 rules)
    │   ├── langchain.mdc, openai.mdc, huggingface.mdc
    │   ├── pytorch.mdc, tensorflow.mdc, keras.mdc
    │   └── pandas.mdc, numpy.mdc, scikit-learn.mdc
    │
    ├── languages/              # 💻 Programming Languages (12 rules)
    │   ├── typescript.mdc, python.mdc, rust.mdc
    │   ├── go.mdc, java.mdc, cpp.mdc
    │   └── csharp.mdc, kotlin.mdc, swift.mdc
    │
    ├── frameworks/             # ⚙️ Frameworks (51 rules)
    │   ├── frontend/           # React, Vue, Angular, Next.js, Svelte
    │   ├── backend/            # Express, FastAPI, Django, Spring Boot
    │   ├── mobile/             # React Native, Flutter, SwiftUI
    │   └── desktop/            # Electron, Tauri, Qt
    │
    ├── databases/              # 🗄️ Databases (14 rules)
    │   ├── PostgreSQL, MySQL, MongoDB, Redis
    │   └── Elasticsearch, DynamoDB, Prisma
    │
    ├── cloud/                  # ☁️ Cloud Platforms (21 rules)
    │   ├── aws.mdc, azure.mdc, gcp.mdc
    │   └── vercel.mdc, supabase.mdc, firebase.mdc
    │
    ├── infrastructure/         # 🏗️ Infrastructure (5 rules)
    │   └── docker.mdc, kubernetes.mdc, terraform.mdc
    │
    ├── cicd/                   # 🔄 CI/CD Pipelines (5 rules)
    │   └── github-actions.mdc, gitlab-ci.mdc, jenkins.mdc
    │
    ├── testing/                # 🧪 Testing (13 rules)
    │   └── jest.mdc, pytest.mdc, playwright.mdc, cypress.mdc
    │
    ├── monitoring/             # 📊 Monitoring & Observability (4 rules)
    │   └── prometheus.mdc, grafana.mdc, datadog.mdc
    │
    ├── ui-libraries/           # 🎨 UI Component Libraries (10 rules)
    │   └── tailwind.mdc, shadcn.mdc, material-ui.mdc
    │
    ├── game-engines/           # 🎮 Game Development (3 rules)
    │   └── unity.mdc, unreal-engine.mdc, godot.mdc
    │
    └── tools/                  # 🔧 Development Tools (66 rules)
        └── git.mdc, eslint.mdc, prettier.mdc, vscode.mdc
```

> **Note:** Rules are in `.cursor/rules/` so they work immediately when you clone this repo!

## 🏢 Agent Departments

| Department | Agents | Focus |
|------------|--------|-------|
| **Core Development** | 10 | Full-stack, frontend, backend, API, mobile |
| **Language Specialists** | 14 | TypeScript, Python, Go, Rust, React, etc. |
| **Infrastructure** | 7 | DevOps, Cloud, Kubernetes, Terraform |
| **Quality & Security** | 6 | Code review, testing, security auditing |
| **Data & AI** | 7 | Data engineering, ML, LLM, prompt engineering |
| **Developer Experience** | 4 | Documentation, CLI, refactoring |
| **Specialized Domains** | 2 | Blockchain, game development |
| **Business & Product** | 5 | Product management, UX research |
| **Meta-Orchestration** | 6 | Multi-agent coordination |
| **Research & Analysis** | 1 | Technical research |

## 🚀 Quick Start

### Installation

**Option A - Clone the repo:**
```bash
git clone https://github.com/your-repo/Cursor-Rules-Agents.git
cd Cursor-Rules-Agents
# Rules are ready to use in .cursor/rules/
```

**Option B - Copy to existing project:**
```bash
# Copy the entire .cursor folder to your project root
cp -r .cursor /path/to/your/project/
```

### Usage

#### Option 1: Let the Department Manager Handle Everything

Tell the Department Manager what you want to build:

```
@00-department-manager Build me a full-stack e-commerce platform with:
- Next.js frontend with product catalog
- Node.js backend with REST API
- PostgreSQL database
- Stripe payment integration
- User authentication with JWT
- Admin dashboard
```

The Department Manager will:
- Break down the project into phases
- Assign tasks to specialized agents
- Coordinate handoffs between agents
- Ensure quality through code review and testing
- Deliver the complete project

#### Option 2: Direct Agent Invocation

For specific tasks, invoke agents directly:

```
@agent-react-specialist Create a responsive dashboard with data visualization
@agent-backend-developer Build a REST API for user management with authentication
@agent-devops-engineer Set up CI/CD pipeline with GitHub Actions and Docker
@agent-security-auditor Review the codebase for security vulnerabilities
```

#### Option 3: Coordinated Team Tasks

For complex features requiring multiple agents:

```
@agent-multi-agent-coordinator Coordinate frontend and backend teams to build 
a real-time chat feature with WebSocket support, including testing and documentation
```

## 📋 Key Agents Reference

### Core Agents

| Agent | Invoke With | Best For |
|-------|-------------|----------|
| Department Manager | `@00-department-manager` | Complete project orchestration |
| Fullstack Developer | `@agent-fullstack-developer` | End-to-end features |
| Frontend Developer | `@agent-frontend-developer` | React/Vue/Angular UI |
| Backend Developer | `@agent-backend-developer` | APIs, services, databases |
| DevOps Engineer | `@agent-devops-engineer` | CI/CD, deployment, infrastructure |

### Language Experts

| Agent | Invoke With | Expertise |
|-------|-------------|-----------|
| TypeScript Pro | `@agent-typescript-pro` | Advanced types, full-stack TS |
| Python Pro | `@agent-python-pro` | FastAPI, Django, data science |
| React Specialist | `@agent-react-specialist` | React 18+, hooks, performance |
| Next.js Developer | `@agent-nextjs-developer` | App Router, SSR/SSG, RSC |

### AI & Data Agents

| Agent | Invoke With | Expertise |
|-------|-------------|-----------|
| LLM Architect | `@agent-llm-architect` | RAG systems, LLM integration |
| Prompt Engineer | `@agent-prompt-engineer` | Prompt optimization |
| Data Engineer | `@agent-data-engineer` | ETL, data pipelines |
| ML Engineer | `@agent-ml-engineer` | Model training, MLOps |

### Quality & Security

| Agent | Invoke With | Expertise |
|-------|-------------|-----------|
| Code Reviewer | `@agent-code-reviewer` | Code quality, best practices |
| Security Auditor | `@agent-security-auditor` | Vulnerability assessment |
| QA Expert | `@agent-qa-expert` | Test strategy, automation |
| Performance Engineer | `@agent-performance-engineer` | Profiling, optimization |

## ✨ Features

- **🎯 Intelligent Task Delegation** - Department Manager knows which agent is best for each task
- **🔄 Agent Communication** - Built-in protocols for inter-agent coordination
- **✅ Quality Gates** - Automatic code review, security audit, and testing checkpoints
- **🆕 Dynamic Agent Creation** - Can create new specialized agents if needed
- **📊 Progress Tracking** - Status updates and completion reports
- **🛡️ Error Handling** - Error coordinator manages failures and recovery

## 🔧 Project Templates

The Department Manager can quickly scaffold common project types:

### Web Application
```
Agents: fullstack-developer, ui-designer, backend-developer, 
        database-administrator, devops-engineer, qa-expert
Flow: Design → Backend API → Frontend UI → Integration → Testing → Deploy
```

### Mobile App
```
Agents: mobile-developer, ui-designer, backend-developer,
        api-designer, qa-expert, security-auditor
Flow: Design → API → Mobile Dev → Testing → Security Review → Deploy
```

### AI/LLM Application
```
Agents: llm-architect, ai-engineer, prompt-engineer,
        backend-developer, frontend-developer, security-auditor
Flow: Architecture → Model Integration → Prompt Design → UI → Security
```

### Data Platform
```
Agents: data-engineer, database-administrator, backend-developer,
        mlops-engineer, security-engineer, documentation-engineer
Flow: Architecture → Data Pipeline → API Layer → ML Integration → Docs
```

## 📖 Technology Rules (240+)

Beyond agents, this includes technology-specific rules organized into categories:

| Category | Count | Key Technologies |
|----------|-------|------------------|
| **AI & ML** | 37 | LangChain, OpenAI, PyTorch, TensorFlow, Hugging Face, Pandas |
| **Frameworks** | 51 | React, Vue, Next.js, FastAPI, Django, Spring Boot, Flutter |
| **Tools** | 66 | Git, ESLint, Prettier, Webpack, Vite, Docker Compose |
| **Cloud** | 21 | AWS, Azure, GCP, Vercel, Supabase, Firebase |
| **Databases** | 14 | PostgreSQL, MongoDB, Redis, Elasticsearch, Prisma |
| **Testing** | 13 | Jest, Pytest, Playwright, Cypress, Vitest |
| **Languages** | 12 | TypeScript, Python, Rust, Go, Java, C#, Kotlin |
| **UI Libraries** | 10 | Tailwind CSS, shadcn/ui, Material UI, Chakra UI |
| **Infrastructure** | 5 | Docker, Kubernetes, Terraform, Nginx, Ansible |
| **CI/CD** | 5 | GitHub Actions, GitLab CI, Jenkins, CircleCI |
| **Monitoring** | 4 | Prometheus, Grafana, Datadog, Sentry |
| **Game Engines** | 3 | Unity, Unreal Engine, Godot |

## 🤝 Contributing

Feel free to:
- Add new specialized agents
- Improve existing agent prompts
- Add new technology rules
- Report issues or suggest improvements

## 📄 License

[CC0 1.0 Universal](LICENSE) - Public Domain
