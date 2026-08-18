hoge.ps1
```
# TEOX0〜TEOX3 単体テスト用のダミー連携ファイルを、サーバー上で生成する
#
# このスクリプトがすること : D:\BDIS\TEOX0〜3\OUT に .tsv_temp を4本作るだけ
# このスクリプトがしないこと: ETLの起動、既存ファイルの削除、DBへの接続

$ErrorActionPreference = "Stop"
$enc = [System.Text.Encoding]::GetEncoding(932)   # SJIS(CP932)
$ts  = "20260818170000"

$dirs = @{
    "TEOX0" = "D:\BDIS\TEOX0\OUT"
    "TEOX1" = "D:\BDIS\TEOX1\OUT"
    "TEOX2" = "D:\BDIS\TEOX2\OUT"
    "TEOX3" = "D:\BDIS\TEOX3\OUT"
}

$data = @{}
# ---- TEOX0 : 31列 × 3件 ----
$data["TEOX0"] = @(
    @('1000', '00000001', '是正確認　太郎', '', '', 'ktaro', 'kaisei.taro@example.com', '052-000-0000', 'CC0000001', '00001', '1', '1', 'A01', '0001', '人事サブ領域1', '1', '20200401', '', '01', '0001', '', '', '', '', '', '', '', '', '', '', 'KTARO'),
    @('2000', '00000002', '通常　次郎', '', '', 'tjiro', 'tsujo.jiro@example.com', '052-000-0000', 'CC0000001', '00001', '1', '1', 'A01', '0001', '人事サブ領域1', '1', '20200401', '', '01', '0001', '', '', '', '', '', '', '', '', '', '', 'TJIRO'),
    @('1000', '00000003', '除外　三郎', '', '', 'jsaburo', '', '052-000-0000', 'CC0000001', '00001', '1', '1', 'A01', '0001', '人事サブ領域1', '1', '20200401', '', '01', '0001', '', '', '', '', '', '', '', '', '', '', '')
)

# ---- TEOX1 : 8列 × 3件 ----
$data["TEOX1"] = @(
    @('1000', 'D0000001', '是正確認部', '是正確認部 EN', '是正確認部', '是正確認部EN', '1000', 'D0000000'),
    @('2000', 'D0000002', '通常部', '通常部 EN', '通常部', '通常部EN', '2000', 'D0000000'),
    @('1000', '****', '除外部', '除外部 EN', '除外部', '除外部EN', '1000', 'D0000000')
)

# ---- TEOX2 : 6列 × 2件 ----
$data["TEOX2"] = @(
    @('P0000001', '0010', '部長', '部長 EN', '部長', '部長 EN'),
    @('P0000002', '0020', '課長', '課長 EN', '課長', '課長 EN')
)

# ---- TEOX3 : 10列 × 4件 ----
$data["TEOX3"] = @(
    @('1000', '00000001', 'D0000001', 'P0000001', '0', 'POS00001', 'ポジション1', '100.00', 'CC0000001', '0000000001'),
    @('2000', '00000002', 'D0000002', 'P0000002', '0', 'POS00001', 'ポジション1', '100.00', 'CC0000001', '0000000001'),
    @('1000', '00000003', 'D0000001', 'P0000001', '0', 'POS00001', 'ポジション1', '100.00', 'CC0000001', '0000000001'),
    @('9000', '00000009', 'D0000001', 'P0000001', '0', 'POS00001', 'ポジション1', '100.00', 'CC0000001', '0000000001')
)

$expected = @{ "TEOX0" = 31; "TEOX1" = 8; "TEOX2" = 6; "TEOX3" = 10 }

foreach ($ifid in @("TEOX0","TEOX1","TEOX2","TEOX3")) {
    $dir = $dirs[$ifid]
    if (-not (Test-Path $dir)) {
        Write-Host "[NG] フォルダがありません: $dir" -ForegroundColor Red
        continue
    }
    $rows = $data[$ifid]
    foreach ($r in $rows) {
        if ($r.Count -ne $expected[$ifid]) {
            throw "$ifid : 列数が $($r.Count) 件です（期待 $($expected[$ifid])）"
        }
    }
    $sb = New-Object System.Text.StringBuilder
    foreach ($r in $rows) {
        [void]$sb.Append(($r -join "`t"))
        [void]$sb.Append("`r`n")          # 最終レコードにも改行を付ける
    }
    $path = Join-Path $dir "$($ifid)_$ts.tsv_temp"
    [System.IO.File]::WriteAllText($path, $sb.ToString(), $enc)
    $b = (Get-Item $path).Length
    Write-Host "[OK] $path" -ForegroundColor Green
    Write-Host "     $($expected[$ifid]) 列 x $($rows.Count) 件 / $b bytes"
}

Write-Host ""
Write-Host "=== 配置後の各 OUT フォルダ ===" -ForegroundColor Cyan
foreach ($ifid in @("TEOX0","TEOX1","TEOX2","TEOX3")) {
    Write-Host ""
    Write-Host $dirs[$ifid] -ForegroundColor Yellow
    Get-ChildItem $dirs[$ifid] -ErrorAction SilentlyContinue |
        Select-Object Name, Length, LastWriteTime | Format-Table -AutoSize
}

```
