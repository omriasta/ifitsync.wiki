Dockerfile:
```
FROM python:3.8-slim-buster

# Install dependencies:
COPY requirements.txt .
RUN pip install -r requirements.txt

# Run the application:
RUN mkdir /ifitsync
WORKDIR /ifitsync

CMD ["python", "ifitsync.py"]
```
You will need to first run this outside of docker to obtain token.pickle, ifit-credentials.json and make sure that you have const.py updated with the client id and secret for ifit. 

You will not be able to login as the container will not present a terminal or browser to allow access to your google account.

Build the image by running: 

`docker build -t ifitsync .` 

you should have the above code inside a "Dockerfile"

After building the image, run it with the following command:

`docker run  -d  --name ifitsnyc  -v ~/ifitsync:/ifitsync <image name>`

Courtesy of @1h8fulkat
