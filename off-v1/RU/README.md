# Training Intelligence · RU · Open Food Facts

Данные предоставлены [участниками Open Food Facts](https://world.openfoodfacts.org/data).
Отдельная производная база распространяется по [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
Содержимое предоставлено по [DbCL 1.0](https://opendatacommons.org/licenses/dbcl/1-0/).
Фотографии и личные данные не включены. Записи отобраны по рынку, коду или бренду.
Присутствие конкретного товара в российских магазинах не гарантируется.
Фасовка лишь подсказывает единицу. Сверьте значения с этикеткой.

SHA-256 исходной табличной выгрузки Open Food Facts в формате gzip равен `b3d0a99ae01e541a102bb9a9535a5c93e3ed635163d14297e5d8e97bbf1402cb`.
Версия 2026122802 содержит 5435 карточек. Скачайте эту папку с блоками и выполните
следующий код в ней с помощью Python 3, чтобы получить отдельный файл SQLite.
Для повторного использования ключ и приложение не нужны.
Проверка хешей устанавливает целостность относительно манифеста.
Само приложение также проверяет подпись манифеста.

```python
import gzip, hashlib, pathlib
p = pathlib.Path
sha = lambda b: hashlib.sha256(b).hexdigest()
_, header, *parts = p('manifest.ti').read_text('ascii').splitlines()
data = bytearray()
for line in parts:
    raw, packed, size = line.split()
    blob = p('blocks', packed+'.gz').read_bytes()
    assert len(blob)==int(size) and sha(blob)==packed
    block = gzip.decompress(blob)
    assert sha(block)==raw
    data.extend(block)
assert sha(data)==header.split()[-1]
p('open-food-facts.sqlite').write_bytes(data)
```

## Сверка этикеток

Значения на 100 г или 100 мл сверены с фотографиями участников Open Food Facts. Названия и фасовка взяты из их табличной выгрузки. Ссылки ведут к проверенным версиям снимков.

- [4600494600531](https://images.openfoodfacts.org/images/products/460/049/460/0531/nutrition_ru.10.400.jpg)
- [4601674083618](https://images.openfoodfacts.org/images/products/460/167/408/3618/nutrition_ru.10.400.jpg)
- [4602328005000](https://images.openfoodfacts.org/images/products/460/232/800/5000/nutrition_ru.11.400.jpg)
- [4605825004248](https://images.openfoodfacts.org/images/products/460/582/500/4248/nutrition_ru.17.400.jpg)
- [4605922010043](https://images.openfoodfacts.org/images/products/460/592/201/0043/nutrition_ru.10.400.jpg)
- [4606419002831](https://images.openfoodfacts.org/images/products/460/641/900/2831/nutrition_ru.16.400.jpg)
- [4607004013058](https://images.openfoodfacts.org/images/products/460/700/401/3058/nutrition_ru.10.400.jpg)
- [4607041458331](https://images.openfoodfacts.org/images/products/460/704/145/8331/nutrition_ru.13.400.jpg)
- [4607052762960](https://images.openfoodfacts.org/images/products/460/705/276/2960/nutrition_ru.10.400.jpg)
- [4607183456318](https://images.openfoodfacts.org/images/products/460/718/345/6318/nutrition_ru.10.400.jpg)
- [4620023761663](https://images.openfoodfacts.org/images/products/462/002/376/1663/nutrition_ru.10.400.jpg)
- [4620032651191](https://images.openfoodfacts.org/images/products/462/003/265/1191/nutrition_ru.10.400.jpg)
- [4630012981538](https://images.openfoodfacts.org/images/products/463/001/298/1538/nutrition_ru.7.400.jpg)
- [4630012982221](https://images.openfoodfacts.org/images/products/463/001/298/2221/nutrition_ru.10.400.jpg)
- [4650056068491](https://images.openfoodfacts.org/images/products/465/005/606/8491/nutrition_ru.10.400.jpg)
- [4650061331221](https://images.openfoodfacts.org/images/products/465/006/133/1221/nutrition_ru.13.400.jpg)
