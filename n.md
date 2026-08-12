```
Get-Content D:\Batch\log\SENR7_20260812.log -Encoding Default -Tail 40

Get-Content D:\Batch\log\SENR7_20260812.log -Encoding Default | Select-String 'E00019|W00010|I00011|戻り値'
```