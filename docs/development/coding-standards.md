# 📝 Coding Standards

## 🎯 Overview

This document outlines the coding standards and best practices for the ML Learning Website project. All team members should follow these guidelines to ensure code consistency, readability, and maintainability.

## 🐍 Python (Backend) Standards

### Code Style
- **PEP 8** compliance
- **Line length**: 88 characters (Black formatter default)
- **Indentation**: 4 spaces
- **Import order**: Standard library, third-party, local imports

### Formatting Tools
```bash
# Install formatting tools
pip install black isort flake8

# Format code
black .
isort .

# Lint code
flake8 .
```

### Naming Conventions
- **Variables/Functions**: `snake_case`
- **Classes**: `PascalCase`
- **Constants**: `UPPER_SNAKE_CASE`
- **Private methods**: `_leading_underscore`

### Example
```python
# Good
class UserService:
    MAX_LOGIN_ATTEMPTS = 3
    
    def __init__(self, database: Database):
        self._database = database
    
    def authenticate_user(self, username: str, password: str) -> bool:
        """Authenticate user with username and password."""
        if not self._validate_input(username, password):
            return False
        
        user = self._database.get_user(username)
        return self._verify_password(user, password)
    
    def _validate_input(self, username: str, password: str) -> bool:
        """Validate input parameters."""
        return bool(username and password)

# Bad
class userService:
    def authenticateUser(self, username, password):
        user = self._database.get_user(username)
        return user.password == password
```

### Documentation
- Use **docstrings** for all functions and classes
- Follow **Google docstring** format
- Include **type hints** for all function parameters and returns

## ⚛️ TypeScript/React (Frontend) Standards

### Code Style
- **ESLint** with TypeScript rules
- **Prettier** for code formatting
- **2 spaces** for indentation
- **Semicolons** required

### Formatting Tools
```bash
# Install formatting tools
npm install --save-dev eslint prettier @typescript-eslint/eslint-plugin

# Format code
npm run lint:fix
npm run format
```

### Naming Conventions
- **Components**: `PascalCase`
- **Files**: `kebab-case` for components, `camelCase` for utilities
- **Variables/Functions**: `camelCase`
- **Constants**: `UPPER_SNAKE_CASE`
- **Interfaces**: `PascalCase` with `I` prefix (optional)

### Example
```typescript
// Good
interface UserData {
  id: string;
  username: string;
  email: string;
}

const UserProfile: React.FC<UserProfileProps> = ({ user, onUpdate }) => {
  const [isEditing, setIsEditing] = useState(false);
  
  const handleSave = useCallback((userData: UserData) => {
    onUpdate(userData);
    setIsEditing(false);
  }, [onUpdate]);
  
  return (
    <div className="user-profile">
      {isEditing ? (
        <UserEditForm user={user} onSave={handleSave} />
      ) : (
        <UserDisplay user={user} onEdit={() => setIsEditing(true)} />
      )}
    </div>
  );
};

// Bad
const userProfile = ({ user, onUpdate }) => {
  const [editing, setEditing] = useState(false);
  
  return (
    <div>
      {editing ? <EditForm /> : <DisplayForm />}
    </div>
  );
};
```

### Component Structure
```typescript
// 1. Imports
import React, { useState, useCallback } from 'react';
import { UserData } from '../types/user';

// 2. Interfaces/Types
interface ComponentProps {
  data: UserData;
  onAction: (id: string) => void;
}

// 3. Component
const Component: React.FC<ComponentProps> = ({ data, onAction }) => {
  // 4. Hooks
  const [state, setState] = useState('');
  
  // 5. Event handlers
  const handleClick = useCallback(() => {
    onAction(data.id);
  }, [data.id, onAction]);
  
  // 6. Render
  return (
    <div onClick={handleClick}>
      {data.name}
    </div>
  );
};

export default Component;
```

## 🎨 CSS/Tailwind Standards

### Tailwind CSS Guidelines
- Use **utility classes** over custom CSS
- Create **reusable components** for complex patterns
- Use **CSS variables** for theme customization
- Follow **mobile-first** responsive design

### Example
```tsx
// Good - Using Tailwind utilities
const Button: React.FC<ButtonProps> = ({ variant, children, onClick }) => {
  const baseClasses = 'px-4 py-2 rounded-lg font-medium transition-colors';
  const variantClasses = {
    primary: 'bg-blue-600 text-white hover:bg-blue-700',
    secondary: 'bg-gray-200 text-gray-900 hover:bg-gray-300',
  };
  
  return (
    <button
      className={`${baseClasses} ${variantClasses[variant]}`}
      onClick={onClick}
    >
      {children}
    </button>
  );
};

// Bad - Inline styles
const Button = ({ children, onClick }) => (
  <button
    style={{
      padding: '8px 16px',
      backgroundColor: '#3B82F6',
      color: 'white',
      borderRadius: '8px',
    }}
    onClick={onClick}
  >
    {children}
  </button>
);
```

## 🧪 Testing Standards

### Backend Testing
- **Unit tests**: Test individual functions and methods
- **Integration tests**: Test API endpoints and database interactions
- **Coverage**: Aim for 80%+ code coverage

```python
# Good test example
def test_authenticate_user_success():
    # Arrange
    user_service = UserService(mock_database)
    username = "testuser"
    password = "password123"
    
    # Act
    result = user_service.authenticate_user(username, password)
    
    # Assert
    assert result is True
    mock_database.get_user.assert_called_once_with(username)
```

### Frontend Testing
- **Unit tests**: Test individual components and functions
- **Integration tests**: Test component interactions
- **E2E tests**: Test critical user flows

```typescript
// Good test example
describe('UserProfile', () => {
  it('should display user information correctly', () => {
    const mockUser = {
      id: '1',
      username: 'testuser',
      email: 'test@example.com',
    };
    
    render(<UserProfile user={mockUser} onUpdate={jest.fn()} />);
    
    expect(screen.getByText('testuser')).toBeInTheDocument();
    expect(screen.getByText('test@example.com')).toBeInTheDocument();
  });
});
```

## 📁 File Organization

### Backend Structure
```
backend/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── utils/
│   └── tests/
├── requirements.txt
└── README.md
```

### Frontend Structure
```
frontend/
├── src/
│   ├── components/
│   │   ├── common/
│   │   ├── features/
│   │   └── layout/
│   ├── pages/
│   ├── hooks/
│   ├── utils/
│   ├── types/
│   └── tests/
├── public/
├── package.json
└── README.md
```

## 🔍 Code Review Checklist

### General
- [ ] Code follows project standards
- [ ] No console.log statements in production code
- [ ] Error handling is implemented
- [ ] Security considerations addressed
- [ ] Performance implications considered

### Backend
- [ ] Proper error handling and logging
- [ ] Input validation implemented
- [ ] Database queries are optimized
- [ ] API endpoints are documented
- [ ] Tests are included and passing

### Frontend
- [ ] Components are reusable and modular
- [ ] Props are properly typed
- [ ] State management is appropriate
- [ ] Accessibility considerations
- [ ] Responsive design implemented

## 🚀 Performance Guidelines

### Backend
- Use **database indexes** appropriately
- Implement **caching** for expensive operations
- Use **async/await** for I/O operations
- **Profile** code for bottlenecks

### Frontend
- **Lazy load** components and routes
- **Optimize images** and assets
- Use **React.memo** for expensive components
- Implement **virtual scrolling** for large lists

## 🔒 Security Guidelines

### General
- **Validate** all user inputs
- **Sanitize** data before database operations
- Use **HTTPS** in production
- Implement **rate limiting**

### Authentication
- Use **JWT tokens** with appropriate expiration
- Implement **password hashing** (bcrypt)
- Use **HTTPS only** for authentication
- Implement **session management**

---

*These standards ensure code quality, team collaboration, and maintainable software.*
