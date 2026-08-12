```
$f = "D:\IICS\tmp\MAYS7\work\MAYS7_D.txt"
$t = [System.IO.File]::ReadAllText($f)
$t = $t -replace "SEMI_AREA`t", "SEMI_AREA`tINSP_DIV`tSUPPLY_DIV`t"
[System.IO.File]::WriteAllText($f, $t)

(Get-Content $f -First 1).Split("`t").Count
(Get-Content $f -First 1).Split("`t")[53..58]
```