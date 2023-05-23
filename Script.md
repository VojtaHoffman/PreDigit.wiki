# Overview
The digit-recognition.js file contains the JavaScript code for a web application that allows users to draw digits on a canvas and have them recognized by a machine learning model. The application uses TensorFlow.js to load and run the model, and Chart.js to display a bar chart of the model's prediction probabilities.

## Global Variables
The file defines several global variables:
* canvas: The HTML canvas element that the user can draw on.
* ctx: The canvas context used for drawing.
* model: The TensorFlow.js model used for digit recognition.
* chart: The Chart.js chart used for displaying prediction probabilities.
* drawing: A boolean flag indicating whether the user is currently drawing on the canvas.
* userGesture: An array of points representing the user's drawing gesture.

## Functions
The file defines several functions:
* loadModel(): Loads the TensorFlow.js model from a saved model file.
* addUserGesture(x, y, dragging): Adds a point to the userGesture array.
* drawOnCanvas(): Draws the user's gesture on the canvas.
* predictDigit(): Runs the model on the user's gesture and displays the prediction probabilities in a bar chart.
* clearCanvas(): Clears the canvas and resets the userGesture array.
* init(): Initializes the application by loading the model, setting up event listeners, and creating the Chart.js chart.

## Event Listeners 
The file sets up several event listeners:
* $("#canvas").mousedown(): Starts the drawing process when the user clicks on the canvas.
* $("#canvas").mouseup(): Ends the drawing process when the user releases the mouse button.
* $("#canvas").mousemove(): Adds points to the userGesture array and draws them on the canvas when the user moves the mouse.
* canvas.addEventListener("touchstart"): Starts the drawing process when the user touches the canvas.
* canvas.addEventListener("touchend"): Ends the drawing process when the user lifts their finger.
* canvas.addEventListener("touchmove"): Adds points to the userGesture array and draws them on the canvas when the user moves their finger.
* $("#predict-button").click(): Runs the model on the user's gesture and displays the prediction probabilities in a bar chart.
* $("#clear-button").click(): Clears the canvas and resets the userGesture array.

## Initialization
The file initializes the application by calling the init() function when the document is ready. The init() function loads the model, sets up event listeners, and creates the Chart.js chart.

## Mouse and Touch Move Functions
The file defines two functions for handling mouse and touch move events:
* $("#canvas").mousemove(): Adds points to the userGesture array and draws them on the canvas when the user moves the mouse.
* canvas.addEventListener("touchmove"): Adds points to the userGesture array and draws them on the canvas when the user moves their finger.
These functions call the addUserGesture() and drawOnCanvas() functions to update the userGesture array and draw the user's gesture on the canvas.