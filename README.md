# 🎨 PixelForge AI

> A smart AI image editor for creating and customizing photos with ease.

🔗 **Live Demo:** [pixelforge-ai1.vercel.app](https://pixelforge-ai1.vercel.app)

---

## About

**PixelForge AI** is a modern, browser-based image editing and AI-assisted image generation platform built with **Next.js 14 (App Router + TypeScript)**. It provides a full-featured workspace for creating, editing, managing, and enhancing images — backed by secure authentication, cloud image storage, and a serverless database.

---

## Tech Stack

| Layer               | Technology                          |
|---------------------|-------------------------------------|
| Framework           | Next.js 14 (App Router, TypeScript) |
| UI Components       | shadcn/ui (Radix UI + Tailwind CSS) |
| Canvas / Editor     | Fabric.js                           |
| Authentication      | Clerk                               |
| Backend / Database  | Convex                              |
| Image Storage & CDN | ImageKit                            |
| Styling             | Tailwind CSS                        |

---

## Features

- 🖼️ Canvas-based image editor powered by Fabric.js (layers, tools, transformations)
- 🤖 AI-assisted image generation and enhancement workflows
- 🔐 Secure user authentication and session management via Clerk
- 📁 Project-based organization for managing multiple workspaces
- ☁️ Cloud image uploads with fast CDN delivery via ImageKit
- ⚡ Serverless backend and real-time data with Convex
- 🎨 Consistent, accessible UI built with shadcn/ui

---

## Project Structure

```
pixelforge-ai/
├── app/               # Next.js App Router — pages and layouts
├── components/        # Reusable UI components
├── context/           # React context providers
├── convex/            # Convex backend functions and schema
├── hooks/             # Custom React hooks
├── lib/               # Utility functions and shared logic
├── public/            # Static assets
├── proxy.ts           # API proxy configuration
├── next.config.ts     # Next.js configuration
└── tsconfig.json      # TypeScript configuration
```

---

## Getting Started

### Prerequisites

- Node.js **18+**
- npm, pnpm, or yarn
- Active accounts for:
  - [Clerk](https://clerk.com) — Authentication
  - [Convex](https://convex.dev) — Backend & Database
  - [ImageKit](https://imagekit.io) — Image Storage & CDN

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/KrishhR/pixelforge-ai.git
   cd pixelforge-ai
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

### Environment Variables

Create a `.env.local` file in the root directory and add the following:

```env
# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key

# Convex
NEXT_PUBLIC_CONVEX_URL=your_convex_deployment_url

# ImageKit
NEXT_PUBLIC_IMAGEKIT_PUBLIC_KEY=your_imagekit_public_key
IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
NEXT_PUBLIC_IMAGEKIT_URL_ENDPOINT=your_imagekit_url_endpoint
```

> Get your keys from the respective dashboards: [Clerk](https://dashboard.clerk.com), [Convex](https://dashboard.convex.dev), [ImageKit](https://imagekit.io/dashboard).

### Running the App

```bash
npm run dev
```

The app will be available at `http://localhost:3000`.

---

## Contributing

Contributions are welcome! To get started:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## License

This project is open source. Feel free to use and build upon it.
