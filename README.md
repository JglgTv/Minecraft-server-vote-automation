# Web Navigation Automation and UI Interaction
![System Interface](demo.png)

This repository serves as a technical showcase demonstrating skills in software engineering, web process automation, and Graphical User Interface (GUI) development using Python.

**Disclaimer:** To comply with the Terms of Service (ToS) of the accessed platforms and prevent misuse of the automation, the core source code is kept in a private repository. This project is intended solely for educational and portfolio purposes.

## Architecture and Technologies Used

The project was built prioritizing object-oriented programming, static typing, and concurrency to prevent the interface from freezing during network operations.

* **Python 3.14:** The base language chosen for its extensive range of automation libraries.
* **Selenium WebDriver:** The primary framework used to interact with Document Object Model (DOM) elements on web pages.
* **Undetected-Chromedriver:** An optimized variant of the standard Chrome driver, designed to mitigate automated browsing blocks and handle browser integrity checks.
* **Tkinter:** Python's native library used to build the GUI, eliminating the need for heavy third-party dependencies.
* **Threading:** Implemented to separate the web bot's execution loop from the GUI's main thread, ensuring the program remains responsive and displays real-time logs.

## Dependency Management (Configuration)

Developing this software required environment isolation and the installation of the following dependencies via the package manager (`pip`):

1. Initialization of a virtual environment to isolate the project.
2. Installation of the core automation module: `pip install selenium`
3. Installation of the anti-blocking module: `pip install undetected-chromedriver`
4. The GUI and concurrency libraries (`tkinter`, `threading`) are native to Python and did not require external installation. ## Build and Distribution

To ensure the software can be run by end-users without the need to install the Python interpreter or configure environment variables, the code has been compiled into a standalone executable.

* **Build Tool:** PyInstaller
* **Build Command:** `pyinstaller --noconsole --onefile app.py`

**Parameter Explanation:**
* `--onefile`: Instructs the compiler to bundle the Python interpreter, Selenium libraries, and the script into a single `.exe` file.
* `--noconsole`: Hides the black Windows terminal window during execution, forcing the user to interact exclusively through the graphical interface built with Tkinter.

The final result is an executable file located in the `dist` folder, ready for distribution and immediate use.
