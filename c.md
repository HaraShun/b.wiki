```
$f = (Get-ChildItem D:\IICS\tmp\MAYS7\*.txt | Sort-Object LastWriteTime -Descending | Select-Object -First 1).FullName
$L = Get-Content $f
$i = 0
$L[1].Split("`t") | ForEach-Object { "{0,2} : [{1}]" -f $i, $_ ; $i++ }
```