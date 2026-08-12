```
Copy-Item "d:\IICS\tmp\SENR7\work\testdata\SENR7_codeConversionErr.txt" "d:\IICS\tmp\SENR7\B24SENR7_20260812200500.txt_temp" -Force

& powershell.exe -ExecutionPolicy Bypass -File "D:\Batch\bin\WORKFLOW_STARTUP.ps1" SENR7 SENR7-IICS.ps1

"EXIT=$LASTEXITCODE"
```