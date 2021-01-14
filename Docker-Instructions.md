
```
FROM python:3.8-slim-buster

ENV VIRTUAL_ENV=/opt/venv
RUN python3 -m venv $VIRTUAL_ENV
ENV PATH="$VIRTUAL_ENV/bin:$PATH"

# Install dependencies:
COPY requirements.txt .
RUN pip install -r requirements.txt

# Run the application:
RUN mkdir /ifitsync
WORKDIR /ifitsync

CMD ["python", "ifitsync.py"]
```

After building the image, run it with the following command:

`docker run  -d  --name ifitsnyc  -v ~/ifitsync:/ifitsync <image name>`

Courtesy of @1h8fulkat
