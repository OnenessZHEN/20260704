# User Dashboard App

A modern, responsive user dashboard built with Next.js, Supabase, and Tailwind CSS.

## Features

- **Responsive Dashboard Layout** - Left sidebar with navigation (Home, Profile, Settings)
- **User Profile Management** - Editable profile fields with Save functionality
- **Supabase Integration** - Full CRUD operations with real-time data sync
- **Authentication** - Secure login/logout with Supabase Auth
- **Modern UI** - Smooth transitions, animations, and clean design
- **Vercel Ready** - Optimized for fast deployment and performance

## Tech Stack

- **Frontend**: Next.js 14, React 18, TypeScript
- **Styling**: Tailwind CSS
- **Backend**: Supabase (PostgreSQL, Auth, Realtime)
- **Deployment**: Vercel

## Getting Started

### Prerequisites

- Node.js 18+ installed
- A Supabase project ([supabase.com](https://supabase.com))
- Git installed

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/user-dashboard-app.git
cd user-dashboard-app
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Set Up Supabase

1. Go to [Supabase](https://supabase.com) and create a new project
2. Navigate to **Settings > API** to find your Project URL and Anon Key
3. Create a `profiles` table in the Supabase SQL Editor:

```sql
CREATE TABLE profiles (
  id UUID REFERENCES auth.users(id) PRIMARY KEY,
  email TEXT,
  full_name TEXT,
  avatar_url TEXT,
  updated_at TIMESTAMP WITH TIME ZONE
);

-- Enable Row Level Security
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;

-- Create policies
CREATE POLICY "Users can view own profile" ON profiles
  FOR SELECT USING (auth.uid() = id);

CREATE POLICY "Users can update own profile" ON profiles
  FOR UPDATE USING (auth.uid() = id);

CREATE POLICY "Users can insert own profile" ON profiles
  FOR INSERT WITH CHECK (auth.uid() = id);
```

### 4. Configure Environment Variables

Copy the example environment file:

```bash
cp .env.local.example .env.local
```

Edit `.env.local` and add your Supabase credentials:

```
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url_here
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key_here
```

### 5. Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Deployment to Vercel

### 1. Push to GitHub

```bash
git add .
git commit -m "Initial commit"
git push origin main
```

### 2. Deploy to Vercel

1. Go to [vercel.com](https://vercel.com) and sign in with GitHub
2. Click **New Project** and import your repository
3. Vercel will automatically detect Next.js
4. Add environment variables:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
5. Click **Deploy**

### 3. Custom Domain (Optional)

1. Go to **Project Settings > Domains**
2. Add your custom domain
3. Update DNS records as instructed

## Project Structure

```
user-dashboard-app/
├── app/
│   ├── dashboard/
│   │   ├── layout.tsx      # Dashboard layout with sidebar
│   │   ├── page.tsx        # Main dashboard page
│   │   ├── profile/
│   │   │   └── page.tsx    # Profile editing page
│   │   └── settings/
│   │       └── page.tsx    # Settings page
│   ├── login/
│   │   └── page.tsx        # Login page
│   ├── globals.css         # Global styles
│   ├── layout.tsx          # Root layout
│   └── page.tsx            # Root redirect
├── components/             # Reusable components
├── lib/
│   └── supabase.ts         # Supabase client & helpers
├── public/                 # Static assets
├── .env.local.example      # Environment variables template
├── next.config.js          # Next.js configuration
├── package.json            # Dependencies
├── postcss.config.js       # PostCSS configuration
├── tailwind.config.js      # Tailwind CSS configuration
└── tsconfig.json           # TypeScript configuration
```

## Database Schema

### Profiles Table

| Column      | Type                     | Description               |
|-------------|--------------------------|---------------------------|
| id          | UUID (PK)                | User ID from auth.users   |
| email       | TEXT                     | User email address        |
| full_name   | TEXT                     | User's full name          |
| avatar_url  | TEXT                     | URL to avatar image       |
| updated_at  | TIMESTAMP WITH TIME ZONE | Last profile update time  |

## Features Overview

### Authentication
- Email/password login and signup
- Session persistence
- Automatic redirect on logout

### Profile Management
- View current profile information
- Edit full name and avatar URL
- Real-time save to Supabase
- Last updated timestamp

### Settings
- Notification preferences
- Dark mode toggle (UI only)
- Settings persistence

### UI/UX
- Responsive design (mobile-friendly)
- Smooth page transitions
- Loading states with spinners
- Error handling with user feedback
- Modern color scheme

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support, email your-email@example.com or create an issue in the GitHub repository.
