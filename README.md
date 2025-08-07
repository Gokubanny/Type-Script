# TypeScript Vehicle Exercise

A simple TypeScript exercise demonstrating interface implementation and class inheritance concepts.

## Overview

This project implements a `Vehicle` interface and a `Car` class that demonstrates fundamental TypeScript concepts including:
- Interface definition and implementation
- Class constructors and methods
- Type annotations
- Method overriding

## Project Structure

```
typescripts-pro/
├── src/
│   └── main.ts          # Main TypeScript file with Vehicle interface and Car class
├── dist/
│   └── main.js          # Compiled JavaScript output
├── package.json         # Project configuration and dependencies
├── tsconfig.json        # TypeScript compiler configuration
└── README.md           # This file
```

## Features

### Vehicle Interface
- Defines the contract for vehicle objects
- Properties: `make`, `model`, `year`
- Method: `start()` that returns void

### Car Class
- Implements the `Vehicle` interface
- Constructor initializes all required properties
- Custom implementation of `start()` method

## Getting Started

### Prerequisites
- Node.js (version 14 or higher)
- npm (Node Package Manager)

### Installation

1. Clone or download this project
2. Navigate to the project directory:
   ```bash
   cd typescripts-pro
   ```
3. Install dependencies:
   ```bash
   npm install
   ```

### Running the Project

#### Build and Run
```bash
# Compile TypeScript to JavaScript
npm run build

# Run the compiled JavaScript
npm start
```

#### Development Mode
```bash
# Compile and run in one command
npm run dev
```

## Expected Output

When you run the project, you should see:
```
Car Details: 2023 Toyota Camry
Car engine started
```

## Code Explanation

### Vehicle Interface
```typescript
interface Vehicle {
    make: string;
    model: string;
    year: number;
    start(): void;
}
```

### Car Class Implementation
```typescript
class Car implements Vehicle {
    // Properties
    make: string;
    model: string;
    year: number;

    // Constructor
    constructor(make: string, model: string, year: number) {
        this.make = make;
        this.model = model;
        this.year = year;
    }

    // Method implementation
    start(): void {
        console.log("Car engine started");
    }
}
```

### Usage Example
```typescript
const myCar = new Car("Toyota", "Camry", 2023);
console.log(`Car Details: ${myCar.year} ${myCar.make} ${myCar.model}`);
myCar.start();
```

## Scripts

- `npm run build` - Compile TypeScript to JavaScript
- `npm start` - Run the compiled JavaScript
- `npm run dev` - Compile and run in one command

## Learning Objectives

This exercise demonstrates:
1. **Interface Definition**: Creating contracts for object structure
2. **Class Implementation**: Implementing interfaces in classes
3. **Constructor Usage**: Initializing object properties
4. **Method Implementation**: Overriding interface methods
5. **TypeScript Compilation**: Converting TypeScript to JavaScript
6. **Type Safety**: Ensuring type correctness at compile time

## Extending the Project

Consider these enhancements:
- Add more vehicle types (Motorcycle, Truck, etc.)
- Implement additional methods (stop, accelerate, brake)
- Add more properties (color, fuel type, engine size)
- Create a vehicle factory pattern
- Add unit tests

## License

This is an educational project for learning TypeScript concepts.
