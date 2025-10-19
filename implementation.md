# Fyers DOM Analyzer Implementation Guide

This guide provides a comprehensive step-by-step plan for setting up and running the Fyers DOM Analyzer locally on both Windows 11 and macOS systems using Visual Studio Code.

## 1. Prerequisites

Before you begin, ensure you have the following software installed on your system.

### For Windows 11:

- **Python 3.8+**: Download and install from the [official Python website](https://www.python.org/downloads/).
- **Git**: Download and install from the [official Git website](https://git-scm.com/download/win).
- **Visual Studio Code**: Download and install from the [official VS Code website](https://code.visualstudio.com/).
- **Fyers API Credentials**:
    1. Visit the [Fyers API Portal](https://myapi.fyers.in/) to get your API credentials.
    2. Create a new app to get your **App ID** and **Secret Key**.
    3. Set the **Redirect URL** to `http://127.0.0.1:5000/fyers/callback`.

### For macOS:

- **Python 3.8+**: macOS usually comes with Python pre-installed. You can check the version by opening a terminal and running `python3 --version`. If you need to install it, you can use [Homebrew](https://brew.sh/):
  ```bash
  brew install python
  ```
- **Git**: Git is usually pre-installed on macOS. You can check by running `git --version`. If not, you can install it with Homebrew:
  ```bash
  brew install git
  ```
- **Visual Studio Code**: Download and install from the [official VS Code website](https://code.visualstudio.com/).
- **Fyers API Credentials**:
    1. Visit the [Fyers API Portal](https://myapi.fyers.in/) to get your API credentials.
    2. Create a new app to get your **App ID** and **Secret Key**.
    3. Set the **Redirect URL** to `http://127.0.0.1:5000/fyers/callback`.

## 2. Installation and Setup

### For Windows 11:

1. **Clone the Repository**:
   Open a Command Prompt or PowerShell and run the following command:
   ```bash
   git clone https://github.com/marketcalls/fyers-websockets.git
   cd fyers-websockets
   ```

2. **Create a Virtual Environment**:
   It is recommended to use a virtual environment to manage project dependencies.
   ```bash
   python -m venv venv
   .\venv\Scripts\activate
   ```

3. **Install Dependencies**:
   Install the required Python packages using `pip`:
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure Environment Variables**:
   - Create a copy of `.env.example` and name it `.env`.
   - Open the `.env` file and add your Fyers API credentials and other configurations:
     ```env
     # Fyers API Configuration
     BROKER_API_KEY=your_fyers_app_id
     BROKER_API_SECRET=your_fyers_secret_key
     REDIRECT_URL=http://127.0.0.1:5000/fyers/callback

     # TBT WebSocket Configuration
     WEBSOCKET_URL=wss://rtsocket-api.fyers.in/versova
     SYMBOL=NSE:NIFTY25JULFUT

     # Trading Configuration
     LOT_SIZE=75

     # Database Configuration
     DATABASE_URL=sqlite:///fyers_depth.db

     # Security
     SECRET_KEY=your_flask_secret_key
     API_KEY_PEPPER=your_secure_pepper_key
     ```

### For macOS:

1. **Clone the Repository**:
   Open a terminal and run the following command:
   ```bash
   git clone https://github.com/marketcalls/fyers-websockets.git
   cd fyers-websockets
   ```

2. **Create a Virtual Environment**:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install Dependencies**:
   ```bash
   pip3 install -r requirements.txt
   ```

4. **Configure Environment Variables**:
   - Create a copy of `.env.example` and name it `.env`.
   - Open the `.env` file and add your Fyers API credentials and other configurations as shown in the Windows section.

## 3. Running the Project in VS Code

1. **Open the Project**:
   - Launch VS Code.
   - Click on **File** > **Open Folder** and select the `fyers-websockets` directory.

2. **Select the Python Interpreter**:
   - Open the Command Palette (**Ctrl+Shift+P** on Windows, **Cmd+Shift+P** on macOS).
   - Type `Python: Select Interpreter` and choose the one from your virtual environment (e.g., `./venv/Scripts/python.exe` on Windows, `./venv/bin/python` on macOS).

3. **Run the Application**:
   - Open the integrated terminal in VS Code (**Ctrl+`** or **View > Terminal**).
   - Ensure your virtual environment is activated.
   - Run the application with the following command:
     ```bash
     python app.py
     ```

4. **Access the Application**:
   - Open your web browser and navigate to `http://127.0.0.1:5000`.
   - You will be redirected to the Fyers login page for authentication.
   - After successful login, you will be redirected to the dashboard where you can see the real-time market depth data.

## 4. Testing the Project

- **Initial Authentication**: The first time you run the application, you will need to authenticate with your Fyers account.
- **WebSocket Connection**: Check the terminal for messages indicating a successful WebSocket connection.
- **Market Data**: The dashboard should display real-time bid/ask prices and quantities for the configured symbol.
- **Order Book Imbalance**: The imbalance metrics at 10, 20, and 50 levels should be updating in real-time.

---

<div align="center">
  <strong>Happy Trading!</strong>
</div>
