# Sales Summary Application
A single-page web application that calculates the sum of sales from a CSV file.

## Setup
To run the application, simply open the `index.html` file in a web browser.

## Usage
1. Open the `index.html` file in a web browser.
2. Click the "Load Data" button to load the sample CSV data and calculate the sum of sales.
3. The total sales will be displayed on the page.

## Explanation
The application uses Bootstrap 5 for styling and includes all necessary JavaScript functionality to calculate the sum of sales from the CSV data. The CSV data is embedded as a string in the JavaScript code.

### Key Logic
* The `calculateSum` function takes the CSV data as input and returns the sum of sales.
* The `loadData` function creates a blob from the CSV data, reads the blob as text, and updates the UI with the calculated sum.
* The application handles edge cases and errors by displaying a loading message and updating the UI accordingly.

### Features
* Calculates the sum of sales from a CSV file
* Displays the total sales on the page
* Handles edge cases and errors
* Uses Bootstrap 5 for styling
* Includes all necessary JavaScript functionality
* Professional and responsive UI