FROM python:3.13.13-alpine3.23
WORKDIR /usr/src/app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 80
ENTRYPOINT ["gunicorn", "app:app",  "-b", "0.0.0.0:80",  "--log-file", "-",  "--access-logfile", "-",  "--workers", "4", "--keep-alive", "0"]
