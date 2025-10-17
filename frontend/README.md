# 🎨 Frontend - ML Learning Website

> Interactive React/Next.js application for machine learning education

## 🚀 Quick Start

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Start production server
npm start
```

## 📁 Project Structure

```
frontend/
├── src/
│   ├── app/                    # Next.js 13+ App Router
│   │   ├── (auth)/            # Route groups
│   │   ├── dashboard/         # Protected routes
│   │   └── globals.css        # Global styles
│   ├── components/            # Reusable components
│   │   ├── ui/               # Base UI components
│   │   ├── forms/            # Form components
│   │   └── features/         # Feature-specific components
│   ├── hooks/                # Custom React hooks
│   ├── lib/                  # Utility functions
│   ├── types/                # TypeScript type definitions
│   └── styles/               # Additional stylesheets
├── public/                   # Static assets
├── tests/                    # Test files
└── docs/                     # Frontend documentation
```

## 🛠️ Tech Stack

- **Framework**: Next.js 14 with App Router
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **State Management**: React Query + Zustand
- **Forms**: React Hook Form
- **Animations**: Framer Motion
- **Icons**: Lucide React
- **Testing**: Jest + Testing Library

## 🎯 Key Features

- **Interactive Tutorials**: Step-by-step ML learning paths
- **Code Playground**: In-browser Python/JavaScript execution
- **Visualizations**: Algorithm demonstrations and data plots
- **Progress Tracking**: User learning progress and achievements
- **Responsive Design**: Mobile-first approach

## 📋 Development Guidelines

See [Coding Standards](../../docs/development/coding-standards.md) for detailed guidelines.

### Component Development
1. Create components in appropriate feature folders
2. Use TypeScript for all components
3. Include proper prop types and documentation
4. Write tests for complex components
5. Follow accessibility guidelines

### State Management
- Use React Query for server state
- Use Zustand for client state
- Keep state as local as possible
- Use proper loading and error states

## 🧪 Testing

```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage
npm run test:coverage
```

## 🚀 Deployment

The frontend is deployed to Vercel automatically on push to main branch.

### Environment Variables
Create a `.env.local` file:
```
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_APP_NAME=ML Learning Website
```

---

*Frontend development guidelines and best practices.*
