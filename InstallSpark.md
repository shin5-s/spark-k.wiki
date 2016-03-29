<pre>
!!環境変数の設定
本ページ中のビルド手順では Java を利用するものがある。そのため京のログインノード上では、以下のように環境変数を設定しておく。
{{{
$ export JAVA_HOME=/usr/java/jdk1.7.0_67/
$ export JAVA_OPTS="-Xms1024m -Xmx1024m -Xss128m -XX:MaxPermSize=256m -XX:ReservedCodeCacheSize=1024m -XX:ParallelGCThreads=2"
$ export _JAVA_OPTIONS="-Xms1024m -Xmx1024m -Xss128m -XX:MaxPermSize=256m -XX:ReservedCodeCacheSize=1024m -XX:ParallelGCThreads=2"
$ export MAVEN_OPTS="-Xms1024m -Xmx1024m -Xss128m -XX:MaxPermSize=256m -XX:ReservedCodeCacheSize=1024m -XX:ParallelGCThreads=2"
}}}
- maven 3.3 をインストールする
- R 3.2.3 をインストールする
- snappy-java をビルドする

!! Snappy、Snappy-java
Snappy は RDD などの Scala 内部データを圧縮・伸長するのに使用されるコーデックのひとつである。
また、Snappy-java は Snappy を Java に移植したものであり、各種OS、アーキテクチャ向けにビルド済みの Snappy を含めた上で配布されているが、
当然ながら京用にビルドされた Snappy は含まれていない。
以下では京用に Snappy-java をビルドして使用するするための手順をまとめた。
! Snappy-java のネイティブライブラリ部分のビルド
{{{
 $ git clone https://github.com/xerial/snappy-java.git
 $ cd snappy-java
 $ git checkout 1.1.2
 $ make native \
   USE_GIT=yes \
   GIT_REPO_URL=https://github.com/google/snappy.git \
   GIT_SNAPPY_BRANCH=1ff9be9b8fafc8528ca9e055646f5932aa5db9c4 \
   OS_NAME=Linux OS_ARCH=sparcv9 \
   CXX=FCCpx \
   CXXFLAGS="-Ilib/inc_linux -I${JAVA_HOME}/include -Ilib/inc_mac -O2 -Xg -KPIC -fvisibility=hidden -Itarget/snappy-1.1.2 -DHAVE_CONFIG_H" \
   STRIP=/opt/FJSVtclang/GM-1.2.0-18/util/bin/sparc64-unknown-linux-gnu-strip \
   LINKFLAGS="-shared"
}}}

! Snappy-java の jar のビルド
{{{
 $ make \
   USE_GIT=yes \
   GIT_REPO_URL=https://github.com/google/snappy.git \
   GIT_SNAPPY_BRANCH=1ff9be9b8fafc8528ca9e055646f5932aa5db9c4 \
   OS_NAME=Linux OS_ARCH=sparcv9
}}}

! Snappy の maven ローカルリポジトリへの追加
この手順では、ホームの下に work ディレクトリがあり、
その下に spark-1.6.0 と snappy-java ディレクトリがあると想定してる。
別のディレクトリ構成でおこない場合は、適宜ディレクトリのパスを置き換える。
{{{
$ mvn install:install-file \
-Dfile=./snappy-java/target/snappy-java-1.1.2.jar \
-DgroupId=org.xerial.snappy -DartifactId=snappy-java \
-Dversion=1.1.2 \
-Dpackaging=jar \
-DgeneratePom=true
}}}
!! SparkR 込みの Spark のビルド
* Spark を SparkR 込みでビルドする場合には「-Psparkr」をつけてビルドする
{{{
$ ./make-distribution.sh --name custom-spark --tgz -Psparkr
}}}
</pre>