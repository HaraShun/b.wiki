```
# TEOX0-TEOX3 unit test : place dummy interface files for the ETL
#
# WHERE: D:\IICS\tmp\TEOX0   (the IICS working folder - all 4 IFs share it)
#   The batch files D:\IICS\batch\TEOX0_0*.bat scan this folder:
#     dir D:\IICS\tmp\TEOX0\**TEOX0_* /s /b /A-D | findstr /r /v "master"
#   D:\BDIS\TEOX*\OUT is the JP1/PowerShell side and does not exist on dev.
#
# This script ONLY writes 4 files. It does NOT start any ETL,
# delete anything, or connect to any database.
# Contents are Base64 of exact bytes (Shift-JIS / CRLF), so this file is pure ASCII.

$ErrorActionPreference = "Stop"
$ts  = "20260818170000"
$dir = "D:\IICS\tmp\TEOX0"

if (-not (Test-Path $dir)) {
    Write-Host ("[NG] folder not found: " + $dir) -ForegroundColor Red
    Write-Host "     Stop here and report. Do NOT create the folder." -ForegroundColor Red
    exit 1
}

$b64 = @{}
# TEOX0 : 427 bytes, md5 22619dd22cc507dcf007b8ece4830ebd
$b64["TEOX0"] = @(
    'MTAwMAkwMDAwMDAwMQmQpZCzim2URoFAkb6YWQkJCWt0YXJvCWthaXNlaS50YXJvQGV4YW1w',
    'bGUuY29tCTA1Mi0wMDAtMDAwMAlDQzAwMDAwMDEJMDAwMDEJMQkxCUEwMQkwMDAxCZBsjpaD',
    'VIN1l8yI5jEJMQkyMDIwMDQwMQkJMDEJMDAwMQkJCQkJCQkJCQkJS1RBUk8NCjIwMDAJMDAw',
    'MDAwMDIJksqP7YFAjp+YWQkJCXRqaXJvCXRzdWpvLmppcm9AZXhhbXBsZS5jb20JMDUyLTAw',
    'MC0wMDAwCUNDMDAwMDAwMQkwMDAwMQkxCTEJQTAxCTAwMDEJkGyOloNUg3WXzIjmMQkxCTIw',
    'MjAwNDAxCQkwMQkwMDAxCQkJCQkJCQkJCQlUSklSTw0KMTAwMAkwMDAwMDAwMwmPnIpPgUCO',
    'T5hZCQkJanNhYnVybwkJMDUyLTAwMC0wMDAwCUNDMDAwMDAwMQkwMDAwMQkxCTEJQTAxCTAw',
    'MDEJkGyOloNUg3WXzIjmMQkxCTIwMjAwNDAxCQkwMQkwMDAxCQkJCQkJCQkJCQkNCg=='
) -join ""

# TEOX1 : 198 bytes, md5 9e26690664679e886b002673aa446b2b
$b64["TEOX1"] = @(
    'MTAwMAlEMDAwMDAwMQmQpZCzim2URpWUCZClkLOKbZRGlZQgRU4JkKWQs4ptlEaVlAmQpZCz',
    'im2URpWURU4JMTAwMAlEMDAwMDAwMA0KMjAwMAlEMDAwMDAwMgmSyo/tlZQJksqP7ZWUIEVO',
    'CZLKj+2VlAmSyo/tlZRFTgkyMDAwCUQwMDAwMDAwDQoxMDAwCSoqKioJj5yKT5WUCY+cik+V',
    'lCBFTgmPnIpPlZQJj5yKT5WURU4JMTAwMAlEMDAwMDAwMA0K'
) -join ""

# TEOX2 : 82 bytes, md5 7888510fd62df95c858966aae59f5f5e
$b64["TEOX2"] = @(
    'UDAwMDAwMDEJMDAxMAmVlJK3CZWUkrcgRU4JlZSStwmVlJK3IEVODQpQMDAwMDAwMgkwMDIw',
    'CYnbkrcJiduStyBFTgmJ25K3CYnbkrcgRU4NCg=='
) -join ""

# TEOX3 : 336 bytes, md5 278a190b9697351e0f21e5cda616c74a
$b64["TEOX3"] = @(
    'MTAwMAkwMDAwMDAwMQlEMDAwMDAwMQlQMDAwMDAwMQkwCVBPUzAwMDAxCYN8g1eDVoOHg5Mx',
    'CTEwMC4wMAlDQzAwMDAwMDEJMDAwMDAwMDAwMQ0KMjAwMAkwMDAwMDAwMglEMDAwMDAwMglQ',
    'MDAwMDAwMgkwCVBPUzAwMDAxCYN8g1eDVoOHg5MxCTEwMC4wMAlDQzAwMDAwMDEJMDAwMDAw',
    'MDAwMQ0KMTAwMAkwMDAwMDAwMwlEMDAwMDAwMQlQMDAwMDAwMQkwCVBPUzAwMDAxCYN8g1eD',
    'VoOHg5MxCTEwMC4wMAlDQzAwMDAwMDEJMDAwMDAwMDAwMQ0KOTAwMAkwMDAwMDAwOQlEMDAw',
    'MDAwMQlQMDAwMDAwMQkwCVBPUzAwMDAxCYN8g1eDVoOHg5MxCTEwMC4wMAlDQzAwMDAwMDEJ',
    'MDAwMDAwMDAwMQ0K'
) -join ""

$expectedSize = @{ "TEOX0" = 427; "TEOX1" = 198; "TEOX2" = 82; "TEOX3" = 336 }
$expectedMd5  = @{ "TEOX0" = "22619dd22cc507dcf007b8ece4830ebd"; "TEOX1" = "9e26690664679e886b002673aa446b2b"; "TEOX2" = "7888510fd62df95c858966aae59f5f5e"; "TEOX3" = "278a190b9697351e0f21e5cda616c74a" }

foreach ($ifid in @("TEOX0", "TEOX1", "TEOX2", "TEOX3")) {
    $bytes = [Convert]::FromBase64String($b64[$ifid])
    $path  = Join-Path $dir ($ifid + "_" + $ts + ".tsv_temp")
    [System.IO.File]::WriteAllBytes($path, $bytes)
    $size = (Get-Item $path).Length
    $md5  = (Get-FileHash $path -Algorithm MD5).Hash.ToLower()
    if ($size -eq $expectedSize[$ifid] -and $md5 -eq $expectedMd5[$ifid]) {
        Write-Host ("[OK] " + $path) -ForegroundColor Green
        Write-Host ("     " + $size + " bytes, md5 " + $md5)
    } else {
        Write-Host ("[NG] " + $path + " : verification failed") -ForegroundColor Red
        Write-Host ("     size " + $size + " (expected " + $expectedSize[$ifid] + ")")
        Write-Host ("     md5  " + $md5 + " (expected " + $expectedMd5[$ifid] + ")")
    }
}

Write-Host ""
Write-Host "=== what the .bat files will now find ===" -ForegroundColor Cyan
foreach ($ifid in @("TEOX0", "TEOX1", "TEOX2", "TEOX3")) {
    Write-Host ""
    Write-Host ("pattern: " + $dir + "\**" + $ifid + "_*") -ForegroundColor Yellow
    cmd /c dir ($dir + "\**" + $ifid + "_*") /s /b /A-D 2>$null | Where-Object { $_ -notmatch "master" }
}

Write-Host ""
Write-Host "=== full listing of the working folder ===" -ForegroundColor Cyan
Get-ChildItem $dir -Recurse -File | Select-Object FullName, Length, LastWriteTime | Format-Table -AutoSize

```