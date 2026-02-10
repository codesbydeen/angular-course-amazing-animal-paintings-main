# Amazing Animal Paintings

Welcome to the Amazing Animal Paintings project! This is an Angular-based web application that showcases a collection of amazing animal paintings. Users can browse through a list of products, view details, and manage their shopping cart.

## Features

- **Product Listing**: Browse a variety of animal paintings.
- **Product Details**: View detailed information about each painting.
- **Shopping Cart**: Add and remove paintings from your cart.
- **Responsive Design**: Optimized for both desktop and mobile devices.

## Project Structure

The project is organized as follows:

```
angular.json
package.json
README.md
tsconfig.app.json
tsconfig.json
tsconfig.spec.json
src/
    index.html
    main.ts
    styles.css
    app/
        app-routing.module.ts
        app.component.css
        app.component.html
        app.component.spec.ts
        app.component.ts
        app.module.ts
        cart/
            cart.module.ts
            cart.service.spec.ts
            cart.service.ts
            cart-view/
                cart-view.component.css
                cart-view.component.html
                cart-view.component.spec.ts
                cart-view.component.ts
        models/
            product.spec.ts
            product.ts
        product/
            product.module.ts
            product.service.spec.ts
            product.service.ts
            product-list/
                product-list.component.css
                product-list.component.html
                product-list.component.spec.ts
                product-list.component.ts
    assets/
        images/
    environments/
        environment.development.ts
        environment.ts
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v14 or later)
- [Angular CLI](https://angular.io/cli) (v12 or later)

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd angular-course-amazing-animal-paintings-main
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm start
   ```

4. Open your browser and navigate to `http://localhost:4200` to view the application.

### Running Tests

To run the unit tests, use the following command:

```bash
npm test
```

## Technologies Used

- Angular
- TypeScript
- HTML
- CSS

## Folder Structure

- `src/app`: Contains the main application code, including components, modules, and services.
- `src/assets`: Contains static assets like images.
- `src/environments`: Contains environment-specific configurations.

## Contributing

Contributions are welcome! If you'd like to contribute, please fork the repository and submit a pull request.

## License

This project is licensed under the MIT License. See the LICENSE file for details.

---

Thank you for checking out the Amazing Animal Paintings project! If you have any questions or feedback, feel free to reach out.
