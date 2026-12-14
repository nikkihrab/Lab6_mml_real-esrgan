# Лабораторна робота №6: Real-ESRGAN (робота з відкритим кодом)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nikkihrab/Lab6_mml_real-esrgan/blob/main/Veronika_Hryb_FB-31_LR6.ipynb)

**Стаття:** Real-ESRGAN: Training Real-World Blind Super-Resolution with Pure Synthetic Data (Wang, Xie, Dong, Shan), ICCV Workshops 2021, [arXiv:2107.10833](https://arxiv.org/abs/2107.10833)
**Офіційний код:** https://github.com/xinntao/Real-ESRGAN

Репозиторій містить протокол лабораторної роботи у вигляді ноутбука `Veronika_Hryb_FB-31_LR6.ipynb`:
короткий опис статті, розбір коду, запуск офіційного демо авторів (скрипт `inference_realesrgan.py` з репозиторію
Real-ESRGAN, який ноутбук завантажує автоматично), порівняння на реальних фото,
синтетичний експеримент (Bicubic, Real-ESRNet, Real-ESRGAN; PSNR/SSIM), перевірка режиму tile та ідеї покращення.
Алгоритм не змінювався.

## Приклад результату

Реальне фото низької якості, збільшення ×4 (файли з папки `demo_results/`):

<table>
  <tr>
    <td align="center">Вхід (256×256)</td>
    <td align="center">Real-ESRGAN ×4 (1024×1024)</td>
  </tr>
  <tr>
    <td><img src="demo_results/beach_input.png" width="320"></td>
    <td><img src="demo_results/beach_x4_realesrgan.png" width="320"></td>
  </tr>
</table>

## Як запустити

### Варіант 1. Google Colab

1. Натисніть кнопку **Open In Colab** вище.
2. За бажання ввімкніть GPU: *Runtime → Change runtime type → T4 GPU* (на CPU теж працює, але повільніше).
3. Виконайте *Runtime → Run all*. Першу клітинку виконувати довше, бо завантажуються репозиторії та ваги.
4. Результати зберігаються в папці `demo_results/` (у Colab вона тимчасова; остання клітинка пропонує завантажити її архівом).

### Варіант 2. Локально

1. Python 3.10 або новіший.
2. `pip install -r requirements.txt`, потім `pip install notebook` (щоб відкрити ноутбук).
3. Відкрийте ноутбук і виконайте всі клітинки.

Першу клітинку ноутбука можна запускати і без попереднього встановлення залежностей: вона сама доставить лише ті пакети, яких немає.
Вона завантажує **фіксовані релізи** Real-ESRGAN (v0.3.0) і BasicSR (v1.4.2) як zip-архіви (git не потрібен),
створює відсутній `version.py` і виправляє один застарілий імпорт torchvision (сам алгоритм не змінюється).

## Що буде завантажено

- Ваги `RealESRGAN_x4plus.pth` і `RealESRNet_x4plus.pth` з офіційних релізів: по ~67 МБ, разом **~134 МБ**.
- Репозиторії Real-ESRGAN та BasicSR (папки `Real-ESRGAN/` і `BasicSR/`). У Git вони не додаються (див. `.gitignore`).

## Середовище та час виконання

- Виконано в Google Colab (середовище без GPU): Python 3.13, torch 2.14.1 (CPU). Раніше ноутбук також запускався локально на CPU (Python 3.13.7, torch 2.15.0). Виводи, збережені в ноутбуці, отримано в Colab.
- Час на CPU в Colab: офіційний скрипт `inference_realesrgan.py` для зображення 220×220 близько 31 с (разом із запуском процесу та завантаженням моделі); через клас `RealESRGANer` 256×256 близько 36 с, 512×256 близько 82 с. На GPU обробка очікувано швидша.

## Ліцензії оригінальних репозиторіїв

- Real-ESRGAN: BSD 3-Clause License
- BasicSR: Apache License 2.0

Код і ваги моделей належать їхнім авторам; тут вони використовуються лише в навчальних цілях.
