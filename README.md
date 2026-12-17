# 27Four Guitars

27Four Guitars is a custom guitar showcase and consultation website for a South Carolina-based luthier. It includes a responsive home page, available-guitar listings, gallery lightboxes, an about page, newsletter signup, and custom-order/contact forms.

**Live site:** [27Four Guitars](https://www.27fourguitars.com/)

## Project Overview & Screenshot/GIF

The site presents 27Four Guitars' hand-built instruments, recent work, testimonials, custom-build process, and contact options. Newsletter subscriptions and custom-guitar requests are persisted through Supabase, while consultation requests can also trigger a Gmail notification through Nodemailer.


<img width="1880" height="886" alt="20261217_175645" src="https://github.com/user-attachments/assets/2368981d-b2d1-4597-a612-c0ee02e88f16" />

<!-- Screenshot/GIF placeholder: Add an image or GIF here in a future update. -->

## Tech Stack

- **Framework:** SvelteKit 2
- **Frontend:** Svelte 4, Tailwind CSS 4, PostCSS
- **Database/auth services:** Supabase
- **Email:** Nodemailer
- **Build/deployment:** Vite 5, Vercel adapter
- **Node.js:** 18+ recommended
- **TypeScript:** Optional; this project primarily uses JavaScript and Svelte components

## Prerequisites

- Node.js 18 or newer
- npm
- A Supabase project with `newsletter_subscribers` and `guitar_requests` tables
- A Gmail account or app password if email notifications are enabled

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/lawsonguilbeau/27-4_Guitars.git
   cd 27-4_Guitars
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a `.env` file in the project root:

   ```env
   SUPABASE_URL=your_supabase_project_url
   SUPABASE_ANON_KEY=your_supabase_anon_key
   EMAIL_USER=your_gmail_address
   EMAIL_PASS=your_gmail_app_password
   ```

4. Start the local development server:

   ```bash
   npm run dev
   ```

5. Open the local URL printed by Vite, usually `http://localhost:5173`.

## Available Scripts

```bash
npm run dev
npm run build
npm run preview
npm run lint
npm run format
```
