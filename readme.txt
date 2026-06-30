create virtual environment if not there
by typing script: python -m venv amharic_venv
then activate the env amharic_venv\Scripts\activate
then you create the database in mysql client as: create database amharic_recognition_db; 
then install requirements : pip install -r requirements.txt 
python manage.py makemigrations
python manage.py migrate 
"""python scripts/download_real_dataset.py if dataset not generated or data not available if available follow on to next step
python scripts/import_real_amharic.py
python manage.py collectstatic"""      if you dont get the dataset with code run thses if you got it dont do it 
if you dont get to sign from the id then do this python manage.py createsuperuser
python manage.py runserver
if you want to train data you can from admin better to use xgboost+vgg16 it takes nearly 1hour to train 
but much you train that much accuracy it gives
if super already exists use admin as user id and password
for user user id Uer@123 pass