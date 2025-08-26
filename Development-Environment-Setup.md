This page provides a step-by-step guide to setting up your development environment for working with the chiko_firmware project. It covers installing Visual Studio Code (VS Code), an overview of its key features, and instructions for installing the PlatformIO extension.

# 1. Install Visual Studio Code
Visual Studio Code (VS Code) is a free, powerful code editor available on Windows, macOS, and Linux.

**Steps:**

* Go to the [Official VS Code Download Page](https://code.visualstudio.com/Download).
* Download the installer for your operating system.
* Run the installer and follow the on-screen instructions.

**Tips:**

During installation, you may be given the option to add VS Code to your system PATH; this is recommended.
You can also choose to associate VS Code with supported file types.

# 2. Explore Key Features of VS Code
Before moving on, here are some important features of VS Code that will help you during development:


<img height="500" alt="Labeled_VSCODE_UI" src="https://github.com/user-attachments/assets/3b387456-9f74-4a0a-8d1d-5474f6a2b5ed" />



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

<img height="500" alt="Screenshot 2025-08-26 200652" src="https://github.com/user-attachments/assets/5c7720af-2f7d-4964-b0f5-1d0aaf84f6f5" />

# 4. Verify Your Setup
* Open the integrated terminal from "Quick Access > Miscellaneous > New Terminal".
* Type pio --version and press Enter. You should see the PlatformIO version number.
* If you see an error, try restarting VS Code.

<img height="500" alt="Screenshot 2025-08-26 200944" src="https://github.com/user-attachments/assets/1d17f4b4-9d71-48e5-993e-7dee461f3d94" />


# 5. Clone the chiko_firmware repository 
* Open the Command Palette (Ctrl+Shift+P or F1).
* Type `Git: Clone` and select it.
* When prompted, paste the repository URL:
`https://github.com/helscream/chiko_firmware.git`
* Choose a folder on your computer where you want to save the project.
* Wait for VS Code to finish cloning. When prompted, open the cloned repository.
* Click on the PlatformIO icon to open its dashboard.

# 6. Test build an example
* Select an example from the project environments.
* Click on Build and wait for the compilation to complete. Depending upon your computer, this might take long.
* If all goes well and you see a `SUCCESS` message
* You are now ready to start developing with chiko_firmware!

**Screenshot:** Select project environment.
<img height="500" alt="Screenshot 2025-08-26 204004" src="https://github.com/user-attachments/assets/81ec8740-c01b-4f61-837d-69e896567943" />

**Screenshot: **Build Firmware.
<img height="500" alt="Screenshot 2025-08-26 204519" src="https://github.com/user-attachments/assets/2a73277e-7d9d-4ac6-9d65-a3957d95508d" />

**Screenshot: **Successful Compilation of xBoxController Example.
<img height="500" alt="Screenshot 2025-08-26 205344" src="https://github.com/user-attachments/assets/9ea6c0e6-9b7f-4205-9219-81da0c5f6960" />
