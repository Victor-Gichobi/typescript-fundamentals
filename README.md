# TypeScript Vehicle Interface & Class

## Description

This project demonstrates how to use **TypeScript interfaces and classes**.

The exercise defines a `Vehicle` interface and implements it using a `Car` class. The `Car` class contains properties for the vehicle's make, model, and year, as well as a `start()` method.

## Features

* Defines a `Vehicle` interface.
* Creates a `Car` class that implements the `Vehicle` interface.
* Uses a constructor to initialize:

  * Make
  * Model
  * Year
* Implements the `start()` method.
* Creates a `Car` instance.
* Compiles TypeScript into JavaScript.
* Runs the generated JavaScript using Node.js.

## Technologies Used

* TypeScript
* JavaScript
* Node.js

## Project Structure

```text
typescript-checkpoint/
│
├── vehicle.ts
├── vehicle.js
└── README.md
```

## TypeScript Code

The main file is `vehicle.ts`.

```typescript
interface Vehicle {
    make: string;
    model: string;
    year: number;
    start(): void;
}

class Car implements Vehicle {
    make: string;
    model: string;
    year: number;

    constructor(make: string, model: string, year: number) {
        this.make = make;
        this.model = model;
        this.year = year;
    }

    start(): void {
        console.log("Car engine started");
    }
}

const myCar = new Car("Toyota", "Corolla", 2022);

myCar.start();
```

## How to Run

### 1. Install TypeScript

If TypeScript is not installed:

```bash
npm install -g typescript
```

### 2. Compile the TypeScript

Run:

```bash
tsc vehicle.ts
```

This generates a `vehicle.js` file.

### 3. Run the JavaScript

Run:

```bash
node vehicle.js
```

## Expected Output

```text
Car engine started
```

## What I Learned

This exercise demonstrates:

* How to define an interface in TypeScript.
* How to implement an interface using a class.
* How constructors initialize class properties.
* How methods are defined in classes.
* How TypeScript is compiled into JavaScript.
* How to execute the compiled JavaScript using Node.js.
