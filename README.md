# 🏆 PaddleOCR - Production OCR Solution

Проект для работы с **PaddleOCR** - лучшим универсальным OCR инструментом (9.6/10 в рейтинге).

## 📊 Почему PaddleOCR?

- 🥇 **#2 по популярности**: 59.2k GitHub stars
- 🌏 **109 языков**: Лучшая мультиязычная поддержка
- 🧠 **SOTA результаты**: 95%+ точность
- ⚡ **Высокая скорость**: 10-15 стр/сек на GPU
- 🔓 **Apache 2.0**: Свободная коммерческая лицензия
- 🏢 **Production-ready**: От Baidu, используется в тысячах проектов

## 🚀 Быстрый старт

### Установка

```bash
# Создать виртуальное окружение
python3 -m venv venv
source venv/bin/activate  # Linux/Mac
# или
venv\Scripts\activate  # Windows

# Установить зависимости
pip install -r requirements.txt
```

### Базовое использование

```bash
# Распознать текст из изображения
python paddleocr_basic.py --image_path path/to/image.jpg

# Обработать PDF документ
python paddleocr_pdf.py --pdf_path path/to/document.pdf

# Пакетная обработка
python paddleocr_batch.py --input_dir ./input --output_dir ./output
```

## 📁 Структура проекта

```
ocr/
├── README.md                    # Этот файл
├── requirements.txt             # Зависимости
├── ТОП-10_OCR_ИНСТРУМЕНТОВ.md  # Сравнение OCR инструментов
├── paddleocr_basic.py          # Базовое распознавание
├── paddleocr_pdf.py            # Обработка PDF
├── paddleocr_batch.py          # Пакетная обработка
├── paddleocr_advanced.py       # Продвинутые функции
├── input/                       # Входные файлы
├── output/                      # Результаты
└── examples/                    # Примеры использования
```

## 🎯 Возможности

### 1. Базовое распознавание текста
- ✅ Изображения (JPG, PNG, BMP, TIFF)
- ✅ Множество языков (латиница, кириллица, китайский, и др.)
- ✅ Определение ориентации текста
- ✅ Определение границ текстовых блоков

### 2. PDF обработка
- ✅ Конвертация PDF в изображения
- ✅ Постраничное распознавание
- ✅ Сохранение в Markdown/JSON
- ✅ Извлечение структуры документа

### 3. Продвинутые функции
- ✅ Распознавание таблиц (PP-StructureV3)
- ✅ Распознавание формул
- ✅ Layout анализ
- ✅ Мультиязычное распознавание

## 📖 Документация

### PaddleOCR ресурсы:
- **GitHub**: https://github.com/PaddlePaddle/PaddleOCR
- **Официальный сайт**: https://www.paddleocr.ai/
- **Документация**: https://paddlepaddle.github.io/PaddleOCR/
- **Русская документация**: https://github.com/PaddlePaddle/PaddleOCR/blob/main/doc/doc_ru/README.md

### Наша документация:
- `ТОП-10_OCR_ИНСТРУМЕНТОВ.md` - Подробное сравнение OCR инструментов
- `examples/` - Примеры кода для различных сценариев

## 🛠️ Требования

### Минимальные:
- Python 3.8+
- 4GB RAM
- CPU (работает, но медленно)

### Рекомендуемые:
- Python 3.10+
- 8GB+ RAM
- NVIDIA GPU с 4GB+ VRAM
- CUDA 11.2+

## 📊 Производительность

| Задача | CPU | GPU (RTX 3060) |
|--------|-----|----------------|
| Одна страница | 2-3 сек | 0.3-0.5 сек |
| 100 страниц | 3-5 мин | 30-50 сек |
| Таблицы | 5-8 сек | 1-2 сек |

## 🔧 Настройка

### GPU (рекомендуется)
```python
from paddleocr import PaddleOCR

ocr = PaddleOCR(
    use_angle_cls=True,  # Определение угла поворота
    lang='en',           # Язык: en, ch, ru, и др.
    use_gpu=True,        # Использовать GPU
    show_log=False       # Отключить логи
)
```

### CPU (для слабых систем)
```python
ocr = PaddleOCR(
    use_angle_cls=False,  # Отключить для скорости
    lang='en',
    use_gpu=False,
    show_log=False
)
```

## 🌐 Поддерживаемые языки

PaddleOCR поддерживает **109 языков**, включая:

- `en` - English
- `ru` - Russian (Русский)
- `ch` - Chinese (中文)
- `fr` - French
- `de` - German
- `es` - Spanish
- `ar` - Arabic
- `hi` - Hindi
- И многие другие...

Полный список: https://github.com/PaddlePaddle/PaddleOCR/blob/main/doc/doc_en/multi_languages_en.md

## 🤝 Лицензия

- **PaddleOCR**: Apache License 2.0
- **Этот проект**: Apache License 2.0

Свободное использование в коммерческих проектах! ✅

## 📞 Поддержка

- 📧 Issues: https://github.com/PaddlePaddle/PaddleOCR/issues
- 💬 Discussions: https://github.com/PaddlePaddle/PaddleOCR/discussions
- 📚 Tutorials: https://www.paddlepaddle.org.cn/tutorials

## 🎉 Начало работы

1. Установите зависимости: `pip install -r requirements.txt`
2. Положите изображение в `input/`
3. Запустите: `python paddleocr_basic.py --image_path input/test.jpg`
4. Результат в `output/`

**Happy OCR! 🚀**
# ocr-Padle
