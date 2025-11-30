FROM python:3.12

ENV PYTHONUNBUFFERED=1

WORKDIR /shop_app

COPY req.txt /auction_car/
RUN pip install gunicorn
RUN pip install setuptools
RUN pip install --upgrade pip && \
    pip install -r req.txt

COPY . /shop_app/