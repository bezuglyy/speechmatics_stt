# Speechmatics STT для Home Assistant

Интеграция Speechmatics для распознавания речи в Home Assistant.

## Возможности

- настройка API-ключа через Config Flow;
- выбор языка и operating point;
- ограничение максимальной задержки;
- регистрация провайдера STT;
- локальные иконка и логотип.

## Установка и настройка

Через HACS добавьте `bezuglyy/speechmatics_stt` как Integration. Вручную скопируйте `custom_components/speechmatics_stt` в `/config/custom_components/` и перезапустите HA. Затем укажите API-ключ Speechmatics, язык, operating point и максимальную задержку.

## Архитектура

`stt.py` реализует провайдер STT, `config_flow.py` валидирует параметры, `const.py` содержит значения по умолчанию. Ключ хранится только в Config Entry.

Требование: `speechmatics-rt>=0.5.0` из `manifest.json`.

## Лицензия

MIT.
