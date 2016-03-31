## 概要

0. Maven を入れる
1. Snappy のクロスビルド (フロントエンド上でビルド)
2. Spark のビルド (フロントエンド上でビルド)
3. spark-k のインストール (スクリプトのためビルドは不要)

***

## Maven を入れる

次のようにして maven をローカルにインストールする。

<pre>
$ wget http://ftp.yz.yamagata-u.ac.jp/pub/network/apache/maven/maven-3/3.3.3/binaries/apache-maven-3.3.3-bin.zip
$ unzip apache-maven-3.3.3-bin.zip
$ mkdir -p ~/local/opt
$ mv apache-maven-3.3.3 ~/local/opt/maven
</pre>

***

## Snappy のクロスビルド

Spark で使う圧縮ライブラリをクロス・ビルドする。

### Snappy-java を取ってくる。

snappy-java リポジトリの 1.1.2 タグを使用する。

<pre>
$ git clone https://github.com/xerial/snappy-java.git
$ cd snappy-java
$ git checkout 1.1.2 -b 1.1.2
</pre>

### パッチを当てる

前節と同じディレクトリで、次のコマンドでパッチを取得し、パッチを適用する。
<pre>
$ git reset HEAD --hard
$ wget https://raw.githubusercontent.com/pf-aics-riken/spark-k/master/snappy-java.patch.txt
$ git apply snappy-java.patch.txt
</pre>

### クロスの gcc がないので fcc で代用する

fcc は富士通のコンパイラ (fccpx はクロスコンパイラ)

<pre>
$ mkdir -p ~/bin/
$ cat > ~/bin/sparc64-unknown-linux-gnu-gcc
#!/bin/ksh
fccpx -Xg $*

$ cat > ~/bin/sparc64-unknown-linux-gnu-g++
#!/bin/ksh
FCCpx -Xg $*
$ chmod +x ~/bin/*
</pre>

### make する

snappy-java を clone したディレクトリ上で、次のコマンドを実行する。
<pre>
$ export JAVA_HOME=/usr/java/jdk1.7.0_67
$ export JAVA_TOOL_OPTIONS="-Xmx3g -XX:ParallelGCThreads=1"
$ export PATH=~/bin:${PATH}
$ make
</pre>

### maven ローカルリポジトリへの配置

前節と同じディレクトリで、次のコマンドにより maven ローカルリポジトリ (~/.m2 の下) に前の手順で作成した Snappy-java の jar ファイルを配置する。
<pre>
$ export PATH=~/local/opt/maven/bin:${PATH}
$ mvn install:install-file -Dfile=target/snappy-java-1.1.2.jar \
  -DgroupId=org.xerial.snappy -DartifactId=snappy-java \
  -Dversion=1.1.2 -Dpackaging=jar -DgeneratePom=true
</pre>
maven ローカルリポジトリに置いたファイルは Spark のビルド時に使用される。

***

## Spark のビルド

フロントエンドノードでビルドする。 これは Spark のビルド中に、外部の Maven リポジトリから依存する jar ファイルを取得するためである。

### git clone する

github から memory alignment の patch 済みのソースを取ってくる。

<pre>
$ git clone https://github.com/pf-aics-riken/spark
$ cd spark
$ git checkout spark-k-1.6.0
</pre>

### ビルド

前節と同じディレクトリでビルドする。

ビルドが完了すると tar で package された spark-1.6.0-bin-sparkk.tgz ができる。

<pre>
$ export JAVA_HOME=/usr/java/jdk1.7.0_67
$ export PATH=$JAVA_HOME/bin:/opt/aics/R/bin:$PATH
$ export JAVA_TOOL_OPTIONS="-Xmx512m -Xss8m -XX:ReservedCodeCacheSize=128m -XX:ParallelGCThreads=1"
$ ./build/mvn
$ ./build/zinc-0.3.5.3/bin/zinc -shutdown
$ ./make-distribution.sh --name sparkk --tgz -Psparkr
</pre>

* ./build/mvn はエラーとなるが問題ない

> MEMO: "-Psparkr" adds a profile for using R language.

> MEMO: JAVA_TOOL_OPTIONS はめちゃ試行錯誤した...

> MEMO: Options in JAVA_TOOL_OPTIONS are passed to JVM as default options.  A similar _JAVA_OPTIONS is defined by Oracle.

次に、計算ノード上で /opt/aics/spark 以下に spark-1.6.0-bin-sparkk.tgz を展開する。

spark-1.6.0-bin-sparkk/ 以下に bin、sbin、lib 等がある。

<pre>
$ cd /opt/aics
$ mkdir spark
$ cd spark
$ tar zxf ~/spark/spark-1.6.0-bin-sparkk.tgz
</pre>

ビルド途中で環境変数を変更する場合は、zinc server を停止する (zinc server は scala のインクリメンタルビルドのためのプログラム)。

<pre>
$ ./build/zinc-0.3.5.3/bin/zinc -shutdown
</pre>

**

## spark-k のインストール

フロントエンド側で git clone してスクリプトを取得する。
<pre>
$ export PATH=/opt/local/Python-2.7.3/bin:${PATH}
$ git clone https://github.com/pf-aics-riken/spark-k.git
</pre>

計算ノード側にディレクトリごとコピーし、次のようにファイルをインストールする。
<pre>
$ cd spark-k
$ sudo cp spark-k /opt/spark-k/
$ sudo cp spark-k-finalize /opt/spark-k/
$ sudo cp spark-k-initialize /opt/spark-k/
$ sudo cp spark-k-submit.py /opt/spark-k/spark-k-submit
$ sudo cp spark-k-wait-initialize.py /opt/spark-k/spark-k-wait-initialize
$ sudo cp spark-k-wait-spark-job-finish.py /opt/spark-k/spark-k-wait-spark-job-finish
$ sudo chmod -R a+rx /opt/spark-k
</pre>
***

## (不要) フロントエンド用 R のビルド

計算ノードの Spark のビルドにも必要

普通の Linux (x86_64) ビルドなので問題ないはず

計算ノードのビルドとほぼ同じ: [[BuildR| BuildR]]

1. 取ってくる

<pre>
$ wget https://cran.r-project.org/src/base/R-3/R-3.2.3.tar.gz
$ tar zxf R-3.2.3.tar.gz
$ cd R-3.2.3
</pre>

2. ビルドする

インストール先は /opt/aics/R

<pre>
$ export JAVA_HOME=/opt/local/openjdk7u45
$ export _JAVA_OPTIONS="-Xmx1g"
$ ./configure --prefix=/opt/aics/R CFLAGS=-O2 CXXFLAGS=-O2 FCFLAGS=-O2
$ make
$ make check
$ make install
</pre>
