```bash
hello-flask-pwa/
│
├── app/
│   ├── static/
│   │   ├── icons/
│   │   │   ├── p-192.svg
│   │   │   └── p-512.svg
│   │   ├── manifest.json
│   │   └── service-worker.js
│   ├── templates/
│   │   └── index.html
│   └── app.py
│
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
└── README.md
```

# Hello Flask PWA

Projeto base de PWA usando Flask.

## Rodar sem Docker
```bash
python -m venv venv
source venv/bin/activate
pip install flask
python app/app.py
```

## Rodar com Docker
```bash
docker-compose up --build
```


# hello-flask-pwa
