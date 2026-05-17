# Fire X Cheats - Management Infrastructure

A modern React-based dashboard application for managing cheat software licenses with role-based access control.

## Features

- **Role-Based Access Control**: Three user roles (Owner, Admin, Reseller) with different permissions
- **Dashboard**: Real-time metrics and activity monitoring
- **Key Generation**: Generate license keys with configurable durations
- **User Management**: Manage admins and resellers
- **Server Control**: Monitor and control server daemons
- **Announcements**: Broadcast system-wide notifications
- **Price Management**: Configure pricing tiers for different license durations
- **Analytics**: Business intelligence and data visualization
- **Responsive Design**: Mobile-friendly with adaptive layouts

## Tech Stack

- **React 18** - UI framework
- **Vite** - Build tool and dev server
- **Tailwind CSS** - Utility-first CSS framework
- **Lucide React** - Icon library

## Installation

1. Navigate to the project directory:
```bash
cd fire-x-cheats
```

2. Install dependencies:
```bash
npm install
```

## Development

Start the development server:
```bash
npm run dev
```

The application will be available at `http://localhost:5173`

## Build for Production

Create an optimized production build:
```bash
npm run build
```

Preview the production build:
```bash
npm run preview
```

## Login Credentials

The application uses hardcoded credentials for demonstration:

- **Owner**: `owner` / `owner123`
- **Admin**: `admin` / `admin123`
- **Reseller**: `reseller` / `reseller123`

## Role Permissions

### Owner
- Full access to all features
- Manage administrators
- Manage resellers
- Server control
- Price setup
- Analytics

### Admin
- Manage resellers
- Generate keys
- Create announcements
- Settings

### Reseller
- Generate keys
- View balance
- Generation history
- Price list
- Settings

## Project Structure

```
fire-x-cheats/
├── public/
├── src/
│   ├── App.jsx          # Main application component
│   ├── main.jsx         # Entry point
│   └── index.css        # Global styles and Tailwind directives
├── index.html           # HTML template
├── package.json         # Dependencies and scripts
├── tailwind.config.js   # Tailwind configuration
├── postcss.config.js    # PostCSS configuration
└── vite.config.js       # Vite configuration
```

## Custom Styling

The project uses custom Tailwind classes defined in `src/index.css`:

- `.glass-panel` - Glassmorphism effect for panels
- `.glass-dropdown` - Glass effect for dropdowns
- `.neon-glow-purple` - Purple neon glow effect
- `.neon-glow-text` - Text glow effect
- `.neon-border-focus` - Focus state with neon border

## Notes

- This is a frontend-only demonstration
- Data is not persisted (uses React state)
- In a production environment, you would need:
  - Backend API for authentication
  - Database for data persistence
  - Secure key generation algorithms
  - Real server monitoring integration
