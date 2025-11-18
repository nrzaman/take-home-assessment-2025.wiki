# Setup - macOS
This is a set of instructions on how to set up this project in macOS.

## GitHub
1. Generate an `ssh-key` for GitHub if you have not done so already by following the steps outlined in [this linked document](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent).
2. Open a Terminal (macOS) or PowerShell (Windows) window, navigate to your GitHub workspace directory (if applicable), and clone this repository (SSH recommended in order to use the `ssh-key`):
```
git clone git@github.com:nrzaman/take-home-assessment-2025.git
```

## Installers

1. Install [Homebrew](https://brew.sh/). This will allow you to use the command `brew install` in the Terminal to be able to install most libraries.

## Python
1. Open Terminal and navigate to the parent directory of where you cloned the repository (most likely named `take-home-assessment-2025`).
2. Install `python3`:
- Follow the steps documented at [this link](https://docs.python.org/3/using/mac.html) OR use the following command in Terminal:
```
brew install python
```
3. Confirm **Python** installation by running the following in Terminal:
```
python --version
```
4. Once confirmed, a **Python virtual environment** needs to be installed. Run the following command in Terminal to do so:
```
python3 -m venv .venv
```
5. Activate the virtual environment by running the following command in Terminal:
```
source .venv/bin/activate
```
6. Run the following command to install all required **Python** libraries: 
```
pip3 install -r requirements.txt
```
- Note: If installing `psycopg2` results in errors, try running `pip3 install psycopg2-binary` on its own.


## NPM
1. Install `npm` by following the instructions linked [here](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm), which includes instructions for macOS.
2. In a Terminal window, verify the installation by running the command:
```
npm --version
```
3. In the same window, navigate to the parent directory of where you cloned the repository (most likely named `take-home-assessment-2025`).
4. Run the following command to install dependencies:
```
npm install --no-save
```

#### Docker
1. Open a Terminal window (or use an existing one you have open).
2. Install **Docker** by running:
```
brew install docker
```
3. Install **Colima** by running:
```
brew install colima
```
4. Run the following command to start **Docker**:
```
colima start
```
5. Confirm that **Docker** is running by running the following command in Terminal (macOS) or PowerShell (Windows):
```
docker ps
```

## PostgreSQL
1. Install **PostgreSQL** by following the steps at [this link](https://www.postgresql.org/download/) for either operating system OR open a Terminal window (or use an existing one you have open) and run the following command (replacing `vv` with version number):
```
brew install postgresql@vv
```
2. (Optional) Update [src/config/db_config.json](src/config/db_config.json) with your custom database credentials (username and password).
3. In a new Terminal window, run the following command to create your credentials for the database: 
```
docker run -p 5432:5432 -e POSTGRES_PASSWORD=[PASSWORD] -e POSTGRES_USER=[USERNAME] postgres
```
- Replace `[PASSWORD]` with the password specified in [src/config/db_config.json](src/config/db_config.json)
- Replace `[USERNAME]` is the username specified in [src/config/db_config.json](src/config/db_config.json)
4. Run the following command in your original Terminal window to create and populate the database:
```
npm run db:create-db
```

## Troubleshooting
1. **Port already in use:** Change the port in [src/config/local_api.json](src/config/local_api.json) (default 4000).
2. **zsh: command not found: (command_name):** Make sure that the library / package associated with the `(command name)` is installed using `brew install` or `npm install`.