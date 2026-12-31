# FileNest WorkTools · Batch file renaming

[English](#english) · [繁體中文](#繁體中文) · [Español](#español)

**Two products. Both have a file called `front.jpg`.** Give each product its own prefix before combining the folders. Keep the angle in the name so a teammate can find the right shot without opening every photo.

| Folder | Original | Prefix | Expected copy |
|---|---|---|---|
| Blue mug | front.jpg | MUG-042_ | MUG-042_front.jpg |
| Blue mug | side.jpg | MUG-042_ | MUG-042_side.jpg |
| Red mug | front.jpg | MUG-043_ | MUG-043_front.jpg |

## English

[Try batch renaming in your browser](https://filenestworktools.com/en/tools/batch-file-renamer?utm_source=github&utm_medium=referral&utm_campaign=file_automation&utm_content=readme_en)

1. Select one product at a time. For the blue mug, add the prefix **MUG-042_** and keep extensions on.
2. Check the preview against the table. If you see the prefix twice, remove previously renamed copies from the selection.
3. Download the ZIP. Repeat with **MUG-043_** for the red mug before combining the copies.

**Month-end receipts** · Add **2026-12_** to December receipts only. Keep the merchant name so you can search by month or shop.

## 繁體中文

[開啟批次改名工具](https://filenestworktools.com/zh/tools/batch-file-renamer?utm_source=github&utm_medium=referral&utm_campaign=file_automation&utm_content=readme_zh)

藍杯和紅杯的正面照都叫 front.jpg，放進同一個資料夾前，先分批加上商品編號。

1. 只選藍杯照片，加上前綴 **MUG-042_**，保留副檔名。
2. 對照上表預覽。如果編號出現兩次，先移除已改過名的副本。
3. 下載 ZIP。紅杯改用 **MUG-043_**，解壓縮後再合併兩批照片。

**月底整理收據** · 只選十二月的收據，加上 **2026-12_**，保留店名。日後搜尋月份或店名都找得到。

## Español

[Renombrar archivos en el navegador](https://filenestworktools.com/es/tools/batch-file-renamer?utm_source=github&utm_medium=referral&utm_campaign=file_automation&utm_content=readme_es)

Las dos tazas tienen una foto llamada front.jpg. Antes de juntar las fotos, añade el código de cada producto por separado.

1. Selecciona solo las fotos de la taza azul. Añade **MUG-042_** como prefijo y conserva las extensiones.
2. Compara la vista previa con la tabla. Si el código aparece dos veces, quita de la selección las copias ya renombradas.
3. Descarga el ZIP. Repite con **MUG-043_** para la taza roja y luego reúne las copias.

**Recibos de fin de mes** · Añade **2026-12_** solo a los recibos de diciembre. Conserva el nombre de la tienda para buscar por mes o comercio.

## Practice files · 練習檔 · Archivos de práctica

Three fictional photo notes · 三份模擬拍攝筆記 · Tres notas ficticias de fotografía

Save as TXT · 儲存為 TXT · Guardar como TXT

| File | + MUG-042_ |
|---|---|
| front.txt | MUG-042_front.txt |
| side.txt | MUG-042_side.txt |
| base.txt | MUG-042_base.txt |

### Python 3 · Create samples locally / 建立練習檔 / Crear ejemplos

```python
from pathlib import Path
from tempfile import mkdtemp

folder = Path(mkdtemp(prefix='mug-', dir='.')).resolve()
print(folder)
for angle in ('front', 'side', 'base'):
    note = folder / (angle + '.txt')
    note.write_text('MUG-042 / ' + angle, encoding='utf-8')
    print(note.name, '->', 'MUG-042_' + note.name)
```

## Check a ZIP before delivery · 交件前檢查 · Revisar el ZIP

**Did every file arrive unchanged?** Run this optional Python 3 check in the same session after the sample above. It reads the ZIP without extracting it. Use only your own small test ZIP.

把下載的測試 ZIP 路徑貼入提示，檢查三個檔名和內容是否符合預期。只用自己的小型測試檔。

Pega la ruta del ZIP de prueba para comprobar los tres nombres y el contenido. Usa solo tu propio ZIP pequeño.

```python
from zipfile import ZipFile

expected = {'MUG-042_' + p.name: p.read_bytes()
            for p in folder.glob('*.txt')}
with ZipFile(input('ZIP path: ').strip()) as archive:
    names = [i.filename for i in archive.infolist() if not i.is_dir()]
    if len(expected) != 3 or sorted(names) != sorted(expected):
        raise ValueError(('Check names / 檢查檔名 / Revisar nombres', names))
    for name, original in expected.items():
        with archive.open(name) as copy:
            if copy.read(len(original) + 1) != original:
                raise ValueError(name)
print('3/3 OK')
```
