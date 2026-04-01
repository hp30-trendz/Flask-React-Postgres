# Flask + React + Postgres Starter 

This is a minimal sample Flask and React starter code that demonstrates how both frameworks can be used together in a single page web Application.


## Tutorial

## 1. Setting Up The Project

1. Clone the reponsitory
```bash
git clone [TODO INSERT URL]
cd flask-react-postgres
```

2. Install requirements.txt
```bash
pip install -r requirements.txt
```

3. Import the project folder into VS Code
```bash
code .
```

## 2. Running The Code Locally

1. Build the react.js front-end.
```bash
npm install
npm run build
```
2. Create the PostgreSQL database
```bash
python manage.py create_db
```
3. Start the Flask server
```bash
python manage.py runserver
```
4. Check ```localhost:5000``` in your browser to view the web application.

## 3. Deploying The Code To Azure

1. Go to the extensions tab on VS Code

2. Install the recommended extensions that show up 

3. Access Azure through (1) Guest Mode, (2) Creating a free Azure account or (3) signing into Azure with an existing account

4. Create an App Service instance

5. Create a PostgreSQL database with Azure Database for Postgres and connect it to the App Service instance

6. Deploy the code to your newly created App Service instance


