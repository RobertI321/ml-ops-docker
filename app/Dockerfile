FROM python:3.9-slim

ENV MONGO_DB_USERNAME=admin \
    MONGO_DB_PWD=password

RUN mkdir -p /home/app

COPY Requirements.txt /home/app/
COPY . /home/app

WORKDIR /home/app

RUN pip3 install -r Requirements.txt

CMD ["python", "app.py"]