```
ファイルの場所
D:\InformaticaCloud\SecureAgent\apps\Data_Integration_Server\data\userparameters\param_Ec.prm


① バックアップを取る
🔻
$p = "D:\InformaticaCloud\SecureAgent\apps\Data_Integration_Server\data\userparameters\param_Ec.prm"
Copy-Item $p "$p.bak_20260812"
🔺

② メモ帳で開く
🔻
notepad $p
🔺

③ ファイルの一番下へ移動（Ctrl+End）して、空行を1行あけて、この2行を貼る
🔻
[99_SPEEE_DEV].[90_Ec].[tf_MAYS7]
$$gl_param_DATA_TYPE=MAYS7
🔺

④ 上書き保存（Ctrl+S）して閉じる

⑤ 確認
🔻
Get-Content $p | Select-Object -Last 6

```