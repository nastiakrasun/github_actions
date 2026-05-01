# GitHub Actions Attestation Project

Проєкт створено для виконання атестаційного завдання з GitHub Actions.

## Реалізовані задачі

1. **Автоматичне тестування з Pytest**  
   Workflow: `.github/workflows/pytest.yml`

2. **Перевірка стилю коду / Linting**  
   Workflow: `.github/workflows/lint.yml`

3. **Мультиверсійне тестування**  
   Workflow: `.github/workflows/multiversion.yml`  
   Тестування виконується на Python 3.10, 3.11 і 3.12.

4. **Збірка Docker-контейнера**  
   Workflow: `.github/workflows/docker-build.yml`

5. **Автоматичний HTML-звіт**  
   Workflow: `.github/workflows/html-report.yml`  
   HTML-звіт створюється через `pytest-html` і завантажується як artifact.

## Структура проєкту

```text
.
├── .github/workflows/
│   ├── pytest.yml
│   ├── lint.yml
│   ├── multiversion.yml
│   ├── docker-build.yml
│   └── html-report.yml
├── src/
│   ├── __init__.py
│   └── calculator.py
├── tests/
│   └── test_calculator.py
├── Dockerfile
├── requirements.txt
└── README.md
```

## Локальний запуск

```bash
pip install -r requirements.txt
pytest -v
flake8 src tests --max-line-length=88
```

## Docker

```bash
docker build -t github-actions-attestation .
docker run --rm github-actions-attestation
```
