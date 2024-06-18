# はじめに

こちらのWikiにRyzen5-3550H搭載のベアボーン、ASUS PB50-BBR014を用いてハードウェアアクセラレーションの効いた録画サーバを構築した際のもろもろを記録します。

## 利用ハードウェア他

* [ASUS MiniPC PB50-BBR014](https://www.asus.com/jp/Mini-PCs/Mini-PC-PB50/) (Ryzen5-3500H)
  * ベアボーンなので別途DDR4-2400 16GB, M.2 SSD 500GBを追加
  * OSは[Ubuntu 20.04LTS](https://wiki.ubuntu.com/FocalFossa/ReleaseNotes)を利用
* [PLEX PX-W3U4](http://www.plex-net.co.jp/product/px-w3u4/)
* [ICカードリーダSCM SCR3310/v2.0](https://www.amazon.co.jp/gp/product/B0085H4YZC)

# 最適なエンコード方法を探して

[Mirakurun](https://github.com/Chinachu/Mirakurun)、[EPGStation](https://github.com/l3tnun/EPGStation)と、上記のようなハードウェアセットを用いてUbuntuベースの録画サーバを構築するための情報は昨今かなり充実しており、ググれば比較的誰でも容易に安定した録画サーバを構築できる状況となっています(今回もEPGStationがdockerベースで動くようになるところまでは数時間で終わりました)。ただし今回はそうやってただ構築しただけだと面白くないので、

* どうせなら、もはやH.264ではなくH.265/HEVCベースの録画サーバとしてみたい
* やるからにはRyzen内蔵GPUによるハードウェアアクセラレーションも利用したい

という辺りを目標としました。

さてそうなると、まずはじめに詰めておきたいのがTSをH.265/HEVC mp4にエンコードする際のffmpegのオプションです。使ったことのある方はお分かりのように、ffmpegは非常に多機能(多機能すぎるとも言う)な反面、オプションの種類や指定方法が複雑怪奇な状態となっており、自身の目的を達成するための最適なオプションを見つけるのが非常に難しい状況となっています。一つ一つ読み解きつつ解析していくのも楽しそうでちょっと魅力的ではあったんですが、今回はタイムリミットが決まっていることもあり(1月クールが終わる3月末までには今の録画環境をリプレイス出来るような完成度に持って行きたい)、インターネット上に蓄積されている先人達の知恵を最大限活用させていただくことにしました。

## なぜハードウェアエンコーダか

ところで、最初からハードウェアエンコーダが使いたいとは思っていたものの、やはり実際に比較もせずに決めてしまうのはアレだ、ということで、libx265を用いたソフトウェアエンコードとhevc_vaapiを用いたハードウェアエンコードの比較試験は一番最初に行いました。結果としての印象は、

* 出力される絵のクオリティ、また圧縮率とも、ソフトウェアエンコーダであるlibx265の方がかなり上
  * 実写系の動画で同程度の品質に見えるよう調整すると、hevc_vaapiの方が倍くらいファイルサイズが大きくなりました。
* ただしエンコード時間は3～4倍程度の差がある
  * hevc_vaapiが1.2～1.7倍速くらいでエンコード出来るのに対し、libx265は`-crf 23 -preset veryfast`指定で0.5倍速くらいになりました。

またこれが実はハードウェアエンコーダで行きたいと決めた最大の理由だったりしますが、当たり前ですがソフトウェアエンコーダであるlibx265の場合、エンコード中はCPUは全開で動作するため、PCのファンも全開となります。PB50は低負荷時は非常に静かなMiniPCなのですが、負荷がかかるとノートPCでウィルススキャンが走った時のような勢いでファンが回り、さすがにちょっと気になるため、今回はハードウェアエンコードで行こう、と決めました。(しかし、ハードウェアエンコードでもGPUは全開で回っているはずなんですがファンは静かなままです。これちょっと不思議。単にファン制御が正しく追いついていないだけだったり？)

なお、上記実験時には同時にハードウェアエンコードなH.264も試してみましたが、同ビットレートだと画質最悪、同程度の画質とするとビットレートは倍くらい必要、エンコード時間もvaapi利用の場合むしろHEVCより長い(これはちょっと不思議。最適化度合いの違い？)、と、今回の場合は全くそちらを選択する理由が見当たらない結果となりました。世代の違いを感じる。

## エンコーディングスクリプト

で、最初から結論ですが、H.265/HEVCにエンコードするためのスクリプトは下記のようになりました。

```sh:enc_hevc.sh
#!/bin/bash

set -ex

# 音声多重放送時のみ主音声をエンコード
if [ ${AUDIOCOMPONENTTYPE} -eq 2 ]; then
    DUAL_MONO_MODE="-dual_mono_mode main"
else
    DUAL_MONO_MODE=""
fi

# AMD用hevc_vaapi encoder制約回避
WIDTH=$(${FFPROBE} -v quiet -show_entries stream=width -of default=noprint_wrappers=1 -select_streams v "${INPUT}" | head -1 | sed -r 's/width=([0-9]+)/\1/')
if [ ${WIDTH} -eq 1440 ]; then
    CROP_RIGHT=":crop_right=32"
else
    CROP_RIGHT=""
fi

# mktemp
TMPFILE=$(mktemp --suffix=.mp4)

# encode
${FFMPEG} ${DUAL_MONO_MODE} -y -init_hw_device vaapi=hw -hwaccel_device /dev/dri/renderD128 -filter_hw_device hw -f mpegts -i "${INPUT}" -vf "format=nv12,hwupload,deinterlace_vaapi" -c:v hevc_vaapi -rc_mode 1 -qp 27 -bsf:v "hevc_metadata=crop_bottom=8${CROP_RIGHT}" -c:a aac -b:a 192k -f mp4 ${TMPFILE}

# set chapters
SCRIPT_DIR=$(cd $(dirname $0); pwd)
${SCRIPT_DIR}/set_chapters.pl ${TMPFILE} "${OUTPUT}"

# remove tmpfile
rm ${TMPFILE}
```

細々と処理していますが(おそらく今後さらにチューニングしないといけない部分もありそう)、とりあえず順番に上記指定に至った道程を記録します。

## ffmpegのオプション

まずちょっと順番前後しますが、ffmpegのオプションから見てみます。

```sh
# encode
${FFMPEG} ${DUAL_MONO_MODE} -y -init_hw_device vaapi=hw -hwaccel_device /dev/dri/renderD128 \
-filter_hw_device hw -f mpegts -i "${INPUT}" -vf "format=nv12,hwupload,deinterlace_vaapi" \
-c:v hevc_vaapi -rc_mode 1 -qp 27 -bsf:v "hevc_metadata=crop_bottom=8${CROP_RIGHT}" \
-c:a aac -b:a 192k -f mp4 ${TMPFILE}
```

Ryzenの内蔵GPUで利用可能なハードウェアアクセラレーション方式はIntel発祥のvaapiとなりますので([こちら](https://trac.ffmpeg.org/wiki/Hardware/VAAPI)や[こちら](https://wiki.archlinux.org/index.php/FFmpeg)のページなどが参考になりました)、そちらの利用を前提とした上で上記オプションのポイントを箇条書きで書くと、

1. (巷の例では必ずと言って良いほど指定されている)ハードウェアデコードは用いず、入力ストリームをソフトウェアでデコード後`hwupload`フィルタを用いてハードウェアサーフェスへ画像を転送している
   * ハードウェアデコードとソフトウェアデコードを比較してみたところ、圧倒的にソフトウェアデコードの方が出力される絵のクオリティが高かったのでハードウェアデコードは行わないことにしました。
   * また巷のvaapiを用いたIntelベースチップでの(QSVでの)例では`-filter-hw-device hw`を指定せずとも動いているものばかりでしたが、AMD GPUの場合特有なのかこちらの環境では上記のように明示的にフィルターデバイスを指定してあげないと`hwupload`フィルタが動作しませんでした。同様にハードウェアサーフェスへ転送前のformatも巷の例では`hevc_vaapi`の場合`p010`としているものが多かったですが、Ryzenの場合は`h264_vaapi`の例に出てくる`nv12`の方を指定しないと動きませんでした。
2. Deinterlace処理はハードウェアで、Scaling(画像の拡大縮小)は行わない
3. `-rc_mode 1`でCQP(Constant Quality)モードを指定し、`-qp 27`で品質とビットレートのバランスを指定している(大きいほど画質悪化・ファイルサイズ小)
   * ちなみに`-rc_mode 2`のCBR(Constant Bitrate)モードを使うと、エンコードは出来るものの上手く再生できないムービーとなりました。
   * ソフトウェアエンコーダであるlibx265やlibx264で利用可能な多くのオプションのほとんどはハードウェアエンコーダである`hevc_vaapi`では効果がないらしく、指定しても全く出力結果に変化がないオプションがほとんどでした。[公式マニュアル](https://ffmpeg.org/ffmpeg-all.html#VAAPI-encoders)にあるとおり、`-g`(GOP size)オプションなどは数少ない例外で、例えば`-g 300`などと指定することで2%ほど出力されるサイズを小さくすることも可能でしたが、そこまで大きな効果が認められなかったので今回はオプションをできる限り単純化しておくことを優先して付与していません。
4. ビットストリームフィルタで出力画像の右端・下端をcropしている
   * こちらが最後に悩んだ点ですが、hevc_vaapiでエンコードするとエンコード後のムービーのdimentionがおかしくなる(1920x1080→1920x1088とか、1440x1080→1472x1088とか)、という問題がありました。こちらいかにもalignmentの問題っぽいなぁ…と思いいろいろググったところ、[こちらのページ](https://gitlab.freedesktop.org/mesa/mesa/-/issues/2351#note_398505)がヒット。このコメントの方が書いてくれているようにbugっぽいですね。
   * 上記スクリプトの冒頭で「AMD用hevc_vaapi encoder制約回避」と書いている部分は、ムービーの横幅を得てcrop量を計算する処理です。
5. 音声はcopyでも良かったが、一旦デコードしないとエラーになることがあったため再エンコードしている

また最初に行っている音声多重放送時の処理は公式サイトでのissueのやりとりで提案されていたworkaroundをそのまま利用させていただいています。

## やっぱりソフトウェアエンコーダへ(2021/02/21)

上記設定のハードウェアエンコーダで1週間ほどいろいろエンコードしてみましたが、ファイルサイズと画質のバランスはそこそこ良いものの、再生に利用しているChromecast with Google TV(CPUはAmLogic S905Dというクアッドコアの石らしい)上のKodiだと、ときどきframe落ちしていることが気になりました(チルト／パンするシーンやスタッフロールなど一定速度で動く場面で分かりやすい)。Kodi側の設定をいろいろ切り替えてみても完全には直せなかったのですが、試しにソフトウェアエンコーダである`libx265`でエンコードしたもので比較してみると、こちらの方がかなりframe落ちしづらいことが判明。予想ですが、`hevc_vaapi`で使える唯一のモード、CQPですと時にビットレートが非常に大きくなってしまうことがあるところ、`libx265`では利用できるCRFモードならばピークが抑えられるため安定して再生出来る、といったことが理由でしょうか。

そんなわけで、エンコード用スクリプトは下記のように修正してみました。ハードウェアエンコーダ固有の制約への対応がないことや`preset`が使えるのでコマンドラインはかなりシンプル。Ryzen5-3550Hですと、ソフトウェアエンコーダでも1.2倍速くらいでH.265/HEVCエンコード可能です。ファンがうるさい問題はまた別途解決策を考えよう。なお、デインターレースのみハードウェアで行う方法も試してみましたが、品質には大差なくエンコード時間はむしろ延びてしまったので止めました。

```sh:enc_hevc.sh
#!/bin/bash

set -ex

# 音声多重放送時のみ主音声をエンコード
if [ ${AUDIOCOMPONENTTYPE} -eq 2 ]; then
    DUAL_MONO_MODE="-dual_mono_mode main"
else
    DUAL_MONO_MODE=""
fi

# mktemp
TMPFILE=$(mktemp --suffix=.mp4)

# encode
${FFMPEG} ${DUAL_MONO_MODE} -y -f mpegts -i "${INPUT}" -vf "yadif=0:-1:1" -c:v libx265 -crf 24 -preset veryfast -c:a aac -b:a 192k -f mp4 ${TMPFILE}

# set chapters
SCRIPT_DIR=$(cd $(dirname $0); pwd)
${SCRIPT_DIR}/set_chapters.pl ${TMPFILE} "${OUTPUT}"

# remove tmpfile
rm ${TMPFILE}
```

## エンコード用スクリプト微修正(2021/03/13)

自宅の録画サーバはフルスピードでソフトウェアエンコードすると結構ファンがうるさいので、エンコード時にはCPUの最大クロックを制約してファンが全開で回らないようにしました。下記のようなsh scriptをdocker host側に用意し、あらかじめ公開鍵を置いてsshで叩けるようにしています。

```sh:slowdown_cpufreq.sh
#!/bin/bash
for n in $(/usr/bin/seq 0 7); do
    /usr/bin/cpufreq-set -c ${n} --min 1.4GHz --max 1.7GHz
#    /usr/bin/cpufreq-set -c ${n} --min 1.4GHz --max 2.1GHz
done
```
```sh:recovery_cpufreq.sh
#!/bin/bash
for n in $(/usr/bin/seq 0 7); do
    /usr/bin/cpufreq-set -c ${n} --min 1.4GHz --max 2.1GHz
done
```

EPGStationは録画済み番組ファイルの場所やファイル名を絶対PATHで覚えているのに、エンコード後ファイル移動のための手段が見当たらなかったため、エンコード時に指定されたINPUTがもしすでにH.265/HEVCでエンコードされたファイルだったら単に`cp`する、という分岐を設けてみました。また本家のエンコード用スクリプトで行っているINTシグナルによる中断処理についても対応してみました。上記もろもろを追加した現時点のエンコード用スクリプトは以下の通りです。

```sh:enc_hevc.sh
#!/bin/bash

set -ex

# be cancellable
exit_by_sigint() {
    # kill children
    kill -INT -$$
    # clean up tmpfile
    if [ -n "${TMPFILE}" -a -f "${TMPFILE}" ]; then
        rm -f ${TMPFILE}
    fi
    exit 1
}
trap exit_by_sigint INT

# HEVCにencode済みだった場合は単にcopyする(失敗したら通常処理)
CODEC=$(${FFPROBE} -v quiet -show_entries stream=codec_name -of default=noprint_wrappers=1 -select_streams v "${INPUT}" | head -1 | sed -r 's/codec_name=(.+)$/\1/')
if [ "${CODEC}" = "hevc" ]; then
    OUTPUT_DIR=$(dirname "${OUTPUT}")
    mkdir -p "${OUTPUT_DIR}" && cp -f "${INPUT}" "${OUTPUT}" && exit 0
fi

# 音声多重放送時のみ主音声をエンコード
if [ ${AUDIOCOMPONENTTYPE} -eq 2 ]; then
    DUAL_MONO_MODE="-dual_mono_mode main"
else
    DUAL_MONO_MODE=""
fi

# AMD用hevc_vaapi encoder制約回避
#WIDTH=$(${FFPROBE} -v quiet -show_entries stream=width -of default=noprint_wrappers=1 -select_streams v "${INPUT}" | head -1 | sed -r 's/width=([0-9]+)/\1/')
#if [ ${WIDTH} -eq 1440 ]; then
#    CROP_RIGHT=":crop_right=32"
#else
#    CROP_RIGHT=""
#fi

# mktemp
TMPFILE=$(mktemp --suffix=.mp4)

# slow down CPU freq.
ssh -o StrictHostKeyChecking=accept-new ${DOCKER_HOST} /root/bin/slowdown_cpufreq.sh

# encode
# hardware encoding
#nice -n 19 ${FFMPEG} ${DUAL_MONO_MODE} -y -init_hw_device vaapi=hw -hwaccel_device /dev/dri/renderD128 -filter_hw_device hw -f mpegts -i "${INPUT}" -vf "format=nv12,hwupload,deinterlace_vaapi" -c:v hevc_vaapi -rc_mode 1 -qp 27 -bsf:v "hevc_metadata=crop_bottom=8${CROP_RIGHT}" -c:a aac -b:a 192k -f mp4 ${TMPFILE}
# software encoding
nice -n 19 ${FFMPEG} ${DUAL_MONO_MODE} -y -i "${INPUT}" -vf "yadif=0:-1:1" -pix_fmt yuv420p10le -c:v libx265 -crf 24 -c:a aac -b:a 192k -sn -dn -ignore_unknown -f mp4 ${TMPFILE}

# recovery CPU freq.
ssh -o StrictHostKeyChecking=accept-new ${DOCKER_HOST} /root/bin/recovery_cpufreq.sh

# set chapters
SCRIPT_DIR=$(cd $(dirname $0); pwd)
${SCRIPT_DIR}/set_chapters.pl ${TMPFILE} "${OUTPUT}"

# remove tmpfile
rm -f ${TMPFILE}
```

## 音質向上(2021/03/23)

ffmpegで音声をAACにてエンコードする場合、組み込みの`aac`エンコーダはお手軽ですが最高品質は`libfdk_aac`エンコーダらしい、と[公式ドキュメントに書いてあった](https://trac.ffmpeg.org/wiki/Encode/AAC)ので、docker imageから作り直してlibfdk_aacを利用する形に切り替えました。詳細は省略しますがベースとしているdocker imageが`l3tnun/epgstation:master-debian`の場合、

1. libfdk_aacはnon-freeパッケージなので以下のようにsed等でnon-freeもインストール可能にする
2. DEV package側に`libfdk-aac-dev`を追加
3. installされるpackageに`libfdk-aac1`を追加
4. ffmpegのconfigure時に`--enable-libfdk-aac`を追加
5. ffmpegのaudio codec指定を`-c:a libfdk_aac -vbr 5`に変更

```
(Dockerfile抜粋)
ENV DEV="make gcc git g++ automake curl wget autoconf build-essential libass-dev libfreetype6-dev libsdl1.2-dev libtheora-dev libtool libva-dev libvdpau-dev libvorbis-dev libxcb1-dev libxcb-shm0-dev libxcb-xfixes0-dev pkg-config texinfo zlib1g-dev libfdk-aac-dev"
ENV FFMPEG_VERSION=4.2.4

RUN sed -i.orig -r 's/^(deb.*main)$/\1 non-free contrib/g' /etc/apt/sources.list && \
    apt-get update && \
    apt-get -y install $DEV && \
    apt-get -y install yasm libx264-dev libmp3lame-dev libopus-dev libvpx-dev && \
    apt-get -y install libx265-dev libnuma-dev libfdk-aac1 && \
    apt-get -y install libasound2 libass9 libvdpau1 libva-x11-2 libva-drm2 libxcb-shm0 libxcb-xfixes0 libxcb-shape0 libvorbisenc2 libtheora0 && \
    apt-get -y install vainfo less ssh vim-tiny && \
```

でいけました。組み込みaacエンコーダでは192KbpsのCBRでエンコードしていましたが、libfdk_aacの場合は`-vbr 5`とVBRの最高品質でエンコードしてみています。これでもffprobeで見る限り平均ビットレートは160～180Kbpsくらいでむしろサイズは小さくなる傾向。

## 結局H.264に…(2021/04/08)

上記のような設定でそれなりに幸せに生活していたんですが、ある日ふと「無条件にdeinterlaceして59.94p→29.97p変換している、ということは2-3プルダウンされているような映画・アニメコンテンツだと結構重複フレーム生じているのでは？もしかするとそういったコンテンツは24p(23.98p)にした方が良い？」と思い、いろいろ実験してみました。

ffmpegを使ったインターレース解除方法や24p化についてはググればいくらでも記事が出てきます。deinterlaceフィルタもこれまで特にこだわりなく一番メジャーそうな`yadif`を使ってきましたが、ffmpegにはそれ以外にも`bwdif`や`w3fdif`など、いろいろなfilterが存在します。良い機会なのでそれらも一通り試してみました。

細かい話はTwitterの方でつぶやいてしまったので省略するとして(＜をい)、簡単にコメントをまとめてみると、

* 結局、deinterlaceフィルタで一番好みの絵だったのは`yadif`だった。確かにこちら櫛状になった映像の隙間の補完能力は高くなく、特に水平に近い線では途切れ途切れになったりすることも多いのですが、ある程度角度のある線では気にならない、余計な処理をしていないからか絵がすっきりしており、時間軸方向にも安定している、といった特徴が見えて、総合的には一番気に入りました。
  * `bwdif`は水平線の途切れといった症状は見られなかったものの、補完ミスで水平線が出たり消えたりすることがあること、画面全体が鈍る(解像度も色も)ことが気になりました。また`w3fdif`の方は使っているffmpegのversionだと好みのoptionが選べなかったのでNG。
* `decimate`や`pullup`など、ffmpegではおなじみの24p化filterを用いて24pソースと思われる映像を24p化してみたのですが、なぜかTVで見たときのスムーズさはほとんど変わらない(良くなるところと悪くなるところが双方あった)、ファイルサイズも全然変わらないと、少なくともこちらで試した限りでは全くメリットありませんでした。ffprobe等で調べてみる限りちゃんとフレームレートは変わっていたんですけどね…
  * 30pにdeinterlaceした動画と24pに変換した動画で見た目のスムーズさが変わらない原因についてひとつ思いついたのは、ウチのTVが搭載している「リアルシネマ」機能です。こちら、テレシネ変換された映像を検知すると自動的にフレームレートを調整してスムーズに見られるようにしてくれる、という機能で、おそらく59.94pで2-3プルダウンされた動画もそれを変換した29.97pの重複フレームあり動画もうまく検知して調整してくれていたのではないかと思われます。

ちなみに↑上記実験をしている中で、「ソース動画が2-3プルダウンされているかどうかを確認して自動的に24pに変換することは出来ないか？」と思い、ffmpegの`idet`フィルタを使ってエンコードスクリプトで下記のような判定ロジックを書きました。

```sh
# 24pかどうか判断
CHECK_FRAMES=18000
REPEATED=$(${FFMPEG} -hide_banner -nostats -y -i "${INPUT}" -frames:v ${CHECK_FRAMES} -vf idet -an -f null - 2>&1 | grep "Repeated Fields")
R_NEITHER=$(echo "${REPEATED}" | sed -r 's/^.*Neither:\s*([0-9]+)\s.*$/\1/')
R_TOP=$(echo "${REPEATED}" | sed -r 's/^.*Top:\s*([0-9]+)\s.*$/\1/')
R_BOTTOM=$(echo "${REPEATED}" | sed -r 's/^.*Bottom:\s*([0-9]+).*$/\1/')
THRESHOLDS=$(((${R_NEITHER} + ${R_TOP} + ${R_BOTTOM}) * 8 / 100)) # 8% of CHECKED_FRAMES
if [ ${R_TOP} -gt ${THRESHOLDS} -a ${R_BOTTOM} -gt ${THRESHOLDS} ]; then
    # the source might be 24p.
    BEFORE_VF="dejudder,fps=30000/1001,fieldmatch,"
    AFTER_VF=",decimate,fps=24000/1001"
else
    BEFORE_VF=""
    AFTER_VF=""
fi
```

idetフィルタで動画の冒頭18,000フレーム分を調べ、重複するTop/Bottomフィールドが一定数以上あれば2-3プルダウンされている、と判断するものです。完全に2-3プルダウンされている場合はTop/Bottom重複フィールドはそれぞれ10%となりますが、idetフィルタの検知能力の限界や実際には完全に2-3プルダウンされているわけではないことを踏まえて閾値を8%にしています。

閑話休題。24p化は上記の通りいろいろやってみたものの、結論としては当初の「何も考えずに`yadif`でdeinterlaceした29.97p」が一番綺麗、ということになってしまいました。うーん、と考えている時にふと、これまでH.265なmp4にする以上プログレッシブ化は必須と思い込んでいましたが、もしかしてインターレースのままでトランスコードする方が良いのでは？という点に気がつきました。

思い立ったら実験です。適当なインターレースな映像素材を用意し、試しにH.265でdeinterlaceしないでエンコードしてみました。しかしこの試みは失敗。出来た動画は常にゴーストや櫛状のノイズが載った見るに堪えないものでした。

もしかするとインターレースを保持したままのエンコードのやり方がうまくなかったのかも、と、まずはこれまたググればたくさんノウハウの出てくるインターレースを保持したままエンコード可能なH.264で試してみることにしました。最初はうまくいかなかったものの、ちゃんと調べていろいろ試してみた最終的にはインターレースなH.264.mp4動画を作ることに成功。なるほど、インターレースを保持しプログレッシブ化をTVに任せるようにすると、確かに一番安定した絵になる気がします。またインターレースなので60iの実写コンテンツもスムーズです。

次、H.264でうまくいったやり方でH.265でも試してみました。ffmpeg的には(「experimentalだ」というような警告は出ますが)問題無くエンコードできたように見え、お、これはいけるか？と思って再生に使っているAndroid KODIで見てみると、うーんやっぱりインターレースとしては表示出来ません。いろいろググってみたところ、H.265にインターレース対応の規格はあるものの、2021/04現在対応しているプレーヤーはほぼ存在しないに等しい、ということが分かりました。残念！

さて、ここで難しい決断を迫られました。deinterlaceフィルタは実用に足る品質を持っているとはいえ、やはりある程度は元動画の情報を捨て、画質を落とすものです。インターレースのまま保存できればそれがベストですが、現在のところはH.264でしかインターレースを保持したまま再エンコードは出来ません。困った。

ここで改めてH.265とH.264のエンコード品質をちょっと突っ込んで比較してみました。これも印象を軽くまとめると、

* libx265でdeinterlaceした上で`-crf 24 -preset medium`でエンコードされた動画と同じくらいの見た目の品質を目指すと、libx264＋インターレース保持だと`-crf 21 -preset slower`くらい必要
* そうするとファイルサイズは倍以上変わる(H.265だと元動画の14%くらい、H.264だと38%くらい)
* エンコード時間はlibx264の`-preset slower`でlibx265の上記設定と同じくらい、`veryslow`にするとH.264でも0.1倍速くらいになってしまいH.265より倍以上遅い
  * 上記エンコード速度はファンが回らないよう1.7GHzに律速された自宅のRyzen5 MiniPCでの時間です。

てな感じ。すごく悩みましたが、結局のところインターレース保持出来るメリットは大きいはず、と考え、H.264に戻ることにしました。結局ハードエンコもH.265も諦めることになってしまったなぁ。ちと残念。

## Streaming用にハードエンコ復活(2022/08/15)

これまで、基本encodeされたmp4ファイルを直接見る(Play)、というスタイルだったのでEPGStationのconfig.yml中のStreaming側の設定はいい加減な状態で放置していたんですが、PCやiPadのブラウザで直接見るときなどはインターレースなmp4のままだと微妙にツライ、というわけで、今さらながらStreaming用の設定を見直してみました。

改めて設定するStreaming用設定は以前よりも目的がはっきりして、

* PCやiPadなどプログレッシブ環境での視聴用に特化→過去の試行からdeinterlaceにはyadifを利用
* オンデマンドに再生してもおうちサーバのファンがうるさくならないよう、ハードウェアエンコーダ(h246_vaapi)利用

というような方針で行くことに。output formatはWindows/Android環境用のmp4とiOS環境用のHLSの2種類を用意しました。というわけでいきなり最終的なconfig.ymlの内容をば。とりあえずencodedな対象用設定のみ載せますが、tsやliveもinput/outputや `-re` optionの有無(live時や追っかけ再生があるts向けでは `-re` を付けておく必要がある)に気をつければ基本設定は同じです。

```yaml
        encoded:
            mp4:
                - name: 1080p
                  cmd:
                      '%FFMPEG% -dual_mono_mode main -ss %SS% -init_hw_device vaapi=hw -hwaccel_device /dev/dri/renderD128
                      -filter_hw_device hw -i %INPUT% -vf yadif,format=nv12,hwupload -c:v h264_vaapi -rc_mode 1 -qp 28
                      -threads 1 -c:a libfdk_aac -vbr 5 -sn -dn -ignore_unknown -tune fastdecode,zerolatency
                      -movflags frag_keyframe+empty_moov+faststart+default_base_moof -y -f mp4 pipe:1'
                - name: 720p
                  cmd:
                      '%FFMPEG% -dual_mono_mode main -ss %SS% -init_hw_device vaapi=hw -hwaccel_device /dev/dri/renderD128
                      -filter_hw_device hw -i %INPUT% -vf yadif,format=nv12,hwupload,scale_vaapi=w=-2:h=720
                      -c:v h264_vaapi -rc_mode 1 -qp 28 -threads 1 -c:a libfdk_aac -vbr 5 -sn -dn -ignore_unknown
                      -tune fastdecode,zerolatency -movflags frag_keyframe+empty_moov+faststart+default_base_moof
                      -y -f mp4 pipe:1'
                - name: 480p
                  cmd:
                      '%FFMPEG% -dual_mono_mode main -ss %SS% -init_hw_device vaapi=hw -hwaccel_device /dev/dri/renderD128
                      -filter_hw_device hw -i %INPUT% -vf yadif,format=nv12,hwupload,scale_vaapi=w=-2:h=480
                      -c:v h264_vaapi -rc_mode 1 -qp 28 -threads 1 -c:a libfdk_aac -vbr 5 -sn -dn -ignore_unknown
                      -tune fastdecode,zerolatency -movflags frag_keyframe+empty_moov+faststart+default_base_moof
                      -y -f mp4 pipe:1'

            hls:
                - name: 1080p
                  cmd:
                      '%FFMPEG% -dual_mono_mode main -ss %SS% -init_hw_device vaapi=hw
                      -hwaccel_device /dev/dri/renderD128 -filter_hw_device hw -i %INPUT% -threads 1
                      -max_muxing_queue_size 1024 -f hls -hls_time 3 -hls_list_size 0 -hls_allow_cache 1
                      -hls_segment_filename %streamFileDir%/stream%streamNum%-%09d.ts -hls_flags delete_segments
                      -vf yadif,format=nv12,hwupload,scale_vaapi=w=1920:h=1080 -c:v h264_vaapi -rc_mode 1 -qp 28
                      -c:a libfdk_aac -vbr 5 -sn -dn -ignore_unknown -tune fastdecode,zerolatency
                      -flags +loop-global_header %OUTPUT%'
                - name: 720p
                  cmd:
                      '%FFMPEG% -dual_mono_mode main -ss %SS% -init_hw_device vaapi=hw
                      -hwaccel_device /dev/dri/renderD128 -filter_hw_device hw -i %INPUT% -threads 1
                      -max_muxing_queue_size 1024 -f hls -hls_time 3 -hls_list_size 0 -hls_allow_cache 1
                      -hls_segment_filename %streamFileDir%/stream%streamNum%-%09d.ts -hls_flags delete_segments
                      -vf yadif,format=nv12,hwupload,scale_vaapi=w=1280:h=720 -c:v h264_vaapi -rc_mode 1 -qp 28
                      -c:a libfdk_aac -vbr 5 -sn -dn -ignore_unknown -tune fastdecode,zerolatency
                      -flags +loop-global_header %OUTPUT%'
                - name: 480p
                  cmd:
                      '%FFMPEG% -dual_mono_mode main -ss %SS% -init_hw_device vaapi=hw
                      -hwaccel_device /dev/dri/renderD128 -filter_hw_device hw -i %INPUT% -threads 1
                      -max_muxing_queue_size 1024 -f hls -hls_time 3 -hls_list_size 0 -hls_allow_cache 1
                      -hls_segment_filename %streamFileDir%/stream%streamNum%-%09d.ts -hls_flags delete_segments
                      -vf yadif,format=nv12,hwupload,scale_vaapi=w=848:h=480 -c:v h264_vaapi -rc_mode 1 -qp 28
                      -c:a libfdk_aac -vbr 5 -sn -dn -ignore_unknown -tune fastdecode,zerolatency
                      -flags +loop-global_header %OUTPUT%'
```

それぞれ異なる3種類のサイズを選べるようにしました。指定しているffmpegのオプションについてざっと説明すると、

* 上で書いた通りdeinterfacingはyadif利用、encoderはh246_vaapiという方針なので、video filterでyadifをかけた後ハードウェアサーフェスへuploadしてencodeしています。
* mp4の場合は1080p用としてsourceが1440x1080でも1920x1080でもscalingなしで正しいaspect比で表示できたんですが、HLSの場合にDARの引き継ぎが上手くいっていないのか、sourceが1440x1080の時に4:3で表示されてしまう、という問題があったため正しいaspectで必ずscalingするようにしています。多少無駄＆劣化あるでしょうが仕方がない。ホントはmp4側と同様に処理しつつ、metadata(DAR)のみ16:9に固定できればbestだったんですが、いろいろ試行錯誤したもののそういった結果を得ることは出来ませんでした。
* 音声のencodingにはこちらでもlibfdk_aacを使うようにしてみました。
* h246_vaapiの画質parameterについてはもうすっかり忘れてしまったので手元に残っていた設定をそのまま使っていますが、上記設定で1080p時bitrateはだいたい8Mbps程度(=sourceのmpegtsの半分くらい)なのでStreaming用としてはまぁ良いかな、と思っています。

ハードウェアエンコーダを使うため2つの端末で同時にStreamingを試みるとまずかったりするのだろうか…と思い実験してみましたが、特に何の問題もなく動作する様子(1080p×2本だと若干リソース不足で再生止まりがちでしたが)。CPU負荷も低い状態が保てていてファンがうるさくなることもありませんでした。

というわけで、超久々にPC/スマホ向けStreaming設定を整理した、というお話でした。

## チャプター設定

今回、今まで利用していた録画環境での使い勝手を落としたくない、という点から、CM区間の前後にチャプターを打ちたいと思っていました(フレーム単位でCM判定してCMカットしたり、といったことまではやりたくなかった。単にCMを飛ばしたいときに飛ばせればよいだけ)。今回の環境でそういったことを行う方法も軽くググってみたんですが、どれもちょっと大仰な感じで、単純にノンモン区間を検知してチャプター設定するだけなら簡単なのでは？と思い、2時間プログラミングで作ったのが[set-chapters-at-silence](https://github.com/gitune/set-chapters-at-silence)です。エンコード処理の最後にこちらでチャプター打ち込みを行っています。

# 最後に

上記エンコード用スクリプトを、EPGStationの`config.yml`に以下のような感じで指定して利用しています。

```
:
encode:
    - name: H.265
      cmd: '/bin/bash %ROOT%/config/enc_hevc.sh'
      suffix: .mp4
      rate: 4.0
      default: true
    - name: H.264
      cmd: '%NODE% %ROOT%/config/enc.js'
      suffix: .mp4
      rate: 4.0
:
```

(H.264の方はdefaultのものです。)

## 再生環境について

ところで今回再生用クライアントとしては、昨年末に買ったChromecast with Google TVを使いたいと思っていました。H.264ではなくH.265で行く、といった場合に最初に気になるのは再生するクライアントとの互換性ですが、Androidは5.0以降でOSレベルでH.265/HEVCがサポートされているためか、今回試したVLC for Android、KodiどちらでもH.265ムービーを問題なく再生することが出来ました。(なおクライアント側でもハードウェアアクセラレーションを有効化している場合はコマ落ちなしに再生出来ましたが、ソフトウェアデコードとするとやはりコマ落ちするようでした。)

VLCとKodiを比較すると、画質的にはVLCの方が多少良いように見えるものの、音ズレを起こすことがあるという致命的な欠点があったためとりあえず今はKodiをメインで使っています。Chromecast with Google TVのコントローラの上下でチャプタージャンプ出来るKodiの操作性は最高です。

### バンディングアーティファクトについて

我が家の有機ELテレビ、LG CXの場合、ときどきバンディングアーティファクト(緩やかなグラデーション部分に現れる縞々)が目立つことがあるんですが、ffmpegでdeband filterをかけるよりも、TVの設定で「スムーズグラデーション」を「強」設定でかける方が出力としてはマシになるようです。どちらも出力される絵の品質には少なからず悪影響があるんですが、TVでの処理の方がまだマシ、といったところ。

とりあえずこれまでのところの進捗はここまで。お楽しみいただければ幸いでした。

# メモ📝

## mp4 movieの毎秒ごとのbitrateの推移を確認するone-liner

```
$ sec=0 total=0 ffprobe -show_entries frame=pkt_size,pkt_pts_time -of compact movie.mp4 2>/dev/null | while IFS="|" read dumm pts_time pkt_size; do time=$(echo -n "${pts_time}" | sed -r 's/.*time=([0-9]+)\..*$/\1/'); byte=$(echo -n "${pkt_size}" | sed -r 's/.*size=([0-9]+)$/\1/'); if [[ ${sec} -eq ${time} ]]; then total=$((${total} + ${byte})); else printf "%d, %d\n" "${sec}" "$((${total} * 8))"; sec=${time}; total=${byte}; fi; done
```

FFmpeg同梱の `plotframes` を使えばもっと簡単か。