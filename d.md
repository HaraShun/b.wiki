```
$old = "D:\IICS\tmp\MAYS7\master\B24MAYS7_20240228142651.txt"
$o = Get-Content $old
"旧ファイルの行数: " + $o.Count
$i=0; foreach ($x in $o) { "$i : " + $x.Split("`t").Count; $i++ }
"--- 旧ファイル2行目の先頭8項目 ---"
$i=0; $o[1].Split("`t")[0..7] | ForEach-Object { "{0,2} : [{1}]" -f $i,$_ ; $i++ }
```