# Product Sales Dashboard

This is a single-page web application that displays product sales data in a responsive table, calculates the total sales, and keeps the total updated. It's built entirely with vanilla HTML, CSS, and JavaScript, leveraging Bootstrap for a professional and responsive design.

## Features

*   **Product Sales Table:** Displays a list of products with their respective sales figures.
*   **Dynamic Total Sales:** Automatically calculates and displays the sum of all product sales, ensuring accuracy after rendering.
*   **Responsive Design:** Utilizes Bootstrap to provide a user-friendly experience across various devices and screen sizes.
*   **Client-Side Functionality:** All data processing and rendering are handled purely on the client side using JavaScript, requiring no server.
*   **Error Handling & Loading States:** Provides basic loading indicators and error messages for a better user experience.
*   **Clean Code:** Well-structured and commented JavaScript for easy understanding and maintenance.

## Technologies Used

*   **HTML5:** For the basic structure and content of the web page.
*   **CSS3:** Custom styles for a polished look, complementing Bootstrap.
*   **JavaScript (ES6+):** For dynamic data handling, DOM manipulation, and calculation of total sales.
*   **Bootstrap 5.3:** A popular CSS framework used for responsive design, styling the table, and general layout. Loaded via CDN.

## Setup Instructions

This application requires no special setup or build tools.

1.  **Save the files:** Save the `index.html`, `README.md`, and `LICENSE` files into a single directory on your computer.
2.  **Open `index.html`:** Simply open the `index.html` file in your preferred web browser (e.g., Chrome, Firefox, Edge, Safari).

The application will load and display the product sales dashboard immediately.

## Usage

Upon opening `index.html`, you will see:

*   A title "Product Sales Dashboard".
*   A responsive table (`#product-sales`) listing various products and their individual sales amounts.
*   A footer row in the table displaying the calculated "Total Sales" (`#total-sales`), which is the sum of all individual product sales.

The data displayed is hardcoded within the JavaScript for demonstration purposes. In a real-world scenario, this data would typically be fetched from a backend API.

## Code Structure

*   `index.html`: Contains the complete HTML structure, embedded CSS for styling, and the core JavaScript logic.
    *   Bootstrap CSS and JS are loaded via CDN `<script>` and `<link>` tags.
    *   The JavaScript code is executed after the DOM is fully loaded (`DOMContentLoaded`) to ensure all elements are available for manipulation.
    *   The `renderProductSales()` function handles populating the table and updating the total sales.

## License

This project is open-sourced under the MIT License. See the `LICENSE` file for more details.