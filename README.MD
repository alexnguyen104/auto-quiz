How to use (Hướng dẫn sử dụng):
-----
<br/>
‼ Recommend: use python 3.9.x or below

### 0. Clone the source code

```
git clone https://github.com/alexnguyen104/auto-quiz.git
cd auto-quiz/
```
- Or download the zip file

### 1. Create a virtual environment

- Install <b>virtualenv</b>:

```
// MAC OS
pip3 install virtualenv

// WINDOWS
pip install virtualenv
```

- Create a virtual environment:
```
// MAC OS
python3 -m venv env

// WINDOWS
python -m venv env
```
- Activate the virtual environment:
```
// MAC OS
source env/bin/activate

// WINDOWS (chạy trong cmd)
env\Scripts\activate.bat

or

env\Scripts\activate
```
‼ In case you need to deactivate the virtual environment, run:
```
deactivate
```

### 2. Create <b>.env</b> file

- <b>.env</b> file content:
```
OPENAI-API-KEY=...
```
- Use your personal OpenAI API key
- For security reasons, the .env file is not included in the GitHub repository

### 3. Install required libraries

```
// MAC OS
pip3 install -r requirements.txt

// WINDOWS
pip install -r requirements.txt
```

4. Run <b>server.py</b> file:
```
// MAC OS
python3 server.py

// WINDOWS
python server.py
```
