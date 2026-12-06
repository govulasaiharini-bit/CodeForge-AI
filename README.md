# 🚀 CodeForge AI – AI-Powered Coding Task Factory

## 📌 Project Overview

**CodeForge AI** is an AI-powered Coding Task Factory designed to automate the creation of coding challenges from open-source GitHub repositories.

The project analyzes an existing codebase, identifies its structure and functionality, and generates feature-development task proposals. It aims to create complete coding tasks with clear instructions, test cases, reference solutions, and standardized evaluation packages.

CodeForge AI aims to make coding challenge creation faster, more organized, and more reliable through automation and AI-assisted development.

## 🎯 Project Objectives

- Analyze open-source repositories automatically.
- Generate five different feature-development task proposals.
- Create clear and structured task instructions.
- Generate test cases to evaluate proposed features.
- Prepare reference solutions for validation.
- Package tasks in a Harbor-compatible format.
- Use Docker to provide consistent testing environments.
- Validate task quality and correctness.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| AI / LLM | AI-assisted task generation |
| Git & GitHub | Repository access and version control |
| Docker | Isolated testing environments |
| Harbor | Coding task execution and evaluation |
| JSON | Storing analysis and generated task data |
| Pytest | Automated testing |
| VS Code | Development environment |

## ⚙️ Project Workflow

The CodeForge AI pipeline consists of the following stages:

### 1. Repository Analyzer
- Reads the selected GitHub repository.
- Examines its source code and directory structure.
- Collects information about important modules and functions.
- Produces a structured repository analysis.

### 2. AI Task Generator
- Uses repository analysis to generate task proposals.
- Aims to produce five distinct feature-development tasks.
- Avoids simple bug-fix tasks and duplicate ideas.
- Supports offline draft generation for local development.

### 3. Task Builder
- Organizes task requirements.
- Prepares task instructions.
- Provides a structure for tests and reference solutions.

### 4. Harbor Packager
- Organizes task files into a standardized package structure.
- Prepares the environment configuration.
- Supports integration with Harbor for task evaluation.

### 5. Task Validator
- Checks the generated task structure.
- Helps validate task files and configurations.
- Supports testing of the generated tasks.

## 📂 Project Structure

```text
CodeForge-AI/
│
├── pipeline/
│   ├── repository_analyzer.py
│   ├── task_generator.py
│   ├── task_validator.py
│   └── harbor_packager.py
│
├── config/
│   └── settings.py
│
├── docs/
│   ├── team_workplan.md
│   └── validation_checklist.md
│
├── main.py
├── requirements.txt
├── README.md
└── .env.example
```

*The structure above describes the intended project organization. Actual files may vary depending on the version uploaded.*

## 💻 Installation and Setup

### Prerequisites

Install the following tools:

- Python 3.10 or later
- Git
- Docker Desktop
- Visual Studio Code

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/CodeForge-AI.git
```

### Step 2: Open the Project

```bash
cd CodeForge-AI
```

### Step 3: Create a Virtual Environment

```bash
python -m venv .venv
```

### Step 4: Activate the Virtual Environment

For Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### Step 5: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 6: Run the Project

```bash
python main.py
```

Follow the instructions displayed by the application.

## 🧪 Testing and Validation

CodeForge AI is designed to support automated validation through:

- Repository baseline testing.
- Feature-specific test cases.
- Regression testing.
- Harbor task execution.
- Docker-based environment testing.

The final task packages must be validated to confirm that existing tests continue to pass, new feature tests behave as expected, and reference solutions pass the complete test suite.

## 📊 Expected Output

The intended output of CodeForge AI includes:

1. Repository analysis report.
2. Five distinct coding task proposals.
3. Task instruction files.
4. Feature-specific test cases.
5. Reference solution files.
6. Harbor-compatible task packages.
7. Validation reports.

## 🔐 Configuration and Security

- Keep API keys and credentials private.
- Store local secrets in `.env`.
- Never upload `.env` to GitHub.
- Use `.env.example` to document required configuration variables.
- Do not commit virtual environments or unnecessary cache files.

## 🚀 Future Enhancements

- Improved AI-based task generation.
- Automatic duplicate-task detection.
- Better feature feasibility analysis.
- Automatic test-case generation.
- Improved reference solution generation.
- Automated Harbor validation.
- Detailed task quality reports.
- Support for additional programming languages and repositories.

## 👥 Team

**Project Name:** CodeForge AI  
**Hackathon:** Innodata AI Hackathon 2026  
**Track:** Track 1 – Coding Task Factory  
**Repository:** `pallets/click`

## 🏁 Conclusion

CodeForge AI aims to transform the process of creating coding challenges by combining repository analysis, AI-assisted task generation, automated testing, and standardized packaging.

The project focuses on making coding task creation more efficient, structured, and scalable while maintaining the importance of reliable testing and validation.

---

⭐ **If you find this project interesting, feel free to explore the repository and follow its development.**

*Built as part of the Innodata AI Hackathon 2026.*
