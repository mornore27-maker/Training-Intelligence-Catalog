# Training Intelligence · RU · Open Food Facts

Данные предоставлены [участниками Open Food Facts](https://world.openfoodfacts.org/data).
Отдельная производная база распространяется по [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
Содержимое предоставлено по [DbCL 1.0](https://opendatacommons.org/licenses/dbcl/1-0/).
Фотографии и личные данные не включены. Записи отобраны по рынку, коду или бренду.
Присутствие конкретного товара в российских магазинах не гарантируется.
Фасовка лишь подсказывает единицу. Сверьте значения с этикеткой.

SHA-256 исходной табличной выгрузки Open Food Facts в формате gzip равен `b3d0a99ae01e541a102bb9a9535a5c93e3ed635163d14297e5d8e97bbf1402cb`.
Версия 2026122801 содержит 5419 карточек. Скачайте эту папку с блоками и выполните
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
