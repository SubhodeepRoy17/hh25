# Smart Surplus Food Redistribution Platform

A blockchain-verified food rescue platform connecting food donors and partner NGOs to redistribute surplus food efficiently and transparently.

## Features

- **Real-Time Inventory & Pickup Matching:** Live surplus food listings with geo-proximity pickup matching via Supabase Realtime and REST APIs.
- **Tamper-Evident Tracking:** Smart-contract verification logs to prevent duplicate claims and ensure end-to-end auditability across food handoffs.
- **Role-Based Workflows:** Dedicated dashboards and access controls for **Donors**, **NGOs**, and **Admins**.
- **Expiry Alerts & Analytics:** Automated expiry notifications and SQL analytics dashboards for streamlined pickup coordination.

## Tech Stack

- **Frontend:** Next.js
- **Backend:** Node.js, REST APIs
- **Database & Realtime:** Supabase (PostgreSQL)

## Getting Started

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd <project-folder>
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   Create a `.env.local` file in the root directory and add your Supabase & app credentials:
   ```env
   NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

4. **Run the development server**
   ```bash
   npm run dev
   ```
   Open `http://localhost:3000` in your browser.
