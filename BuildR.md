
R のビルド・インストール方法
============================

この手順では R のバージョン 3.2.3 を京の計算ノードでビルド・インストールします。

R ソースコードの取得
--------------------

R のソースコードは次のようにして取得出来ます。

    $ wget https://cran.r-project.org/src/base/R-3/R-3.2.3.tar.gz

取得後次のコマンドでファイルを展開し、次の手順に進んでください。

    $ tar zxf R-3.2.3.tar.gz

R ソースコードの修正
--------------------

R を京上で動かすため次のような修正を R のソースコード
(src/library/tools/src/md5.c) に加えます


    @@ -70,11 +70,12 @@
     static void *
     md5_read_ctx (const struct md5_ctx *ctx, void *resbuf)
     {
    -  ((md5_uint32 *) resbuf)[0] = SWAP (ctx->A);
    -  ((md5_uint32 *) resbuf)[1] = SWAP (ctx->B);
    -  ((md5_uint32 *) resbuf)[2] = SWAP (ctx->C);
    -  ((md5_uint32 *) resbuf)[3] = SWAP (ctx->D);
    -
    +  md5_uint32 b[4];
    +  b[0] = SWAP (ctx->A);
    +  b[1] = SWAP (ctx->B);
    +  b[2] = SWAP (ctx->C);
    +  b[3] = SWAP (ctx->D);
    +  memcpy(resbuf, b, sizeof(b));
       return resbuf;
     }

ビルドとインストール
--------------------

計算ノード上にて、R の TAR ボールを展開したディレクトリに移動し、
次のコマンドを実行してビルド、及び、インストールを行います
(<インストール先>は、R をインストールしたいパスに置き換えてください)。
ビルド・インストールで合わせて 40 分程度の時間がかかります。

インストール先は /opt/aics/R

    $ . /work/system/Env_base
    $ export JAVA_HOME=/opt/local/openjdk7u45/
    $ export _JAVA_OPTIONS="-Xmx1g"
    $ export LIBRARY_PATH=${LD_LIBRARY_PATH}
    $ ./configure \
      --prefix=/opt/aics/R \
      --build=sparc64-unknown-linux-gnu --with-x=no \
      CFLAGS=-O2 CXXFLAGS=-O2 FCFLAGS=-O2 FPICFLAGS=-KPIC \
      FLIBS="-L/opt/FJSVtclang/GM-1.2.0-19/lib64 -lfj90f -lfj90i -lelf"
    $ make
    $ make check
    ($ make install)

### 注意事項
上記コマンド中で JAVA_HOME に指定しているパスは今後変更される可能性があ
ります。
[京の利用者ポータル](https://k.aics.riken.jp/cgi-bin/K.ja/index.cgi?)の
「オープンソースソフトウェア」のページで OpenJDK の項目を確認し、
最新のパスを使用するようにしてください。