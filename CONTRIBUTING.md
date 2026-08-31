# Contributing to MindSeek

Thank you for your interest in contributing to MindSeek! We welcome contributions from the community.

## 🚀 Quick Start

1. Fork the repository
2. Clone your fork: `git clone https://github.com/YOUR_USERNAME/mindseek.git`
3. Create a branch: `git checkout -b feature/your-feature-name`
4. Make your changes
5. Commit: `git commit -m "Add your feature"`
6. Push: `git push origin feature/your-feature-name`
7. Open a Pull Request

## 📋 Development Setup

### Prerequisites
- Node.js 18+
- Python 3.10+
- Docker (optional)

### Frontend (Next.js)
```bash
cd apps/web
npm install
npm run dev
```

### Backend (FastAPI)
```bash
cd apps/api
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload
```

## 🎯 Areas to Contribute

### 1. New Skills
Create new search skills for different domains:
- Medical Search
- Legal Search
- Travel Search
- Shopping Search
- Business Search

See `packages/skills/` for examples.

### 2. Prompt Templates
Add new prompt templates to the engine:
- Research templates
- Creative writing templates
- Analysis templates
- Technical documentation templates

### 3. UI/UX Improvements
- Better search interface
- Mobile responsiveness
- Dark/light theme
- Accessibility improvements

### 4. Documentation
- API documentation
- User guides
- Tutorial videos
- Translation to other languages

### 5. Bug Fixes
- Report issues
- Fix bugs
- Improve error handling

## 📝 Code Guidelines

### Python
- Follow PEP 8
- Use type hints
- Write docstrings
- Add tests

### TypeScript/JavaScript
- Use ESLint configuration
- Follow existing code style
- Add JSDoc comments
- Write unit tests

## 🧪 Testing

```bash
# Run all tests
npm run test

# Run backend tests
pytest

# Run frontend tests
npm run test:frontend
```

## 📄 Commit Message Format

```
type(scope): subject

body (optional)

footer (optional)
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: Code style
- `refactor`: Code refactoring
- `test`: Tests
- `chore`: Maintenance

Example:
```
feat(skills): add medical search skill

Add a new skill for searching medical information from PubMed,
WebMD, and other medical sources.
```

## 🏆 Recognition

Contributors will be:
- Listed in CONTRIBUTORS.md
- Mentioned in release notes
- Added to our Hall of Fame

## 💬 Questions?

- Open an issue
- Join our Discord
- Email: hello@mindseek.ai

Thank you for contributing! 🎉
