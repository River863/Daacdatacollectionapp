# Environmental Data Collection Demo

Streamlit prototype for structured surface-temperature measurements, validation, duplicate-date review, record identifiers and CSV export.

Run `pip install -r requirements.txt` and `streamlit run app.py`. Configure the environment variable `DAAC_ADMIN_CODE` with a new strong secret before using administrative review or export. Never commit credentials. Without configuration those features are disabled.

Use fictional data only. Local CSV storage is intended for a single-user demo, not production or confidential data. The previous embedded demo code must not be reused.
