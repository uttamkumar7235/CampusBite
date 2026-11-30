# 🍽️ CampusBite — Smart College Canteen Ordering System

CampusBite is a modern college canteen food ordering platform that simplifies the process of ordering and preparing food on campus. Students can browse food items, add them to their cart, place orders, and track their order status, while canteen staff can view incoming orders and update their preparation progress.

Built with a responsive glassmorphism interface, CampusBite aims to make campus food ordering faster, easier, and more convenient.

## 📸 Screenshots

### Homepage

![CampusBite homepage](screenshots/homepage.png)

### Canteen Menu

![CampusBite canteen menu](screenshots/canteen-menu.png)

## ✨ Features

### 🎓 Student Panel
- Browse food items with images, descriptions, prices, and categories.
- Search and explore the available menu.
- Add food items to the cart and manage quantities.
- Place food orders.
- View order details and track order status.

### 👨‍🍳 Chef / Canteen Admin Panel
- View incoming student orders.
- Check ordered food items and quantities.
- Update order preparation status.
- Help students track the progress of their orders.

### 🎨 User Interface
- Modern glassmorphism design.
- Responsive layout for desktop and mobile devices.
- Food cards with images, prices, and descriptions.
- Intuitive navigation for students and canteen staff.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React | User interface |
| TypeScript | Type-safe development |
| Vite | Development server and build tool |
| Tailwind CSS | Styling and responsive layouts |
| Supabase | Backend services and database, where configured |
| Netlify | Deployment and hosting |

## 📁 Project Structure

The structure may vary slightly depending on the current implementation.

```text
CampusBite/
├── public/
├── screenshots/
│   ├── homepage.png
│   └── canteen-menu.png
├── src/
│   ├── assets/
│   │   └── images/
│   ├── components/
│   ├── data/
│   ├── pages/
│   ├── types/
│   └── ...
├── .env.example
├── .gitignore
├── index.html
├── package.json
├── package-lock.json
├── vite.config.ts
└── README.md
```

## 🚀 Getting Started

Follow these steps to run CampusBite locally.

### Prerequisites

Install the following:

- [Node.js](https://nodejs.org/) — use a version compatible with your project dependencies.
- npm — included with Node.js.
- [Git](https://git-scm.com/) — optional, for cloning the repository.

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd CampusBite
```

Replace `YOUR_GITHUB_REPOSITORY_URL` with your actual GitHub repository URL.

Alternatively, download and extract the repository ZIP file.

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the project root, alongside `package.json`.

Copy the required variable names from `.env.example` into `.env` and supply your own configuration values.

For example, if your project uses Supabase, the variables might look like:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_publishable_or_anon_key
```

**Important:** These are example variable names. Use the exact names expected by your application's code and `.env.example` file.

Never commit your real `.env` file or expose Supabase service-role keys, database passwords, or other server secrets in frontend code.

If your application uses Supabase, make sure the required tables, authentication settings, and database security policies are configured.

### 4. Start the Development Server

```bash
npm run dev
```

Open the local URL displayed in your terminal. Depending on the project's configuration, it may be:

```text
http://localhost:3000
```

or another port, such as `5173`.

### 5. Build for Production

```bash
npm run build
```

Vite generates the production build in the configured output directory, typically `dist/`.

## 🧪 Testing

After starting the application, verify the following:

- The food menu and images load correctly.
- Students can add items to the cart and place orders.
- Orders appear in the Chef panel.
- Canteen staff can update order statuses.
- Updated statuses appear in the Student panel.
- Authentication and role permissions work correctly, if configured.
- Data persists after refreshing the page.

## 🌐 Deployment

CampusBite can be deployed to a compatible hosting platform such as [Netlify](https://www.netlify.com/).

Typical deployment steps:

1. Push the project to GitHub.
2. Import the repository into Netlify.
3. Set the build command to `npm run build`.
4. Set the publish directory to `dist`, if that is your Vite output directory.
5. Configure the required production environment variables in Netlify.
6. Deploy the application and test the production URL.

If your project requires a separate backend server, deploy that server independently and configure the appropriate API URL.

## 🔐 Security Notes

- Keep secret environment variables out of Git.
- Configure appropriate database access policies if using Supabase.
- Restrict canteen administration features to authorized staff.
- Validate order items, quantities, and prices on the trusted backend or database.
- Never rely solely on frontend checks to enforce permissions.

## 🔮 Future Enhancements

Potential improvements include:

- Secure student and staff authentication.
- Real-time order notifications.
- Online payment integration.
- AI-powered food recommendations.
- Estimated food preparation and waiting times.
- Order history and analytics.
- Enhanced menu and availability management.

These are potential enhancements; their availability depends on the current implementation.

## 🤝 Contributing

Contributions, suggestions, and bug reports are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Submit a pull request.

## 📄 License

Choose and add an appropriate open-source license before redistributing this project. No license is implied by this README.

---

**CampusBite — Making campus food ordering simple, convenient, and accessible.** 🍔
