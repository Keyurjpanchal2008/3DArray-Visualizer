# 3D Array Visualization

An interactive web application for visualizing multi-dimensional arrays in 3D space. This tool helps users understand and explore matrix data through an intuitive and interactive 3D representation.

## Description

3D Array Visualization transforms numerical matrices into interactive 3D visualizations. The application renders each cell of a matrix as a 3D cube, with the cube's position representing its indices and color/opacity representing its value. This creates an intuitive way to explore patterns and relationships within multi-dimensional data.

## Features

- **Interactive 3D Visualization**: Rotate, zoom, and explore matrix data in a fully interactive 3D environment
- **Customizable Dimensions**: Adjust matrix dimensions (rows, columns, depth) through an intuitive interface
- **Responsive Layout**: Split-panel design with adjustable width between controls and visualization
- **Position Controls**: Quickly reposition the matrix visualization with one-click positioning buttons
- **360° Rotation**: Freely rotate the visualization to examine the matrix from any angle
- **Real-time Updates**: Changes to matrix dimensions are immediately reflected in the visualization

## Getting Started

```bash
# Install dependencies
npm install

# Start the development server
npm run dev
```

Access the application at http://localhost:5173/ or use the `--host` flag to expose it on your network.

## Technologies

- React
- Three.js / React Three Fiber
- Vite
