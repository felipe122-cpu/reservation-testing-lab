# Reservation Testing Lab

Sistema de reservas con pruebas unitarias usando Pytest.

## Objetivo

Demostrar que las reglas de negocio del sistema de reservas funcionan correctamente mediante pruebas automatizadas.

## Requisitos Previos

- Python 3.12+
- Git

## Instalación y Ejecución

1. Ejecución
- Activar el entorno virtual:
  - Windows PowerShell:
    ```powershell
    python -m venv .venv
    .venv\Scripts\Activate.ps1
    ```
  - Linux o macOS:
    ```bash
    python3 -m venv .venv
    source .venv/bin/activate
    ```
- Instalar dependencias:
  ```bash
  python -m pip install --upgrade pip
  python -m pip install -r requirements.txt
  ```
- Ejecutar tests:
1. Clonar el repositorio:
git clone <url-del-repositorio>
cd reservation-testing-lab
code .
activar el entorno virtual
instalar dependencias
ejecutar tests:
- Ejecute frecuentemente la suite durante el desarrollo.
python -m pytest -v
- Ejecute únicamente validadores cuando sea necesario:
python -m pytest tests/test_validators.py -v
- Ejecute únicamente las pruebas relacionadas con duración:
python -m pytest -k duration -v
- Deténgase en el primer fallo durante depuración:
python -m pytest -x -v