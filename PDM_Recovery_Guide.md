# Ръководство за възстановяване на Alibre Safe PDM след прекъсване на тока

> **Дата на първото възникване:** 10.03.2026  
> **Компютър:** DESKTOP-5JPP6TD  
> **PDM потребител:** Alibreserver\Proektant1  
> **PDM сървър:** Alibreserver (192.168.0.219)  
> **Vault:** Alibre Safe (GUID: F115FF53-2203-4062-81C7-09C609F2E8AD)

---

## 1. Къде се намира PDM Working Folder на този компютър

```
C:\Users\user\AppData\Roaming\APW\Proektant1\1\
```

Вътре структурата е:

```
APW\
└── Proektant1\          ← PDM потребителско име
    └── 1\
        └── C\
            ├── P\       ← Projects (проекти)
            │   ├── 390 Alvaro CAR lift 4C R V02\
            │   │   └── 390 Alvaro CAR lift 4C R V02\
            │   │       ├── ALL.AD_ASM
            │   │       ├── Релсов път\
            │   │       │   ├── ALL Konstrukciq.AD_ASM   ← файлът, който беше повреден
            │   │       │   ├── ALL Relsov Pyt Quatro.AD_ASM
            │   │       │   ├── Kolona.AD_ASM
            │   │       │   └── 50_45.AD_SMP
            │   │       └── ...
            │   └── ... (други проекти)
            ├── R\       ← Referenced items (реферирани елементи)
            │   └── ... (GUID папки с части)
            └── L\       ← Library items (библиотечни елементи)
```

**Тази папка НЕ е видима в Windows Explorer по подразбиране** — трябва да се включи показването на скрити файлове, или да се навигира ръчно от адресната лента.

---

## 2. Какъв е проблемът при спиране на тока

При внезапно прекъсване на тока, **NTFS Alternate Data Streams** (ADS) на файловете в PDM working folder се повреждат. Тези ADS съдържат XML метаданни, които PDM използва за синхронизация:

| ADS Stream         | Нормално съдържание (пример)                                    |
|--------------------|------------------------------------------------------------------|
| `CachedRvrVersion` | `<?xml version="1.0" encoding="utf-16"?><int>6</int>`           |
| `CachedTime`       | `<?xml version="1.0" encoding="utf-16"?><dateTime>2026-02-05T11:09:20</dateTime>` |
| `CachedVersion`    | `<?xml version="1.0" encoding="utf-16"?><int>0</int>`           |
| `OriginalLocation` | XML с пътя във vault-а                                          |

**При повреда** тези streams се запълват изцяло с нули (`00 00 00 ...`). Alibre Design опитва да ги десериализира като XML и получава грешка:

```
Root element is missing.
```

Грешката се вижда в лог файла:
```
C:\Users\user\AppData\Roaming\Alibre Design\28.1.0.28223\Alibre.log
```

---

## 3. Стъпки за диагностика и поправка

### Стъпка 1: Затвори Alibre Design

Alibre Design **трябва да е напълно затворен** преди каквито и да било поправки.

### Стъпка 2: Направи backup

```powershell
Copy-Item "C:\Users\user\AppData\Roaming\APW\Proektant1\1\C\P\<ИМЕ_НА_ПРОЕКТА>" "C:\Users\user\Desktop\APW_Backup" -Recurse -Force
```

### Стъпка 3: Сканирай за повредени ADS

Изпълни в PowerShell:

```powershell
$basePath = "C:\Users\user\AppData\Roaming\APW\Proektant1\1"
$allFiles = Get-ChildItem $basePath -Recurse -File -ErrorAction SilentlyContinue
$corruptCount = 0
foreach ($f in $allFiles) {
    $streams = Get-Item $f.FullName -Stream * -ErrorAction SilentlyContinue |
               Where-Object { $_.Stream -ne ':$DATA' }
    foreach ($s in $streams) {
        $bytes = Get-Content "$($f.FullName):$($s.Stream)" -Encoding Byte -ErrorAction SilentlyContinue
        $allZero = $true
        foreach ($b in $bytes) { if ($b -ne 0) { $allZero = $false; break } }
        if ($allZero -and $bytes.Count -gt 0) {
            $corruptCount++
            Write-Host "CORRUPT: $($f.FullName) | $($s.Stream)" -ForegroundColor Red
        }
    }
}
Write-Host "`nОбщо повредени ADS: $corruptCount"
```

### Стъпка 4: Изтрий повредените ADS

За всеки повреден файл изпълни:

```powershell
Remove-Item -Path "ПЪЛЕН_ПЪТ_НА_ФАЙЛА:CachedRvrVersion"
Remove-Item -Path "ПЪЛЕН_ПЪТ_НА_ФАЙЛА:CachedTime"
Remove-Item -Path "ПЪЛЕН_ПЪТ_НА_ФАЙЛА:CachedVersion"
```

Или автоматично за всички повредени:

```powershell
$basePath = "C:\Users\user\AppData\Roaming\APW\Proektant1\1"
Get-ChildItem $basePath -Recurse -File -ErrorAction SilentlyContinue | ForEach-Object {
    $streams = Get-Item $_.FullName -Stream * -ErrorAction SilentlyContinue |
               Where-Object { $_.Stream -ne ':$DATA' }
    foreach ($s in $streams) {
        $bytes = Get-Content "$($_.FullName):$($s.Stream)" -Encoding Byte -ErrorAction SilentlyContinue
        $allZero = $true
        foreach ($b in $bytes) { if ($b -ne 0) { $allZero = $false; break } }
        if ($allZero -and $bytes.Count -gt 0) {
            Remove-Item -Path "$($_.FullName):$($s.Stream)"
            Write-Host "FIXED: $($_.Name) | $($s.Stream)" -ForegroundColor Green
        }
    }
}
```

### Стъпка 5: Стартирай Alibre Design

Отвори Alibre Design и влез в PDM vault-а. PDM автоматично ще пресъздаде изтритите метаданни при следващата синхронизация.

---

## 4. Полезни пътища

| Какво                        | Път                                                                                   |
|------------------------------|----------------------------------------------------------------------------------------|
| PDM Working Folder           | `C:\Users\user\AppData\Roaming\APW\Proektant1\1\`                                     |
| Alibre логове                | `C:\Users\user\AppData\Roaming\Alibre Design\28.1.0.28223\Alibre.log`                 |
| Предишен лог                 | `C:\Users\user\AppData\Roaming\Alibre Design\28.1.0.28223\Alibre.1.log`               |
| Потребителски профил         | `C:\Users\user\AppData\Roaming\Alibre Design\default user\User.NET.profile_28`        |
| Recovery Files               | `C:\ProgramData\Alibre Design\28.1.0.28223\Recovery Files\default user\`              |
| Локални копия на проекти     | `C:\D\Производство\Производство 2026\`                                                |
| Alibre конфигурация          | `C:\Users\user\AppData\Local\Alibre Design\`                                          |
| Alibre .NET user settings    | `C:\Users\user\AppData\Local\Alibre,_LLC\`                                            |

---

## 5. Бързо решение за бъдещето

Ако проблемът се повтори, покажи този файл на Copilot и изпълни директно:

```powershell
# 1. Backup
Copy-Item "C:\Users\user\AppData\Roaming\APW" "C:\Users\user\Desktop\APW_Backup_$(Get-Date -Format 'yyyyMMdd')" -Recurse -Force

# 2. Автоматична поправка на всички повредени ADS
Get-ChildItem "C:\Users\user\AppData\Roaming\APW\Proektant1\1" -Recurse -File -ErrorAction SilentlyContinue | ForEach-Object {
    $streams = Get-Item $_.FullName -Stream * -ErrorAction SilentlyContinue |
               Where-Object { $_.Stream -ne ':$DATA' }
    foreach ($s in $streams) {
        $bytes = Get-Content "$($_.FullName):$($s.Stream)" -Encoding Byte -ErrorAction SilentlyContinue
        $allZero = $true
        foreach ($b in $bytes) { if ($b -ne 0) { $allZero = $false; break } }
        if ($allZero -and $bytes.Count -gt 0) {
            Remove-Item -Path "$($_.FullName):$($s.Stream)"
            Write-Host "FIXED: $($_.Name) | $($s.Stream)" -ForegroundColor Green
        }
    }
}
Write-Host "Done! Stартирай Alibre Design."
```
