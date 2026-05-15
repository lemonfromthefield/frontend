# Frontend - Fire Station Order Management System

Modern React frontend for managing fire station purchase orders.

## Installation

```bash
npm install
```

## Environment Setup

Copy `.env.example` to `.env`:

```bash
cp .env.example .env
```

Required environment variables:
- `VITE_API_URL` - Backend API URL (e.g., http://localhost:5000/api)
- `VITE_SUPABASE_URL` - Supabase project URL
- `VITE_SUPABASE_ANON_KEY` - Supabase anonymous key

## Development

```bash
npm run dev
```

App will run on `http://localhost:5173`

## Building

```bash
npm run build
npm run preview
```

## Features

### User Roles

1. **Usuario General** - Create and view own tickets
2. **Admin Intermedio** - Manage ticket priorities and validation
3. **Admin General** - Full system access and budget management

### Pages

- **Login Page** - Authentication (register/login)
- **User Dashboard** - View own tickets
- **Kanban Board** - Manage ticket priorities (Admin Intermedio)
- **Budget Panel** - Manage budgets (Admin General)
- **Reports** - Export and analyze data

### Components

- `Header` - Navigation and user info
- `TicketCard` - Individual ticket display
- `PriorityColumn` - Kanban board column
- `LoginForm` - Authentication form

## Styling

The project uses **Tailwind CSS** with a custom color scheme:
- Primary: Red (#dc2626)
- Secondary: Black (#000000)
- Borders: Rounded 2xl/3xl for modern look
- Font: System fonts with bold headers

## State Management

Uses **Zustand** for lightweight state management:

- `useAuthStore` - Authentication and user state
- `useTicketStore` - Ticket data and operations

## API Integration

All API calls go through the centralized `apiClient` which:
- Automatically adds Bearer tokens
- Handles CORS
- Intercepts requests/responses

Services:
- `authService` - Authentication operations
- `ticketService` - Ticket CRUD operations
- `budgetService` - Budget management

## Development Tools

- **Vite** - Build tool
- **React Router** - Navigation
- **Tailwind CSS** - Styling
- **TypeScript** - Type safety
- **ESLint** - Code linting
- **Zustand** - State management
- **Axios** - HTTP client

## Project Structure

```
src/
├── components/  # Reusable React components
├── pages/       # Page components
├── hooks/       # Custom React hooks
├── services/    # API service layer
├── context/     # React context providers
├── types/       # TypeScript types
├── styles/      # Global styles
└── App.tsx      # Main app component
```

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)

## License

MIT
