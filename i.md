```
$f = (Get-ChildItem D:\IICS\tmp\MAYS7\*.txt | Sort-Object LastWriteTime -Descending | Select-Object -First 1).FullName
$f

"--- BOM ---"
([System.IO.File]::ReadAllBytes($f))[0..2] | ForEach-Object { $_.ToString('X2') }

"--- 行数 ---"
$L = Get-Content $f
$L.Count

"--- 各行の列数 ---"
$i = 0
foreach ($x in $L) { "$i : " + $x.Split("`t").Count; $i++ }

"--- 1行目の先頭3項目 ---"
$L[0].Split("`t")[0..2]

"--- 2行目の先頭3項目 ---"
$L[1].Split("`t")[0..2]
```