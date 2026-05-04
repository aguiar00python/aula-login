# Configurar o alembic

no terminal rodar: python -m alembic init migrations

entra no aquivo migrations

linha 89
apague o link  e deixe assim
sqlalchemy.url =

# para rodar o alembic

# gerar o migration
python -m alembic revision --autogenerate -m "criar tabela usuarios"


# aplicar a migration no banco
python -m alembic upgrade head