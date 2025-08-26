This page provides a step-by-step guide to setting up your development environment for working with the chiko_firmware project. It covers installing Visual Studio Code (VS Code), an overview of its key features, and instructions for installing the PlatformIO extension.

# 1. Install Visual Studio Code
Visual Studio Code (VS Code) is a free, powerful code editor available on Windows, macOS, and Linux.

## Steps:

* Go to the [Official VS Code Download Page](https://code.visualstudio.com/Download).
* Download the installer for your operating system.
* Run the installer and follow the on-screen instructions.

### Tips:

During installation, you may be given the option to add VS Code to your system PATH; this is recommended.
You can also choose to associate VS Code with supported file types.

# 2. Explore Key Features of VS Code
Before moving on, here are some important features of VS Code that will help you during development:

Integrated Terminal: Access a command-line terminal directly inside VS Code with `Ctrl + ``.
Extensions Marketplace: Access thousands of extensions to enhance your workflow.
Intelligent Code Completion: VS Code provides smart code completion, syntax highlighting, and error checking.
Source Control Integration: Built-in Git support makes it easy to manage your code repositories.
Debugging Tools: Powerful debugging capabilities for various languages and platforms.
Customizable Interface: Themes, icon sets, and layout adjustments to suit your preferences.

# 3. Install PlatformIO Extension
PlatformIO is an extension for VS Code that simplifies embedded systems development, including firmware for microcontrollers.

Steps:

* Open VS Code.
* Go to the Extensions view by clicking the square icon on the sidebar or pressing Ctrl+Shift+X.
* In the search bar, type PlatformIO IDE.
* Click the Install button next to the "PlatformIO IDE" extension by PlatformIO.
* Wait for the installation to complete. PlatformIO will set up its core components automatically.
After Installation:

You should see the PlatformIO icon (an alien head) appear in the VS Code sidebar.
Click the icon to access PlatformIO features like project management, library installation, and device uploading.
4. Verify Your Setup
Open the integrated terminal in VS Code (Ctrl+`).
Type pio --version and press Enter. You should see the PlatformIO version number.
If you see an error, try restarting VS Code.
5. Next Steps
Clone the chiko_firmware repository or open your project folder in VS Code.
Use PlatformIO's project tasks to build, upload, and monitor your firmware.
If you encounter any issues, check the [PlatformIO Documentation](https://docs.platformio.org/) or ask for help in the project's discussions.

You are now ready to start developing with chiko_firmware!