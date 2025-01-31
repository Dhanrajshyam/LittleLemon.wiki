# 🚀 Getting Started

Follow these steps to set up **Little Lemon** locally.

## 1️⃣ Clone the Repository
```sh
git clone https://github.com/Dhanrajshyam/LittleLemon.git
cd LittleLemon
```

## 2️⃣ Set Up a Virtual Environment
```sh
python -m pip install pipenv
pipenv shell
```

## 3️⃣ Install Dependencies
```sh
pipenv install
```
Update database dependencies and connection in /Littlelemon/setting.py file

## 4️⃣ Run Migrations
```sh
python manage.py makemigrations
python manage.py migrate
```

## 5️⃣ Start the Server
```sh
python manage.py runserver
```
Visit http://127.0.0.1:8000/ to see the app running.