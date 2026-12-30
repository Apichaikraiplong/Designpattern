# Java Design Patterns — E-Commerce Order System

A modular Java application demonstrating four classic Object-Oriented Design Patterns applied to an e-commerce order processing workflow.

## Patterns Implemented

- **Strategy Pattern** (Strategy_Pattern/): Flexible discount calculations (DiscountStrategy, FixedDiscount, PrecentageDiscount, OrderCalculator).
- **Factory Method Pattern** (Factory_Method_Pattern/): Decoupled shipment creation (Shipment, StandardShipment, ExpressShipment, ShipmentFactory).
- **Decorator Pattern** (Decorator_Pattern/): Dynamic add-on services for shipments (ShipmentDecorator, GiftWrapDecorator, InsuranceDecorator).
- **Observer Pattern** (Observer_Pattern/): Event-driven order notifications (OrderObserver, OrderProcessor, EmailService, InventoryService).

## Project Structure

```text
Designpattern/
├── App.java
├── Data_Models/
│   ├── Order.java
│   └── Product.java
├── Strategy_Pattern/
├── Factory_Method_Pattern/
├── Decorator_Pattern/
└── Observer_Pattern/
```

## How to Run

```bash
javac App.java Data_Models/*.java Strategy_Pattern/*.java Factory_Method_Pattern/*.java Decorator_Pattern/*.java Observer_Pattern/*.java
java App
```