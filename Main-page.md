# Overview
The index.html file contains the HTML code for the web application that allows users to draw digits on a canvas and have them recognized by a machine learning model.

## HTML Structure
The file defines the following HTML structure:
* <!DOCTYPE html>: Declares the document type and version.
* <html>: Defines the root element of the document.
* <head>: Contains metadata and external resources used by the document.
* <meta>: Defines metadata about the document, such as character encoding and viewport settings.
* <link>: Links to external resources, such as stylesheets and icons.
* <title>: Defines the title of the document, which appears in the browser's title bar.
* <script>: Loads JavaScript files used by the application.
* <body>: Contains the visible content of the document.
* <main>: Defines the main content of the document.
* <div>: Defines a container for other HTML elements.
* <h3>: Defines a heading for the application title.
* <h4>: Defines a subheading for the application description.
* <div>: Defines a container for the canvas element.
* <canvas>: Defines a canvas element for the user to draw on.

## External Resources
The file links to the following external resources:
* jquery-3.3.1.min.js: The jQuery library used for DOM manipulation and event handling.
* chart.min.js: The Chart.js library used for displaying prediction probabilities.
* @tensorflow/tfjs: The TensorFlow.js library used for loading and running the machine learning model.
* bootstrap.min.css: The Bootstrap CSS framework used for styling the application.
* digit.css: The custom CSS file used for additional styling of the application.

## Initialization
The file initializes the application by loading the required JavaScript and CSS files, and defining the HTML structure of the application. The main element contains the main content of the application, including the title, subheading, and canvas element. The canvas element is contained within a div element with the id of canvas_box.