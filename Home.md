Step 1: Convert HTML/CSS/JavaScript to Python (Flask)
Here's how you can rewrite the orcamento apps using Flask and save results in an SQLite database.

1. Set Up the Flask Application
Create a new directory for your project, for example, orcamento_app.
Inside this directory, create the following files:
bash
Copy code
orcamento_app/
├── app.py
├── templates/
│   ├── index.html
├── static/
│   ├── styles.css
2. Install Flask
Make sure you have Flask installed. You can install Flask using pip:

bash
Copy code
pip install flask
3. app.py (Python Flask Code)
This code handles the form submission, saving results to an SQLite database, and retrieving old budgets.

python
Copy code
from flask import Flask, render_template, request, redirect, url_for
import sqlite3
from datetime import datetime, timedelta

app = Flask(__name__)

# Initialize database
def init_db():
    with sqlite3.connect('orcamento.db') as conn:
        cursor = conn.cursor()
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS budgets (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                client_name TEXT NOT NULL,
                seller_name TEXT NOT NULL,
                length REAL NOT NULL,
                width REAL NOT NULL,
                base TEXT NOT NULL,
                background TEXT,
                pattern TEXT,
                template TEXT,
                calculation_date TEXT NOT NULL,
                verification_date TEXT NOT NULL,
                price REAL NOT NULL
            )
        ''')
    conn.close()

@app.route('/', methods=['GET', 'POST'])
def index():
    if request.method == 'POST':
        client_name = request.form['clientName'].strip()
        seller_name = request.form['sellerName'].strip()
        length = float(request.form['length'])
        width = float(request.form['width'])
        base = request.form['base']
        background = request.form['background'] if base == 'no' else 'no'
        pattern = request.form['pattern'] if base == 'no' else 'no'
        template = request.form['template'] if base == 'no' else 'no'

        # Price calculation logic
        price = 0
        if base == 'yes':
            price = ((length + 5) * width * 0.5 / 2)
        else:
            if background == 'yes':
                price = (length * width * 0.4 / 2)
            else:
                price = (length * width * 0.2 / 1.875)
            if pattern == 'yes':
                price += (length * width * 0.4 / 2)
            if template == 'yes':
                price += 20

        if length < 40 or width < 40:
            price += 40

        price = round(price / 5) * 5

        # Save to database
        calculation_date = datetime.now().strftime('%Y-%m-%d')
        verification_date = (datetime.now() + timedelta(days=5)).strftime('%Y-%m-%d')
        with sqlite3.connect('orcamento.db') as conn:
            cursor = conn.cursor()
            cursor.execute('''
                INSERT INTO budgets (client_name, seller_name, length, width, base, background, pattern, template, calculation_date, verification_date, price)
                VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
            ''', (client_name, seller_name, length, width, base, background, pattern, template, calculation_date, verification_date, price))
            conn.commit()
        conn.close()

        return redirect(url_for('index'))

    return render_template('index.html')

@app.route('/view')
def view_budgets():
    with sqlite3.connect('orcamento.db') as conn:
        cursor = conn.cursor()
        cursor.execute('SELECT * FROM budgets ORDER BY id DESC')
        budgets = cursor.fetchall()
    conn.close()
    return render_template('view.html', budgets=budgets)

if __name__ == '__main__':
    init_db()
    app.run(debug=True)
4. templates/index.html
This file contains the HTML form and the table to display results.

html
Copy code
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Orçamento do Produto</title>
    <link rel="stylesheet" href="{{ url_for('static', filename='styles.css') }}">
</head>
<body>
    <header>
        <div class="logo-container">
            <img src="https://dcdn.mitiendanube.com/stores/001/733/837/themes/amazonas/1-img-934205408-1690839010-8d9b95d5116720928eda0072effd58b91690839011-480-0.png?900093959" alt="Acrisign Logo" class="logo">
            <h1>Orçamento do Produto</h1>
        </div>
    </header>

    <div class="container">
        <form method="POST">
            <label for="clientName">Nome do Cliente:</label>
            <input type="text" id="clientName" name="clientName" required>

            <label for="sellerName">Nome do Vendedor:</label>
            <input type="text" id="sellerName" name="sellerName" required>

            <label for="length">Comprimento (cm):</label>
            <input type="number" id="length" name="length" required>

            <label for="width">Largura (cm):</label>
            <input type="number" id="width" name="width" required>

            <label>Com Base?</label>
            <div class="radio-group">
                <label><input type="radio" name="base" value="yes" required> Sim</label>
                <label><input type="radio" name="base" value="no" required> Não</label>
            </div>

            <div id="additional-options">
                <label>Com Fundo?</label>
                <div class="radio-group">
                    <label><input type="radio" name="background" value="yes"> Sim</label>
                    <label><input type="radio" name="background" value="no"> Não</label>
                </div>

                <label>Com Padrão?</label>
                <div class="radio-group">
                    <label><input type="radio" name="pattern" value="yes"> Sim</label>
                    <label><input type="radio" name="pattern" value="no"> Não</label>
                </div>

                <label>Com Template?</label>
                <div class="radio-group">
                    <label><input type="radio" name="template" value="yes"> Sim</label>
                    <label><input type="radio" name="template" value="no"> Não</label>
                </div>
            </div>

            <button type="submit">Calcular Preço</button>
        </form>
        <br>
        <a href="{{ url_for('view_budgets') }}">Ver Orçamentos Anteriores</a>
    </div>
</body>
</html>
5. templates/view.html
This file displays a list of previous budgets stored in the database.

html
Copy code
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Orçamentos Anteriores</title>
    <link rel="stylesheet" href="{{ url_for('static', filename='styles.css') }}">
</head>
<body>
    <header>
        <h1>Orçamentos Anteriores</h1>
    </header>

    <div class="container">
        <table id="result-table">
            <thead>
                <tr>
                    <th>ID</th>
                    <th>Cliente</th>
                    <th>Vendedor</th>
                    <th>Comprimento (cm)</th>
                    <th>Largura (cm)</th>
                    <th>Base</th>
                    <th>Fundo</th>
                    <th>Padrão</th>
                    <th>Template</th>
                    <th>Data de Cálculo</th>
                    <th>Data de Verificação</th>
                    <th>Preço (R$)</th>
                </tr>
            </thead>
            <tbody>
                {% for budget in budgets %}
                <tr>
                    <td>{{ budget[0] }}</td>
                    <td>{{ budget[1] }}</td>
                    <td>{{ budget[2] }}</td>
                    <td>{{ budget[3] }}</td>
                    <td>{{ budget[4] }}</td>
                    <td>{{ budget[5] }}</td>
                    <td>{{ budget[6] }}</td>
                    <td>{{ budget[7] }}</td>
                    <td>{{ budget[8] }}</td>
                    <td>{{ budget[9] }}</td>
                    <td>{{ budget[10] }}</td>
                    <td>R$ {{ budget[11] }}</td>
                </tr>
                {% endfor %}
            </tbody>
        </table>
        <br>
        <a href="{{ url_for('index') }}">Voltar</a>
    </div>
</body>
</html>
6. static/styles.css
This file contains the CSS for styling the application.

css
Copy code
body {
    font-family: 'Arial', sans-serif;
    background-color: #f4f4f4;
    color: #333;
    margin: 0;
    padding: 0;
}
header {
    background-color: white;
    color: #51A8B1;
    padding: 20px;
    text-align: center;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}
.logo {
    width: 150px;
    height: auto;
}
.container {
    max-width: 600px;
    margin: 20px auto;
    padding: 20px;
    background-color: white;
    border-radius: 8px;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}
label {
    font-weight: bold;
    display: block;
    margin-bottom: 5px;
}
input[type="number"], input[type="text"], input[type="radio"] {
    margin-bottom: 10px;
    padding: 8px;
    border: 1px solid #ccc;
    border-radius: 4px;
    width: calc(100% - 16px);
    box-sizing: border-box;
}
input[type="radio"] {
    width: auto;
}
.radio-group {
    display: flex;
    align-items: center;
    margin-bottom: 10px;
}
.radio-group label {
    margin: 0 10px;
}
button {
    background-color: #51A8B1;
    color: white;
    border: none;
    padding: 10px 20px;
    border-radius: 4px;
    cursor: pointer;
    font-size: 16px;
    width: 100%;
    box-sizing: border-box;
    margin-top: 10px;
}
button:hover {
    background-color: #3e8e8e;
}
#result-table {
    margin-top: 20px;
    width: 100%;
    border-collapse: collapse;
}
#result-table th, #result-table td {
    border: 1px solid #ddd;
    padding: 8px;
    text-align: left;
}
#result-table th {
    background-color: #51A8B1;
    color: white;
}
Step 2: Instructions to Install the Application on a Debian Server
1. Install Python and Pip
First, ensure that Python and Pip are installed on your Debian server.

bash
Copy code
sudo apt update
sudo apt install python3 python3-pip -y
2. Install Virtualenv (optional but recommended)
Create a virtual environment for your application:

bash
Copy code
pip3 install virtualenv
virtualenv venv
source venv/bin/activate
3. Install Flask and SQLite
Install Flask and SQLite3 using pip:

bash
Copy code
pip install flask
sudo apt install sqlite3
4. Set Up Your Application
Upload the orcamento_app directory to your server.
Navigate to the directory and run the application:
bash
Copy code
cd orcamento_app
python app.py
5. Run the Application
You can access the application by opening a web browser and navigating to http://your-server-ip:5000.

6. Optional: Run the Application in Production
For production use, consider running the application with a production server like gunicorn and setting up Nginx as a reverse proxy.

bash
Copy code
pip install gunicorn
gunicorn -w 4 app:app
Set up Nginx to forward requests to your Flask app.

This setup will provide a fully functional Python-based "orcamento apps" with budget calculation, saving results to an SQL database, and viewing old budgets, all hosted on a Debian server.