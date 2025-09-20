# Currency Generator

A modern, responsive currency converter application built with React and Vite. This application allows users to convert between different currencies using real-time exchange rates.

## Features

- **Real-time Currency Conversion**: Convert between multiple currencies using live exchange rates
- **Responsive Design**: Built with Tailwind CSS for a seamless experience across all devices
- **Fast Performance**: Powered by Vite for lightning-fast development and build times
- **Modern UI**: Clean and intuitive interface with Lucide React icons
- **Real-time Data**: Uses the Fawaz Ahmed Currency API for up-to-date exchange rates

## Tech Stack

- **React 19.1.1** - Modern React with latest features
- **Vite 7.1.6** - Next-generation frontend tooling
- **Tailwind CSS 4.1.13** - Utility-first CSS framework
- **Lucide React** - Beautiful, customizable icons
- **Fawaz Ahmed Currency API** - Real-time currency exchange rates

## Getting Started

### Prerequisites

- Node.js (version 20.19.0 or higher, or version 22.12.0 or higher)
- npm or yarn package manager

### Installation

1. Clone the repository:
```bash
git clone <your-repository-url>
cd 06currencygenerator
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and navigate to the local development URL (typically `http://localhost:5173`)

## Available Scripts

- `npm run dev` - Start the development server
- `npm run build` - Build the application for production
- `npm run preview` - Preview the production build locally
- `npm run lint` - Run ESLint for code quality checks

## Project Structure

```
06currencygenerator/
├── src/
│   ├── components/     # React components
│   ├── hooks/         # Custom React hooks
│   ├── utils/         # Utility functions
│   └── main.jsx       # Application entry point
├── public/            # Static assets
├── index.html         # HTML template
└── package.json       # Project dependencies and scripts
```

## API Integration

This project uses the [@fawazahmed0/currency-api](https://www.npmjs.com/package/@fawazahmed0/currency-api) package to fetch real-time currency exchange rates. The API provides:

- Up-to-date exchange rates for major world currencies
- Reliable data source for currency conversions
- Easy integration with React applications

## Development

The project is configured with:

- **ESLint** for code quality and consistency
- **React Hooks** rules for modern React development
- **React Refresh** for fast development experience
- **Tailwind CSS** with Vite plugin for optimal styling workflow

## Building for Production

To create a production build:

```bash
npm run build
```

The built files will be generated in the `dist` directory, ready for deployment to any static hosting service.

## Browser Support

This application supports all modern browsers that are compatible with:
- ES2020+ features
- React 19
- Modern CSS features used by Tailwind CSS

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is open source and available under the [MIT License](LICENSE).

## Acknowledgments

- [Fawaz Ahmed](https://github.com/fawazahmed0) for providing the currency API
- [Tailwind CSS](https://tailwindcss.com/) for the utility-first CSS framework
- [Lucide](https://lucide.dev/) for the beautiful icon library
- [Vite](https://vitejs.dev/) for the excellent development experience