# Developer Guide
This guide is intended for developers who want to contribute to the PreDigit project or modify the code for their own purposes.

## Project Structure
The PreDigit project has the following file structure:

    `PreDigit/
     ├── index.html  
     ├── style.css  
     ├── digit-recognition.js  
     ├── LICENSE  
     ├── README.md  
     ├── CONTRIBUTING.md   
     ├── CODE_OF_CONDUCT.md  
     └── models/  
        ├── model.json  
        ├── group1-shard1of1.bin   
        └── metadata.json`  


* index.html: The main HTML file for the web application.
* style.css: The main CSS file for the web application.
* digit-recognition.js: The main JavaScript file for the web application.
* LICENSE: The license file for the project.
* README.md: The README file for the project.
* CONTRIBUTING.md: The contributing guidelines for the project.
* CODE_OF_CONDUCT.md: The code of conduct for the project.
* models/: The directory containing the trained AI model files.

## Dependencies
PreDigit requires the following dependencies:
* jQuery (v3.3.1 or later)
* Chart.js (v2.9.4 or later)
* TensorFlow.js (v2.8.0 or later)
* Bootstrap (v4.3.1 or later)

*These dependencies are included in the index.html file via CDN links, so an internet connection is required to use PreDigit.*

If you prefer to use local copies of these dependencies, you can download them from their respective websites and include them in your project manually.

## Modifying the Code
To modify the code for PreDigit, follow these steps:
1. Clone the repository to your local machine: `git clone https://github.com/VojtaHoffman/PreDigit.git`
2. Open the project directory in your preferred text editor or IDE.
3. Modify the code as desired.
4. Test your changes by opening the index.html file in a web browser.
5. Commit your changes and push them to your fork of the repository.
6. Submit a pull request to the main repository.

## Training the AI Model
To train the AI model for PreDigit, follow these steps:
1. Download the [MNIST dataset](vscode-file://vscode-app/Applications/Visual%20Studio%20Code%20-%20Insiders.app/Contents/Resources/app/out/vs/code/electron-sandbox/workbench/workbench.html) and extract the files to a directory on your local machine.
2. Install Python and the TensorFlow library.
3. Run the train.py script in the models/ directory to train the model.
4. The trained model files (model.json, group1-shard1of1.bin, and metadata.json) will be saved to the models/ directory.

## Troubleshooting
If you encounter any issues while developing for PreDigit, please refer to the [GitHub Issues](vscode-file://vscode-app/Applications/Visual%20Studio%20Code%20-%20Insiders.app/Contents/Resources/app/out/vs/code/electron-sandbox/workbench/workbench.html) page for known issues and possible solutions. If you cannot find a solution to your problem, please open a new issue and provide as much detail as possible about the issue you are experiencing.

## Contributing
We welcome contributions to the PreDigit project! If you would like to contribute, please read our [Contributing Guidelines](vscode-file://vscode-app/Applications/Visual%20Studio%20Code%20-%20Insiders.app/Contents/Resources/app/out/vs/code/electron-sandbox/workbench/workbench.html) and [Code of Conduct](vscode-file://vscode-app/Applications/Visual%20Studio%20Code%20-%20Insiders.app/Contents/Resources/app/out/vs/code/electron-sandbox/workbench/workbench.html) before getting started.

### License
PreDigit is licensed under the MIT License. See the [LICENSE](vscode-file://vscode-app/Applications/Visual%20Studio%20Code%20-%20Insiders.app/Contents/Resources/app/out/vs/code/electron-sandbox/workbench/workbench.html) file for more information.