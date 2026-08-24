```
$ErrorActionPreference = 'SilentlyContinue'
$out = 'D:\IICS\_survey_MAYS7.txt'
function W($s){ $s | Tee-Object -FilePath $out -Append }
if (Test-Path $out) { Remove-Item $out }

W "===== MAYS7 検証機調査  $(Get-Date -Format 'yyyy-MM-dd HH:mm:ss') ====="
W "host = $env:COMPUTERNAME"

W "`n----- 1. MAYS7_BOM.bat -----"
$bat = 'D:\IICS\batch\MAYS7_BOM.bat'
if (Test-Path $bat) {
  W "EXISTS: $bat"
  W (Get-Item $bat | Select-Object Length, LastWriteTime | Out-String)
  W "--- 中身 ---"
  W (Get-Content $bat -Encoding Default | Out-String)
} else { W "MISSING: $bat" }

W "`n----- 2. D:\IICS\batch の全ファイル -----"
W (Get-ChildItem 'D:\IICS\batch' -Recurse -File | Select-Object FullName, Length, LastWriteTime | Format-Table -AutoSize | Out-String -Width 200)

W "`n----- 3. dummy ファイル 5本 -----"
Get-ChildItem 'D:\IICS' -Recurse -File -Filter 'dummy_*' | ForEach-Object { W ("FOUND: " + $_.FullName + "  " + $_.Length + " bytes") }
foreach ($d in 'dummy_01_src.txt','dummy_01_tgt.txt','dummy_02_01_src.txt','dummy_02_03_src.txt','dummy_04_tgt.txt') {
  $hit = Get-ChildItem 'D:\IICS' -Recurse -File -Filter $d
  if (-not $hit) { W "MISSING: $d" }
}

W "`n----- 4. .prm ファイル 全部 -----"
Get-ChildItem 'D:\' -Recurse -File -Filter '*.prm' | ForEach-Object { W ("PRM: " + $_.FullName + "  " + $_.Length + " bytes  " + $_.LastWriteTime) }

W "`n----- 5. param_Ec.prm の全文 -----"
$prm = Get-ChildItem 'D:\' -Recurse -File -Filter 'param_Ec.prm' | Select-Object -First 1
if ($prm) {
  W ("PATH: " + $prm.FullName)
  W "--- 中身 ---"
  W (Get-Content $prm.FullName -Encoding Default | Out-String)
} else { W "MISSING: param_Ec.prm" }

W "`n----- 6. IICS 既定パラメータディレクトリ -----"
Get-ChildItem 'C:\','D:\' -Recurse -Directory -Filter 'userparameters' -Depth 8 | ForEach-Object {
  W ("DIR: " + $_.FullName)
  W (Get-ChildItem $_.FullName -File | Select-Object Name, Length, LastWriteTime | Format-Table -AutoSize | Out-String -Width 200)
}

W "`n----- 7. 出力先ディレクトリ -----"
foreach ($p in 'D:\IICS\tmp\MAYS7','D:\IICS\tmp\MAYSB','D:\IICS\tmp','D:\IICS\sample') {
  if (Test-Path $p) {
    W "EXISTS: $p"
    W (Get-ChildItem $p -File | Select-Object Name, Length, LastWriteTime | Format-Table -AutoSize | Out-String -Width 200)
  } else { W "MISSING: $p" }
}

W "`n----- 8. D:\IICS 直下の構成（2階層） -----"
W (Get-ChildItem 'D:\IICS' -Recurse -Directory -Depth 1 | Select-Object -ExpandProperty FullName | Out-String)

W "`n----- 9. D:\Batch（JP1 起動スクリプト群） -----"
if (Test-Path 'D:\Batch') {
  W (Get-ChildItem 'D:\Batch' -Recurse -File | Select-Object FullName, Length, LastWriteTime | Format-Table -AutoSize | Out-String -Width 200)
} else { W "MISSING: D:\Batch" }

W "`n----- 10. MAYS7 の個別設定ファイル -----"
foreach ($n in 'MAYS7-IICS.ps1','MAYS7-FILE.ps1','MAYS7_02-FILE.ps1','WORKFLOW_STARTUP.ps1') {
  $hit = Get-ChildItem 'D:\' -Recurse -File -Filter $n
  if ($hit) {
    foreach ($h in $hit) {
      W ("FOUND: " + $h.FullName + "  " + $h.Length + " bytes  " + $h.LastWriteTime)
      W "--- 中身 ---"
      W (Get-Content $h.FullName -Encoding Default | Out-String)
    }
  } else { W "MISSING: $n" }
}

W "`n===== 完了。$out に保存しました ====="
```