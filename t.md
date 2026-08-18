```
$bak = "D:\IICS\bak_TEOX0_20260818"
New-Item -ItemType Directory -Path $bak -Force | Out-Null

Get-ChildItem "D:\IICS\tmp\TEOX0" -Filter "B24TEOX*" -File |
    ForEach-Object {
        Move-Item $_.FullName -Destination $bak
        Write-Host ("moved: " + $_.Name)
    }

Write-Host ""
Write-Host "=== after ===" -ForegroundColor Cyan
foreach ($ifid in @("TEOX0","TEOX1","TEOX2","TEOX3")) {
    Write-Host ""
    Write-Host ("pattern: D:\IICS\tmp\TEOX0\**" + $ifid + "_*") -ForegroundColor Yellow
    cmd /c dir ("D:\IICS\tmp\TEOX0\**" + $ifid + "_*") /s /b /A-D 2>$null | Where-Object { $_ -notmatch "master" }
}
```