These steps are required to be able to run the application on your local machine.

# GitHub
1. Generate an `ssh-key` for GitHub if you have not done so already by following the steps outlined in [this linked document](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent).
2. Open PowerShell window, navigate to your GitHub workspace directory (if applicable), and clone this repository (SSH recommended in order to use the `ssh-key`):
```
git clone git@github.com:nrzaman/take-home-assessment-2025.git
```

# Python
1. Follow the steps documented at [this link](https://www.python.org/downloads/windows/) for the latest **Python** version. Please ensure `Add Python to PATH` is selected.
2. Open a PowerShell window and navigate to the parent directory of the cloned repository.
3. Confirm **Python** installation by running the following in PowerShell:
```
python --version
```
4. Once confirmed, a **Python virtual environment** needs to be installed. Run the following command in PowerShell to do so:
```
python3 -m venv .venv
```
5. Activate the virtual environment by running the following command in PowerShell:
```
.venv\Scripts\activate
```
6. Run the following command to install all required **Python** libraries: 
```
pip3 install -r requirements.txt
```
- Note: If installing `psycopg2` results in errors, try running `pip3 install psycopg2-binary` on its own.

# NPM
1. Install `npm` by following the instructions linked [here](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm), which includes instructions for Windows.
2. In a PowerShell window, verify the installation by running the command:
```
npm --version
```
3. In the same window, navigate to the parent directory of where you cloned the repository (most likely named `take-home-assessment-2025`).
4. Run the following command to install dependencies:
```
npm install --no-save
```

# Docker
1. Install **Docker** by following the instructions [linked here](https://docs.docker.com/desktop/setup/install/windows-install/).
2. Enable `WSL 2` during the installation process.
3. Confirm that **Docker** is running by running the following command in PowerShell:
```
docker ps
```

# PostgreSQL
1. Install **PostgreSQL** by following the steps at [this link](https://www.postgresql.org/download/).
2. (Optional) Update [src/config/db_config.json](src/config/db_config.json) with your custom database credentials (username and password).
3. In a new PowerShell window, run the following command to create your credentials for the database: 
```
docker run -p 5432:5432 -e POSTGRES_PASSWORD=[PASSWORD] -e POSTGRES_USER=[USERNAME] postgres
```
- Replace `[PASSWORD]` with the password specified in [src/config/db_config.json](src/config/db_config.json)
- Replace `[USERNAME]` is the username specified in [src/config/db_config.json](src/config/db_config.json)
4. Run the following command in your original PowerShell window to create and populate the database:
```
npm run db:create-db
```

# Troubleshooting
1. **Port already in use:** Change the port in [src/config/local_api.json](src/config/local_api.json) (default 4000).
2. **Python not found:** Make sure "Add Python to PATH" was checked during installation.
3. **PowerShell execution policy error:** Run `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`.
4. **Docker won't start:** Make sure WSL 2 is installed and Docker Desktop is running.
5. **npm command not found:** Restart PowerShell after installing Node.js.