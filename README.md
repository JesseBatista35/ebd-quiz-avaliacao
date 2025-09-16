# EBD Quiz — Avaliação de Professores (Flask + MySQL)

Aplicação simples para avaliação da didática de professores da classe de Jovens/Adolescentes (Escola Bíblica Dominical).
Projeto em Flask com MySQL (SQLAlchemy). Código-fonte preparado para deploy em serviços gratuitos (ex.: PythonAnywhere, Render, Railway).

## Estrutura
- `app.py` — aplicação Flask
- `models.py` — models SQLAlchemy
- `schema.sql` — SQL para criar banco e tabelas
- `templates/` — templates Jinja2 (Bootstrap)
- `requirements.txt` — dependências

## Como rodar localmente
1. Criar virtualenv:
   ```bash
   python -m venv venv
   source venv/bin/activate   # linux / mac
   venv\Scripts\activate      # windows
