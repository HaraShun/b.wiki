```
$latest = Get-ChildItem D:\IICS\tmp\MAYS7\*.txt | Sort-Object LastWriteTime -Descending | Select-Object -First 1
$latest.Name
$latest.Length

# BOM（先頭3バイト）
Format-Hex $latest.FullName -Count 3

# 列数（データ行）
(Get-Content $latest.FullName)[1].Split("`t").Count

# 2列目＝データ種別
(Get-Content $latest.FullName)[1].Split("`t")[1]
```