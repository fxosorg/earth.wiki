[Firefox OS 2.5 (Spark Project) ](https://wiki.mozilla.org/Firefox_OS/Spark/v0.1) を Flame 上で動作させる方法。
--------------------------------------

Flame の最新ファーム(2015/07/31 段階では [v18D_nightly_v3](https://developer.mozilla.org/ja/Firefox_OS/Phone_guide/Flame/Updating_your_Flame#Up-to-date_%28use_these_unless_you_have_a_good_reason_not_to%29))には、2.5 に含まれる予定の Hakerplace や Bugzilla Lite 等が含まれていないので、gaia 部分を自分でビルドしないといけないので、手順を記載。

Flame を Nightly にアップデート
---------------------------
手順は「[Flame を更新する](https://developer.mozilla.org/ja/Firefox_OS/Phone_guide/Flame/Updating_your_Flame)」に従ってください。  
v18D_nightly_v3.zip という名前だけど、解凍すると v18D_nightly_v5 になるので注意！
```{r, engine='bash', count_lines}
# wget http://cds.w5v8t3u9.hwcdn.net/v18D_nightly_v3.zip
# unzip v18D_nightly_v3.zip
# cd v18D_nightly_v5
# ./flash.sh
```

Gaia コードを取得
---------------------------
「[Gaia の開発](https://developer.mozilla.org/ja/Firefox_OS/Developing_Gaia)」に従い、必要な環境構築しコードを取得する
```{r, engine='bash', count_lines}
> git clone https://github.com/mozilla-b2g/gaia.git
```

Firefox 2.5 用に Gaia をビルド & インストール
---------------------------
「[Spark](https://developer.mozilla.org/en-US/Firefox_OS/Spark)」の Building Gaia with Spark に従い、ビルド && 実機インストールする
```{r, engine='bash', count_lines}
> GAIA_DISTRIBUTION_DIR=distros/spark make
> make reset-gaia
```