# Contributing Guide

Thank you for your interest in contributing to this project.

This document explains how to set up your development environment and follow the contribution workflow.

---

## 1. Clone the Repository

```bash
git clone https://github.com/ckl67/skoreflow.git
cd skoreflow
```

---

## 2. Prerequisites

Make sure you have the following installed:

- Go (programming language and compiler)

---

## 3. Remove Previous Go Installation

Before installing a clean version:

```bash
sudo apt remove golang-go golang
sudo rm -rf /usr/local/go
```

---

## 4. Install Go

It is not recommended to install Go using snap.

```bash
wget https://go.dev/dl/go1.24.0.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.24.0.linux-amd64.tar.gz
```

### Verify installation

```bash
go version
```

---

## 5. Backend Setup

Clean and synchronize dependencies:

```bash
go clean -modcache
go mod tidy
```

### Explanation

- go clean -modcache clears the module cache  
- go mod tidy removes unused dependencies and installs missing ones  

---

## 6. Frontend Setup (React)

Go to the frontend directory and install dependencies:

```bash
cd frontend
npm install
```

Run the development server:

```bash
npm run dev
```

---

## 8. Branching Strategy

- main: production-ready code  
- dev: integration branch  
- feature branches: feature/<name>  

Example:

```bash
git checkout -b feature/add-auth-endpoint
```

---

## 9. Commit Guidelines

Use clear and structured commit messages:

type(scope): description

### Examples

```
feat(auth): add login endpoint
fix(user): correct validation bug
refactor(sheet): improve file handling
```

---

## 10. Pull Request Rules

Before submitting a pull request:

- Ensure the project builds successfully  
- Run:

```bash
go mod tidy
```

- Keep pull requests small and focused  
- Provide a clear description:
  - what was done  
  - why  
  - any side effects  

---

## 11. Code Style

- Follow standard Go conventions (gofmt, go vet)  
- Keep functions small and focused  
- Avoid unnecessary abstractions  
- Use explicit error handling  

---

## 12. Testing

Run tests:

```bash
go test ./...
```

---

## 13. Notes

- Avoid breaking existing APIs  
- Maintain consistency with the current architecture  
- Prefer readability over cleverness  

---

## 14. Questions

If something is unclear, open an issue or start a discussion.