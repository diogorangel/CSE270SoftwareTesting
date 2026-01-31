To install Django, make sure you have Python installed, open the terminal/command prompt and use the pip package manager. It is recommended to create a virtual environment (python -m venv venv) to isolate the project, activate it, and then run pip install django to download the most stable version.

Step-by-Step:

Install Python: Download and install the latest version from the official website, making sure to check the "Add Python to PATH" option on Windows.

Create a Virtual Environment (Recommended): In your terminal, navigate to the project folder and create an isolated environment to avoid conflicts:
Windows/macOS/Linux: python -m venv .venv
Activate the Virtual Environment:
Windows: .venv\Scripts\activate
macOS/Linux: source .venv/bin/activate
Install Django: With the environment active (you will see .venv at the beginning of the terminal line), run:
pip install django
Verify the Installation: django-admin --version

On Windows:

cd directorydata_service
python manage.py runserver