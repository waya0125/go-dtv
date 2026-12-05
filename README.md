# go-dtv

日本のデジタル放送（ISDB-T / ISDB-S / ワンセグ）向け USB チューナー録画コマンドで共通して使う、純 Go（`CGO_ENABLED=0`・外部依存なし）の共通ライブラリです。

## パッケージ構成

| パッケージ | 役割 |
|---|---|
| `b25` | ARIB STD-B25 TS デコーダー（PAT・PMT・ECM 解析＋MULTI2 復号） |
| `bcas` | B-CAS カード APDU 制御（初期設定・ECM 処理） |
| `multi2` | ARIB STD-B25 MULTI2 暗号（CBC / OFB 復号） |
| `pcsc` | `pcscd`（pcsc-lite）UNIX ソケット直接通信（`libpcsclite`・cgo 不要） |
| `usbfs` | Linux `usbfs`（`/dev/bus/usb/BBB/DDD`）ioctl ラッパー（Bulk / Isochronous URB ストリーム、制御転送、記述子読取、ドライバー脱着） |
| `tscheck` | MPEG-TS ヘッダ統計集計（`sync_err`・`tei`・`cc_err`・PID 別パケット数） |
| `iodata` | I-O DATA SEGCLIP（GV-SC200 / GV-SC400）共通の DES-ECB 鍵導出・188B TS 復号 |

## 利用しているリポジトリ

- [reconeseg](https://github.com/waya0125/reconeseg)
- [recfriio](https://github.com/waya0125/recfriio)
- [recdyna](https://github.com/waya0125/recdyna)
- [recgvmvp](https://github.com/waya0125/recgvmvp)

## 使い方

```bash
go get github.com/waya0125/go-dtv@v0.1.0
```

## テスト

Go 1.24 以上、または Docker（`scripts/go.sh`）で全パッケージの単体テストを実行できます。

```bash
scripts/go.sh test ./...
```

## ライセンス

[LICENSE](LICENSE) を参照してください（`usbfs`・`tscheck`・`pcsc`・`iodata` は MIT、`multi2`・`bcas`・`b25` は arib25 の利用条件に従います）。
