```
$LASTEXITCODE
Get-ChildItem D:\Batch\log -Recurse -File | Sort-Object LastWriteTime -Descending | Select-Object -First 3 FullName, LastWriteTime

---

Get-ChildItem D:\Batch\log -Recurse -File | Sort-Object LastWriteTime -Descending | Select-Object -First 3 FullName, LastWriteTime

```