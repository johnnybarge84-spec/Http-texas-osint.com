[
  {"name":"PARCEL_NUMBER","start":0,"width":18},
  {"name":"ACCOUNT_NUMBER","start":18,"width":12},
  {"name":"OWNER_NAME","start":30,"width":50},
  {"name":"OWNER_ADDRESS","start":80,"width":50},
  {"name":"CITY_STATE","start":130,"width":30},
  {"name":"ZIP","start":160,"width":10},
  {"name":"TAXYR","start":170,"width":4},
  {"name":"TAX_TYPE","start":174,"width":6},
  {"name":"AMOUNT_CURRENT","start":180,"width":12},
  {"name":"AMOUNT_PRIOR","start":192,"width":12},
  {"name":"INTEREST_FEES","start":204,"width":10},
  {"name":"TOTAL_DUE","start":214,"width":12},
  {"name":"SALE_DATE","start":226,"width":10},
  {"name":"SALE_STATUS","start":236,"width":12},
  {"name":"LEGAL_DESC","start":248,"width":120}
]https://github.com/johnnybarge84-spec/johnnybarge84-spec-GSOG-INTELLIGENCE-PLATFORMFROM python:3.11-slim
WORKDIR /app
COPY . /app
RUN pip install --no-cache-dir -r ingest_worker/requirements.txt
RUN python -m spacy download en_core_web_sm || true
ENV PYTHONUNBUFFERED=1
ENTRYPOINT ["python", "tools/run_trw_pipeline.py"]ghcr.io
