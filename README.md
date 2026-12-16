# Shopping Cart CLI

A Java 17 command-line shopping cart application built with Maven. The project demonstrates object-oriented design, cart operations, pricing calculations, and automated testing.

## Features
- Add items with a name, unit price, and quantity.
- View cart contents and item quantities.
- Edit item quantities and remove items.
- Calculate subtotals and checkout totals.
- Apply state-based tax calculations.
- Support standard and next-day shipping options.
- Run automated unit tests with JUnit 5.

## Tech Stack
- Java 17
- Maven
- JUnit 5
- JaCoCo (code coverage)
- PIT (mutation testing)

## Getting Started

### Prerequisites
- JDK 17 or later
- Maven 3.8+

### Run the tests
```bash
mvn test
```

### Build the application
```bash
mvn clean package
```

### Run the CLI
Run the application's main class from your IDE, or use the following command if the project has been compiled:
```bash
java -cp target/classes com.shopping.Main
```

## Project Structure
```text
src/
├── main/java/com/shopping/
│   ├── CartItem.java
│   ├── Main.java
│   ├── ShoppingCart.java
│   ├── ShoppingCLI.java
│   ├── ShippingCalculator.java
│   ├── ShippingOption.java
│   └── TaxCalculator.java
└── test/java/com/shopping/
    └── ... automated tests
```

## Testing and Quality
The test suite covers cart operations, shipping and tax calculations, CLI behavior, and invalid item selections. The repository also includes JaCoCo and PIT report images.

## Current Scope
This is a command-line learning project, not a production e-commerce platform. It does not currently include a web interface, persistent storage, payment processing, or user accounts.

## Future Improvements
- Validate prices, quantities, and menu input.
- Use BigDecimal for monetary calculations.
- Add a service layer and clearer domain boundaries.
- Persist carts and orders in a database.
- Add integration tests and a CI workflow.

## Author
**Jeet Makwana** — [GitHub](https://github.com/jeet1128)
