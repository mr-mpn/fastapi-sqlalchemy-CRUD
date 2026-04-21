1- create the venv if not 
python3 -m venv venv

2- enter the venv
venv\Scripts\activate

3- install dependencies
pip install -r requirements.txt

4- Run the backend 
uvicorn main:app --reload