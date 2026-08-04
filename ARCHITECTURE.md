# Архитектура и эксплуатация

`config_flow.py` проверяет API-ключ и параметры, `stt.py` реализует провайдер Speechmatics для Home Assistant, `const.py` содержит значения по умолчанию. Внешняя зависимость устанавливается по `manifest.json`.

API-ключ хранится только в Config Entry. При ошибках проверяйте operating point, язык и лимит задержки.
