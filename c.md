```
Get-ChildItem -Path C:\,D:\ -Filter param_Ec.prm -Recurse -ErrorAction SilentlyContinue | Select-Object FullName,Length,LastWriteTime
```

```
Get-Content "<①で出たフルパス>" -Encoding Default
```