# Integrix – Precision in Every Integral

**Integrix** is an advanced web application for numerical integration, providing real-time visualization and comparative analysis of various mathematical integration methods.

## 🚀 Features

- **Symbolic Computation**: Uses Nerdamer to compute exact analytical solutions.
- **Numerical Integration Methods**:
  - Left Rectangle
  - Right Rectangle
  - Midpoint Rule
  - Trapezoidal Rule
  - Simpson's Rule
  - Romberg Integration
  - Runge-Kutta 4 (RK4)
- **Dynamic Visualization**: Interactive charts powered by D3.js.
- **Point-Based Mode**: Perform numerical integration using discrete data points.
- **Comparative Analysis**: Compare integration methods based on approximation error and execution time.

## 🛠️ Prerequisites

To run the application locally, you will need:

- **Node.js** (Version 18 or later recommended)
- **npm** (Included with Node.js)

## 📦 Installation

1. **Download the source code** or clone the repository.
2. Open a terminal in the project directory.
3. Install the project dependencies:

```bash
npm install
```

## 🏃 Running the Application

Start the development server by running:

```bash
npm run dev
```

Once the server is running, open your browser and navigate to:

```
http://localhost:3000
```

## 🏗️ Production Build

To generate an optimized production build:

```bash
npm run build
```

The compiled files will be generated in the `dist/` directory.

## 📚 Technologies Used

- **React 18** + **TypeScript**
- **Vite** (Build Tool)
- **Tailwind CSS** (Styling)
- **D3.js** (Interactive Data Visualization)
- **Math.js** & **Nerdamer** (Mathematical Computation)
- **Lucide React** (Icons)