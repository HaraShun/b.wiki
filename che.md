```
Write-Host "=== D:\ 直下 ===" -ForegroundColor Cyan
Get-ChildItem D:\ -Directory -ErrorAction SilentlyContinue | Select-Object Name

Write-Host "=== D:\BDIS 配下 ===" -ForegroundColor Cyan
if (Test-Path D:\BDIS) {
    Get-ChildItem D:\BDIS -Recurse -Directory -Depth 2 | Select-Object FullName
} else { Write-Host "D:\BDIS が存在しない" -ForegroundColor Red }

Write-Host "=== TEOX を含むフォルダ ===" -ForegroundColor Cyan
Get-ChildItem D:\ -Recurse -Directory -Filter "*TEOX*" -Depth 3 -ErrorAction SilentlyContinue | Select-Object FullName

Write-Host "=== D:\IICS 配下 ===" -ForegroundColor Cyan
Get-ChildItem D:\IICS -Directory -ErrorAction SilentlyContinue | Select-Object FullName

Write-Host "=== .bat の中身（ETLが実際に見に行くパス）===" -ForegroundColor Cyan
Get-ChildItem D:\IICS\batch -Filter "TEOX*" -ErrorAction SilentlyContinue | ForEach-Object {
    Write-Host ""
    Write-Host $_.FullName -ForegroundColor Yellow
    Get-Content $_.FullName
}
```