FROM apache/superset:latest
USER root
# Superset 4.1+ image'leri paketleri /app/.venv içinde tutar; düz `pip install`
# sistem Python'una kurar ve Superset psycopg2'yi göremez. Bu yüzden venv'e kuruyoruz.
RUN . /app/.venv/bin/activate && uv pip install --no-cache psycopg2-binary
USER superset
