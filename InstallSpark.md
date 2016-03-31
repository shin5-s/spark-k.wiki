## 概要
0. Maven を入れる
1. 環境変数の設定
2. Snappy-java のビルド
3. Spark のビルドとインストール
4. spark-k のインストール

## 1. Maven を入れる

次のようにして maven をローカルにインストールする。

    $ wget http://ftp.yz.yamagata-u.ac.jp/pub/network/apache/maven/maven-3/3.3.3/binaries/apache-maven-3.3.3-bin.zip
    $ unzip apache-maven-3.3.3-bin.zip
    $ mkdir -p ~/local/opt
    $ mv apache-maven-3.3.3 ~/local/opt/maven

## 2. 環境変数の設定

次のように環境変数を設定する。

    $ export JAVA_HOME=/usr/java/jdk1.7.0_67
    $ export PATH=~/local/opt/maven/bin:${JAVA_HOME}/bin:/opt/aics/R/bin:$PATH
    $ export JAVA_TOOL_OPTIONS="-Xmx2g -XX:ParallelGCThreads=1"

## 3. Snappy-java のビルド

Spark で使う圧縮ライブラリをクロス・ビルドする。

### 3.1. Snappy-java を取ってくる。

snappy-java リポジトリの 1.1.2 タグを使用する。

    $ git clone https://github.com/xerial/snappy-java.git
    $ cd snappy-java
    $ git checkout 1.1.2 -b 1.1.2

### 3.2. パッチを当てる
前節と同じディレクトリで、次のコマンドでパッチを取得し、パッチを適用する。

    $ git reset HEAD --hard
    $ wget https://raw.githubusercontent.com/pf-aics-riken/spark-k/master/snappy-java.patch.txt
    $ git apply snappy-java.patch.txt

### 3.3. クロスコンパイルの準備

クロスの gcc がないので fcc で代用する。
fcc は富士通のコンパイラである (fccpx はクロスコンパイラ)。

    $ mkdir -p ~/bin/
    $ cat > ~/bin/sparc64-unknown-linux-gnu-gcc
    #!/bin/ksh
    fccpx -Xg $*
    $ cat > ~/bin/sparc64-unknown-linux-gnu-g++
    #!/bin/ksh
    FCCpx -Xg $*
    $ chmod +x ~/bin/*

### 3.4. ビルド

snappy-java を clone したディレクトリ上で、次のコマンドを実行する。

    $ export JAVA_HOME=/usr/java/jdk1.7.0_67
    $ export JAVA_TOOL_OPTIONS="-Xmx3g -XX:ParallelGCThreads=1"
    $ export PATH=~/bin:${PATH}
    $ make

make コマンド内で snappy 本体のクロスコンパイルも行われる。

### 3.5. maven ローカルリポジトリに配置する

前節と同じディレクトリで、次のコマンドにより maven ローカルリポジトリ (~/.m2 の下) に前の手順で作成した Snappy-java の jar ファイルを配置する。

    $ export PATH=~/local/opt/maven/bin:${PATH}
    $ mvn install:install-file -Dfile=target/snappy-java-1.1.2.jar \
      -DgroupId=org.xerial.snappy -DartifactId=snappy-java \
      -Dversion=1.1.2 -Dpackaging=jar -DgeneratePom=true

maven ローカルリポジトリに置いたファイルは Spark のビルド時に使用される。

## 4. Spark のビルドとインストール

フロントエンドノードでビルドする。 これは Spark のビルド中に、外部の Maven リポジトリから依存する jar ファイルを取得するためである。

### 4.1. ソースコードの取得

github から memory alignment の patch 済みのソースを取ってくる。

    $ git clone https://github.com/pf-aics-riken/spark
    $ cd spark
    $ git checkout spark-k-1.6.0

### 4.2. ビルド

前節と同じディレクトリでビルドする。

ビルドが完了すると tar で package された spark-1.6.0-bin-sparkk.tgz ができる。

    $ ./build/mvn
    $ ./build/zinc-0.3.5.3/bin/zinc -shutdown
    $ ./make-distribution.sh --name sparkk --tgz -Psparkr

* ./build/mvn で次のようなエラーが出力されるが無視して良い

<pre>
[INFO] ------------------------------------------------------------------------
[ERROR] No goals have been specified for this build. You must specify a valid
lifecycle phase or a goal in the format &lt;plugin-prefix&gt;:&lt;goal&gt; or
&lt;plugin-group-id&gt;:&lt;plugin-artifact-id&gt;[:&lt;plugin-version&gt;]:&lt;goal&gt;. Available
lifecycle phases are: validate, initialize, generate-sources, process-sources,
generate-resources, process-resources, compile, process-classes,
generate-test-sources, process-test-sources, generate-test-resources,
process-test-resources, test-compile, process-test-classes, test,
prepare-package, package, pre-integration-test, integration-test,
post-integration-test, verify, install, deploy, pre-clean, clean, post-clean,
pre-site, site, post-site, site-deploy. -&gt; [Help 1]
[ERROR] 
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR] 
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/NoGoalSpecifiedException
</pre>

### 4.3. インストール

計算ノード上で /opt/aics/spark 以下に spark-1.6.0-bin-sparkk.tgz を展開する。

spark-1.6.0-bin-sparkk/ 以下に bin、sbin、lib 等がある。

    $ cd /opt/aics
    $ mkdir spark
    $ cd spark
    $ tar zxf ~/spark/spark-1.6.0-bin-sparkk.tgz

ビルド途中で環境変数を変更する場合は、zinc server を停止する (zinc server は scala のインクリメンタルビルドのためのプログラム)。

    $ ./build/zinc-0.3.5.3/bin/zinc -shutdown

## 5. spark-k のインストール

フロントエンド側で git clone してスクリプトを取得する。

    $ git clone https://github.com/pf-aics-riken/spark-k.git

計算ノード側にディレクトリごとコピーし、次のようにファイルをインストールする。

    $ cd spark-k
    $ sudo cp spark-k /opt/spark-k/
    $ sudo cp spark-k-finalize /opt/spark-k/
    $ sudo cp spark-k-initialize /opt/spark-k/
    $ sudo cp spark-k-submit.py /opt/spark-k/spark-k-submit
    $ sudo cp spark-k-wait-initialize.py /opt/spark-k/spark-k-wait-initialize
    $ sudo cp spark-k-wait-spark-job-finish.py /opt/spark-k/spark-k-wait-spark-job-finish
    $ sudo chmod -R a+rx /opt/spark-k
