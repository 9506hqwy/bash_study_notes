# `systemd-run` コマンド

指定したコマンドを一時的に実行する。

## 指定した秒数後に実行

### 既定の作業ディレクトリ

5 秒後にコマンドを実行する。
タイマーの精度は既定で 1 分のため `AccuracySec` を小さくする。

```sh
sudo systemd-run --on-active=5 --timer-property=AccuracySec=1s pwd
```

```text
Running timer as unit: run-p2293-i2294.timer
Will run service as unit: run-p2293-i2294.service
```

一時的なタイマーが作成される。

```sh
sudo systemctl list-timers --all run-p2293-i2294.timer
```

```text
NEXT LEFT LAST                         PASSED UNIT                  ACTIVATES
-       - Mon 2026-12-28 20:47:15 JST 5ms ago run-p2293-i2294.timer run-p2293-i2294.service

1 timers listed.
```

タイマーのログを確認する。

```sh
journalctl -u run-p2293-i2294.timer
```

```text
12月 28 20:47:10 centos10.home.local systemd[1]: Started run-p2293-i2294.timer - [systemd-run] /bin/pwd.
12月 28 20:47:15 centos10.home.local systemd[1]: run-p2293-i2294.timer: Deactivated successfully.
```

コマンドのログを確認する。ルート */* で実行される。

```sh
journalctl -u run-p2293-i2294.service
```

```text
12月 28 20:47:15 centos10.home.local systemd[1]: Started run-p2293-i2294.service - [systemd-run] /bin/pwd.
12月 28 20:47:15 centos10.home.local pwd[2300]: /
12月 28 20:47:15 centos10.home.local systemd[1]: run-p2293-i2294.service: Deactivated successfully.
```

### 既定の実行ユーザ

1 分後にコマンドを実行する。

```sh
sudo systemd-run --on-active=1m id
```

```text
Running timer as unit: run-p2432-i2433.timer
Will run service as unit: run-p2432-i2433.service
```

一時的なタイマーが作成される。

```sh
sudo systemctl list-timers --all run-p2432-i2433.timer
```

```text
NEXT                        LEFT LAST PASSED UNIT                  ACTIVATES
Mon 2026-12-28 21:04:16 JST  14s -         - run-p2432-i2433.timer run-p2432-i2433.service

1 timers listed.
```

タイマーのログを確認する。

```sh
journalctl -u run-p2432-i2433.timer
```

```text
12月 28 21:03:16 centos10.home.local systemd[1]: Started run-p2432-i2433.timer - [systemd-run] /bin/id.
12月 28 21:04:24 centos10.home.local systemd[1]: run-p2432-i2433.timer: Deactivated successfully.
```

コマンドのログを確認する。root で実行される。

```sh
journalctl -u run-p2432-i2433.service
```

```text
12月 28 21:04:24 centos10.home.local systemd[1]: Started run-p2432-i2433.service - [systemd-run] /bin/id.
12月 28 21:04:24 centos10.home.local id[2457]: uid=0(root) gid=0(root) groups=0(root) context=system_u:system_r:unconfined_service_t:s0
12月 28 21:04:24 centos10.home.local systemd[1]: run-p2432-i2433.service: Deactivated successfully.
```

## 指定した時刻に実行

### 指定した作業ディレクトリ

指定した時間に実行する。

```sh
sudo systemd-run --on-calendar="2026-12-28 22:22:00" --working-directory=/home pwd
```

```text
Running timer as unit: run-p2728-i2729.timer
Will run service as unit: run-p2728-i2729.service
```

一時的なタイマーが作成される。

```sh
sudo systemctl list-timers --all run-p2728-i2729.timer
```

```text
NEXT                        LEFT LAST PASSED UNIT                  ACTIVATES
Mon 2026-12-28 22:22:00 JST  23s -         - run-p2728-i2729.timer run-p2728-i2729.service

1 timers listed.
```

タイマーのログを確認する。

```sh
journalctl -u run-p2728-i2729.timer
```

```text
12月 28 22:21:22 centos10.home.local systemd[1]: Started run-p2728-i2729.timer - [systemd-run] /bin/pwd.
12月 28 22:22:19 centos10.home.local systemd[1]: run-p2728-i2729.timer: Deactivated successfully.
```

コマンドのログを確認する。*/home* で実行される。

```sh
journalctl -u run-p2728-i2729.service
```

```text
12月 28 22:22:19 centos10.home.local systemd[1]: Started run-p2728-i2729.service - [systemd-run] /bin/pwd.
12月 28 22:22:19 centos10.home.local pwd[2781]: /home
12月 28 22:22:19 centos10.home.local systemd[1]: run-p2728-i2729.service: Deactivated successfully.
```

### 指定したユーザ

指定した時間に実行する。

```sh
sudo systemd-run --on-calendar="2026-12-28 22:30:00" --uid=$(id -u) id
```

```text
Running timer as unit: run-p2851-i2852.timer
Will run service as unit: run-p2851-i2852.service
```

一時的なタイマーが作成される。

```sh
sudo systemctl list-timers --all run-p2851-i2852.timer
```

```text
NEXT                            LEFT LAST PASSED UNIT                  ACTIVATES
Mon 2026-12-28 22:30:00 JST 1min 30s -         - run-p2851-i2852.timer run-p2851-i2852.service

1 timers listed.
```

タイマーのログを確認する。

```sh
journalctl -u run-p2851-i2852.timer
```

```text
12月 28 22:28:03 centos10.home.local systemd[1]: Started run-p2851-i2852.timer - [systemd-run] /bin/id.
12月 28 22:30:14 centos10.home.local systemd[1]: run-p2851-i2852.timer: Deactivated successfully.
```

コマンドのログを確認する。指定したユーザで実行される。

```sh
journalctl -u run-p2851-i2852.service
```

```text
12月 28 22:30:14 centos10.home.local systemd[1]: Started run-p2851-i2852.service - [systemd-run] /bin/id.
12月 28 22:30:14 centos10.home.local id[2897]: uid=1000(centos10) gid=1000(centos10) groups=1000(centos10),10(wheel) context=system_u:system_r:unconfined_service_t:s0
12月 28 22:30:14 centos10.home.local systemd[1]: run-p2851-i2852.service: Deactivated successfully.
```

## 同期実行

### 完了を待機

コマンドをバックグラウンドで実行して完了を待つ。カレントディレクトリを指定する。

```sh
sudo systemd-run --same-dir --wait pwd
```

```text
Running as unit: run-p3059-i3060.service; invocation ID: fad78ddedfa14392a0faf265a803e3f9
Finished with result: success
Main processes terminated with: code=exited, status=0/SUCCESS
Service runtime: 10ms
CPU time consumed: 3ms
Memory peak: 1.2M (swap: 0B)
```

コマンドのログを確認する。

```sh
journalctl -u run-p3059-i3060.service
```

```text
12月 28 22:41:21 centos10.home.local systemd[1]: Started run-p3059-i3060.service - [systemd-run] /bin/pwd.
12月 28 22:41:21 centos10.home.local pwd[3060]: /home/centos10
12月 28 22:41:21 centos10.home.local systemd[1]: run-p3059-i3060.service: Deactivated successfully.
```

### パイプ

標準入出力を接続してコマンドを実行する。

```sh
echo Hello, World! | sudo systemd-run --pipe cat
```

```text
Running as unit: run-p3078-i3079.service
Hello, World!
```

コマンドのログを確認する。標準出力は出力されていない。

```sh
journalctl -u run-p3078-i3079.service
```

```text
12月 28 22:43:45 centos10.home.local systemd[1]: Started run-p3078-i3079.service - [systemd-run] /bin/cat.
12月 28 22:43:45 centos10.home.local systemd[1]: run-p3078-i3079.service: Deactivated successfully.
```

### 疑似端末

疑似端末を接続してコマンドを実行する。

```sh
sudo systemd-run --pty id
```

```text
Running as unit: run-p3102-i3103.service
Press ^] three times within 1s to disconnect TTY.
uid=0(root) gid=0(root) groups=0(root) context=system_u:system_r:unconfined_service_t:s0
```

コマンドのログを確認する。標準出力は出力されていない。

```sh
journalctl -u run-p3102-i3103.service
```

```text
12月 28 22:46:07 centos10.home.local systemd[1]: Started run-p3102-i3103.service - [systemd-run] /bin/id.
12月 28 22:46:07 centos10.home.local systemd[1]: run-p3102-i3103.service: Deactivated successfully.
```

### シェル

対話シェルを起動する。ユーザは root になる。
`--pty --same-dir --wait --collect --service-type=exec $SHELL` と同じ。

```sh
sudo systemd-run --shell
```

```text
Running as unit: run-p3193-i3194.service; invocation ID: 19967807ecfc4e588c2ebdfe9c5ed61d
Press ^] three times within 1s to disconnect TTY.
```

シェルを抜ける。

```sh
exit
```

```text
exit
Finished with result: success
Main processes terminated with: code=exited, status=0/SUCCESS
Service runtime: 1min 11.414s
CPU time consumed: 30ms
Memory peak: 3M (swap: 0B)
```

コマンドのログを確認する。

```sh
journalctl -u run-p3193-i3194.service
```

```text
12月 28 23:00:12 centos10.home.local systemd[1]: Starting run-p3193-i3194.service - [systemd-run] /bin/bash...
12月 28 23:00:12 centos10.home.local systemd[1]: Started run-p3193-i3194.service - [systemd-run] /bin/bash.
12月 28 23:00:34 centos10.home.local systemd[1]: run-p3193-i3194.service: Deactivated successfully.
```

### フォアグラウンド実行

`systemd-run` を親プロセスに実行環境を引き継いで実行する。

```sh
sudo systemd-run --scope pwd
```

```text
Running as unit: run-p3454-i3455.scope; invocation ID: 3cc0e072235f4888be1661bed9114477
/home/centos10
```

コマンドのログを確認する。

```sh
journalctl -u run-p3454-i3455.scope
```

```text
12月 29 00:33:28 centos10.home.local systemd[1]: Started run-p3454-i3455.scope - [systemd-run] /bin/pwd.
12月 29 00:33:28 centos10.home.local systemd[1]: run-p3454-i3455.scope: Deactivated successfully.
```

## エラー

コマンドを失敗させる。

```sh
sudo systemd-run --pipe false
```

```text
Running as unit: run-p3560-i3561.service
```

コマンドが失敗した場合はサービスが残る。

```sh
systemctl list-unit-files --all run-p3560-i3561.service
```

```text
UNIT FILE               STATE     PRESET
run-p3560-i3561.service transient -

1 unit files listed.
```

残ったサービスを削除する。

```sh
sudo systemctl reset-failed run-p3560-i3561.service
systemctl list-unit-files --all run-p3560-i3561.service
```

```text
UNIT FILE STATE PRESET

0 unit files listed.
```

失敗してもサービスを残さないために `--collect` オプションを使用する。

## 参考

- [systemd-run](https://www.freedesktop.org/software/systemd/man/latest/systemd-run.html)
