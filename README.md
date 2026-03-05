# OCEIMPULSO Beta

Beta de OCEIMPULSO - A Next.js application with Vercel Web Analytics integration.

## Features

- **Next.js 14** - Using the App Router with TypeScript
- **Vercel Web Analytics** - Integrated for tracking page views and user interactions
- **Modern React** - React 18 with Server Components
- **TypeScript** - Full type safety throughout the application
- **ESLint** - Code quality and consistency

## Getting Started

First, install the dependencies:

```bash
npm install
```

Then, run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Vercel Web Analytics

This project has Vercel Web Analytics pre-configured. The `<Analytics />` component is integrated in the root layout (`app/layout.tsx`).

### How it works

The Analytics component from `@vercel/analytics/next` is included in the root layout and will automatically:
- Track page views
- Monitor Web Vitals (Core Web Vitals)
- Provide real-time analytics data in your Vercel dashboard

### Viewing Analytics Data

1. Deploy your app to Vercel
2. Go to your project dashboard on Vercel
3. Navigate to the **Analytics** tab
4. Enable Web Analytics if not already enabled

Analytics data will be available after deployment and user visits.

## Build

To create a production build:

```bash
npm run build
```

To start the production server:

```bash
npm start
```

## Deploy to Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new).

```bash
vercel deploy
```

Check out the [Next.js deployment documentation](https://nextjs.org/docs/deployment) for more details.

## Project Structure

```
oceimpulso-beta/
├── app/
│   ├── layout.tsx      # Root layout with Analytics component
│   ├── page.tsx        # Home page
│   └── globals.css     # Global styles
├── public/             # Static assets
├── package.json        # Project dependencies
├── tsconfig.json       # TypeScript configuration
├── next.config.js      # Next.js configuration
└── .eslintrc.json      # ESLint configuration
```

## Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [Vercel Analytics Documentation](https://vercel.com/docs/analytics)
- [React Documentation](https://react.dev)
