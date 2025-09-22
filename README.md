# R-SkyOrb Mission Dashboard

A comprehensive web-based dashboard for monitoring and controlling the R-SkyOrb high-altitude balloon system. This real-time mission control interface provides critical telemetry data visualization, system status monitoring, and interactive controls for aerospace operations.

## 📋 Project Description

The R-SkyOrb Mission Dashboard is a modern, responsive web application designed for real-time monitoring of high-altitude balloon missions. It features an intuitive interface that displays critical flight parameters, system health metrics, environmental data, and provides mission control capabilities through interactive charts, maps, and control panels.

## 🚀 Key Features

- **Real-time Telemetry Visualization**: Live charts and graphs displaying flight data, altitude, GPS coordinates, and environmental conditions
- **Subsystem Status Monitoring**: Comprehensive monitoring of power systems, communication links, thermal management, and navigation
- **Interactive Controls**: Mission control interface with system commands and parameter adjustments
- **Modular Component Architecture**: Scalable and maintainable codebase with reusable components
- **Responsive Design**: Optimized for desktop and mobile viewing with Bootstrap 5
- **Dark/Light Mode**: Customizable theme switching for different operational environments
- **Live GPS Tracking**: Interactive Leaflet maps showing real-time balloon position and trajectory
- **Data Export**: Export telemetry data and system logs for analysis

## 🛠️ Technologies Used

### Frontend Technologies
- **HTML5**: Modern semantic markup for dashboard structure
- **CSS3**: Advanced styling with CSS Grid, Flexbox, and custom properties
- **JavaScript (ES6+)**: Modern JavaScript with async/await, modules, and DOM manipulation
- **Bootstrap 5.3.5**: Responsive UI framework for layout and components

### Libraries & Frameworks
- **Chart.js 4.4.9**: Interactive charts for telemetry data visualization
- **Leaflet 1.9.4**: Interactive maps for GPS tracking and geospatial data
- **Axios 1.12.2**: HTTP client for API communication
- **Socket.io-client 4.8.1**: Real-time bidirectional communication
- **Date-fns 4.1.0**: Modern date utility library for time formatting

### Development Tools
- **Live-server 1.2.2**: Development server with hot reload capabilities
- **Node.js**: Runtime environment for package management and tooling

## 💻 Programming Languages

- **JavaScript (ES6+)**: 70% - Main application logic, API integration, and interactive features
- **CSS3**: 25% - Styling, animations, responsive design, and theming system  
- **HTML5**: 5% - Semantic markup and dashboard structure

## 🚀 Installation & Setup

### Prerequisites
- Node.js (version 14.0 or higher)
- npm (Node Package Manager)

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/laila2005/R-SkyOrb-dashboard.git
   cd R-SkyOrb-dashboard
   ```

2. **Navigate to the dashboard directory**
   ```bash
   cd r-skyorb-dashboard
   ```

3. **Install dependencies**
   ```bash
   npm install
   ```

4. **Start the development server**
   ```bash
   npm start
   ```

   The dashboard will automatically open in your default browser at `http://localhost:3000`

### Alternative Run Commands

- **Development mode with file watching**
  ```bash
  npm run dev
  ```

- **Basic server (custom port)**
  ```bash
  npm run serve
  ```

## 🌐 Browser Compatibility

- Chrome 80+
- Firefox 75+
- Safari 13+
- Edge 80+

## 📁 Project Structure

```
r-skyorb-dashboard/
├── index.html          # Main dashboard page
├── package.json        # Project dependencies and scripts
├── css/
│   └── style.css      # Main stylesheet with theming
├── js/
│   └── script.js      # Application logic and interactions
└── README.md          # Project documentation
```

## 🔧 Configuration

The dashboard connects to telemetry sources through configurable endpoints. Modify the API endpoints in `js/script.js` to connect to your specific data sources.

## 📊 Dashboard Components

- **Mission Status**: Overall system health and mission phase
- **Live Telemetry**: Real-time sensor data and flight parameters
- **GPS Tracking**: Interactive map with balloon position
- **Resource Usage**: System performance and resource monitoring
- **Thermal Management**: Temperature monitoring and control
- **Communication Links**: Signal strength and connectivity status

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/new-feature`)
5. Create a Pull Request

## 📄 License

This project is licensed under the ISC License - see the package.json file for details.

## 📞 Support

For technical support or questions, please open an issue in the GitHub repository.
