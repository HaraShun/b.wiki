```
dir d:\IICS\tmp\SENR7\*_temp


Remove-Item d:\IICS\tmp\SENR7\*_temp -Force

---


Copy-Item "d:\IICS\tmp\SENR7\work\testdata\SENR7_codeConversionErr.txt" "d:\IICS\tmp\SENR7\B24SENR7_20260812190000.txt_temp" -Force
dir d:\IICS\tmp\SENR7\*_temp


1件だけ表示されればOKです。

---

& powershell.exe -ExecutionPolicy Bypass -File "D:\Batch\bin\WORKFLOW_STARTUP.ps1" SENR7 SENR7-IICS.ps1
$LASTEXITCODE

---

Get-ChildItem D:\Batch\log -Recurse -File | Sort-Object LastWriteTime -Descending | Select-Object -First 3 FullName, LastWriteTime

```