---
layout: post
title: "Shokz OpenMeet 2: 骨伝導ヘッドフォン"
description: ""
tags: 
---

業務用にマイク付きを購入した。
[3年半前に買った OpenRun]({% post_url 2023-05-17-shokz-openrun %}) 以来。

なぜかどこも売ってなかったので、公式ストアで購入した。

* OpenMeet 2 UC USB-C
* <https://jp.shokz.com/products/openmeet2-uc>
* 39,880円(税込) でブラックフライデー割引とかで36,280円。

USB-C のドングル付きを選択したが、5000円も高いことを考えると失敗だった。
別途 Bluetooth ドングルを買えば十分だった。

公式説明によると

> マルチポイントペアリングにより、最大2台のデバイスに同時にシームレスに接続でき、最大8台まで記憶できるため、手間のかからないペアリングが可能です。

最大2台のデバイスに同時にシームレスに接続するとはどういうことだろう。
試しにPCで YouTube 見ながら、スマホでも YouTube 見たらスマホ側の音が出なかった。

もう少し使ってから感想を追記する。

## Fedora で USB ドングルを使うと起きる問題

Fedora のデスクトップPCに付属の USB ドングル (Loop120) を挿して使ったら、ふたつ問題が起きた。
ドングルを使わずに Bluetooth で直接接続している laptop では起きない。
5000円もしたのに。

### 音が小さい

出力のプロファイルが「Digital Stereo (IEC958)」になっていた。
このプロファイルでは GNOME の音量がドングル本体の音量 (ALSA の PCM Playback Volume) に反映されず、
本体の音量が -23dB のままになっていた。
「Analog Stereo」に切り替えたら直った。

```
pactl set-card-profile alsa_card.usb-Shokz_Loop120_by_Shokz_<シリアル>-02 output:analog-stereo+input:mono-fallback
```

ドングルには S/PDIF がないので、この IEC958 の出力は偽物である。
alsa-lib は USB オーディオ機器すべてに IEC958 の出力を作り、除外リストに載っている機器だけを例外にしている。
Loop120 を除外リストに加える PR を出した。

* <https://github.com/alsa-project/alsa-lib/pull/545>

### ヘッドフォンの電源を入れると GNOME がシャットダウンしようとする

ドングルの HID レポートディスクリプタで、データ用のレポートに Consumer Control の Power (0x0c0030) が割り当てられている。
そのため、ヘッドフォンが接続されてドングルがレポートを送ると、カーネルが KEY_POWER と解釈し、GNOME のシャットダウンダイアログが出る。

hwdb で `KEYBOARD_KEY_c0030=reserved` と置き換えてみたが効かなかった。
同じ usage が大量に並んでいて、最初のひとつしか置き換わらないためだ。
udev ルールで power-switch タグを外し、libinput quirk で KEY_POWER を無効にすれば止められるはずだが、
面倒なので GNOME の設定で電源ボタンの動作を「何もしない」にして回避した。

Power の usage を Unassigned (0) に書き換える HID-BPF プログラムを書いて MR を出した。

* <https://gitlab.freedesktop.org/libevdev/udev-hid-bpf/-/merge_requests/268>

## Android タブレットのブラウザで動画を再生すると音がガビガビ

Bluetooth で Android 11 の [LAVIE]({% post_url 2022-03-19-lavie-t11-android-tablet %}) に接続して、Google Chrome と Brave で確認した。
YouTube アプリや Google Chrome でゲームの音などは問題ない。Firefox での動画再生も問題なし。
