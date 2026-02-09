# RCC Website

## Project Setup for WAMP with PHP and MySQL Integration

This guide outlines the steps to set up the RCC website project using WAMP, PHP, and MySQL.

### Prerequisites
- **WAMP Server** installed on your machine.
- Basic knowledge of PHP and MySQL.

### Steps to Setup WAMP Server:
1. **Download and Install WAMP Server:**
   - Visit [WAMP Server official website](https://www.wampserver.com/en/) and download the installer.
   - Follow the installation instructions.

2. **Start WAMP Server:**
   - Launch the WAMP Server from the desktop shortcut.

3. **Create a Database:**
   - Click on the WAMP icon in the system tray.
   - Navigate to **phpMyAdmin**.
   - Create a new database called `rcc_website`.

4. **Add Project Files:**
   - Navigate to the WAMP installation directory (usually `C:\wamp64\www\`).
   - Clone or copy the RCC website files into a new folder named `rcc-website`.

5. **Configure Database Connection:**
   - Edit the `config.php` file to connect to the `rcc_website` database with appropriate credentials.

6. **Test the Setup:**
   - Open a web browser and navigate to `http://localhost/rcc-website/`.
   - Ensure the application runs without errors.

### Conclusion
You have successfully set up the RCC website project with WAMP. Now you can start developing your application!
