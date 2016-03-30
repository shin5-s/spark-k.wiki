## 概要

1. Snappy のクロスビルド (フロントエンド上でビルド)
2. Spark のビルド (計算ノード上でビルド)

***

## Snappy のクロスビルド

Spark で使う圧縮ライブラリをクロス・ビルドする。

### Snappy-java を取ってくる。

branch がなくなってるので commit で指定する。

<pre>
$ git clone https://github.com/xerial/snappy-java.git
$ cd snappy-java
$ git checkout eaac67b703ecfeb98cb3b62ea3949be9f6572b93 -b 1.1.2
</pre>

### パッチを当てる

[https://github.com/pf-aics-riken/spark-k/blob/master/snappy-java.patch.txt](../blob/master/snappy-java.patch.txt)

<pre>
git apply snappy-java.patch.txt
</pre>

このパッチじゃうまく動かない。
Makefile のパッチだけ当てる。
Makefile.common の方はパッチの代わりに以下の方法で make する。

<pre>
make native \
  OS_NAME=Linux OS_ARCH=sparcv9 \
  CXX=FCCpx \
  CXXFLAGS="-Ilib/inc_linux -I${JAVA_HOME}/include -Ilib/inc_mac -O2 -Xg -KPIC -fvisibility=hidden -Itarget/snappy-1.1.2 -DHAVE_CONFIG_H" \
  STRIP=/opt/FJSVtclang/GM-1.2.0-19/util/bin/sparc64-unknown-linux-gnu-strip \
  LINKFLAGS="-shared"
</pre>

<pre>
$ git diff
diff --git a/Makefile b/Makefile
index 13838dc..a1e36ce 100644
--- a/Makefile
+++ b/Makefile
@@ -4,6 +4,10 @@ include Makefile.common
 MVN:=mvn
 SBT:=./sbt
 
+USE_GIT:=yes
+GIT_REPO_URL:=https://github.com/google/snappy.git
+GIT_SNAPPY_BRANCH:=1ff9be9b8fafc8528ca9e055646f5932aa5db9c4
+
 all: snappy
 
 SNAPPY_OUT:=$(TARGET)/$(snappy)-$(os_arch)
@@ -40,14 +44,14 @@ $(SNAPPY_ARCHIVE):
 $(SNAPPY_UNPACKED): $(SNAPPY_ARCHIVE)
        $(TAR) xvfz $< -C $(TARGET)
        touch $@
-       cd  $(SNAPPY_SRC_DIR) && ./configure
+       cd  $(SNAPPY_SRC_DIR) && ./configure --host=sparc64-unknown-linux-gnu
 
 $(SNAPPY_GIT_UNPACKED):
        @mkdir -p $(SNAPPY_SRC_DIR)
        git clone $(GIT_REPO_URL) $(SNAPPY_SRC_DIR)
        git --git-dir=$(SNAPPY_SRC_DIR)/.git --work-tree=$(SNAPPY_SRC_DIR) checkout -b local/snappy-$(GIT_SNAPPY_BRANCH) $(GIT_SNAPPY_BRANCH)
        touch $@
-       cd  $(SNAPPY_SRC_DIR) && ./autogen.sh && ./configure
+       cd  $(SNAPPY_SRC_DIR) && ./autogen.sh && ./configure --host=sparc64-unknown-linux-gnu
 
 jni-header: $(SRC)/org/xerial/snappy/SnappyNative.h
 
diff --git a/Makefile.common b/Makefile.common
index e152b68..ae9b6f4 100755
--- a/Makefile.common
+++ b/Makefile.common
@@ -19,8 +19,10 @@ OSINFO_PROG := lib/org/xerial/snappy/OSInfo.class
 #$(shell mkdir -p lib)
 #$(shell $(JAVAC) src/main/java/org/xerial/snappy/OSInfo.java -d lib)
 
-OS_NAME := $(shell $(JAVA) -cp lib $(OSINFO_CLASS) --os)
-OS_ARCH := $(shell $(JAVA) -cp lib $(OSINFO_CLASS) --arch)
+#OS_NAME := $(shell $(JAVA) -cp lib $(OSINFO_CLASS) --os)
+#OS_ARCH := $(shell $(JAVA) -cp lib $(OSINFO_CLASS) --arch)
+OS_NAME:=Linux
+OS_ARCH:=sparcv9
 LIB_FOLDER := $(shell $(JAVA) -cp lib $(OSINFO_CLASS))
 IBM_JDK_LIB := lib/inc_ibm
 
@@ -42,7 +44,7 @@ endif
 
 # os=Default is meant to be generic unix/linux
 
-known_os_archs := Linux-x86 Linux-x86_64 Linux-arm Linux-armhf Linux-ppc Linux-ppc64 Linux-s390 Linux-s390x Mac-x86 Mac-x86_64 FreeBSD-x86_64 Windows-x86 Windows-x86_64 SunOS-x86 SunOS-sparc SunOS-x86_64 AIX-ppc AIX-ppc64
+known_os_archs := Linux-x86 Linux-x86_64 Linux-arm Linux-armhf Linux-ppc Linux-ppc64 Linux-s390 Linux-s390x Mac-x86 Mac-x86_64 FreeBSD-x86_64 Windows-x86 Windows-x86_64 SunOS-x86 SunOS-sparc SunOS-x86_64 AIX-ppc AIX-ppc64 Linux-sparcv9
 os_arch := $(OS_NAME)-$(OS_ARCH)
 IBM_JDK_7 := $(findstring IBM, $(shell $(JAVA) -version 2>&1 | grep IBM | grep "JRE 1.7"))
 
@@ -63,7 +65,7 @@ ifneq ($(IBM_JDK_7),)
 endif
 
 # cross-compilation toolchain prefix (e.g. "arm-linux-gnueabi-")
-CROSS_PREFIX :=
+CROSS_PREFIX := sparc64-unknown-linux-gnu-
 
 Default_CXX          := $(CROSS_PREFIX)g++
 Default_STRIP        := $(CROSS_PREFIX)strip
@@ -235,6 +237,12 @@ Windows-x86_64_LINKFLAGS    := -Wl,--kill-at -shared -static
 Windows-x86_64_LIBNAME      := snappyjava.dll
 Windows-x86_64_SNAPPY_FLAGS := 
 
+Linux-sparcv9_CXX       := $(CROSS_PREFIX)g++
+Linux-sparcv9_STRIP     := $(CROSS_PREFIX)strip
+Linux-sparcv9_CXXFLAGS  := -Ilib/inc_linux -I$(JAVA_HOME)/include -Ilib/inc_mac -O2 -KPIC -fvisibility=hidden -DHAVE_CONFIG_H
+Linux-sparcv9_LINKFLAGS := -shared -Wl,-z noexecstack
+Linux-sparcv9_LIBNAME   := libsnappyjava.so
+Linux-sparcv9_SNAPPY_FLAGS:= 
 
 CXX        := $($(os_arch)_CXX)
 STRIP     := $($(os_arch)_STRIP)
</pre>

### クロスの gcc がないので fcc で代用する

<pre>
% cat ~/bin/sparc64-unknown-linux-gnu-gcc
#!/bin/ksh
fccpx -Xg $*

% cat ~/bin/sparc64-unknown-linux-gnu-g++
#!/bin/ksh
FCCpx -Xg $*
</pre>

### make する

<pre>
$ export JAVA_HOME=/usr/java/jdk1.7.0_67
$ export JAVA_TOOL_OPTIONS="-Xmx3g -XX:ParallelGCThreads=1"
$ export PATH=~/bin:${PATH}
$ make native
$ make (or make package)
</pre>

### maven ローカルリポジトリへの配置
<pre>
$ mvn install:install-file -Dfile=target/snappy-java-1.1.2.jar \
  -DgroupId=org.xerial.snappy -DartifactId=snappy-java \
  -Dversion=1.1.2 -Dpackaging=jar -DgeneratePom=true
</pre>

***

## Spark のビルド

### ビルド

github から memory alignment の patch 済みのソースを取ってきてビルドする。

ビルドが完了すると tar で package された spark-1.6.0-bin-sparkk.tgz ができる。

<pre>
$ git clone https://github.com/pf-aics-riken/spark -b spark-k-1.6.0
$ cd spark
$ export JAVA_TOOL_OPTIONS="-Xmx512m -Xss8m -XX:ReservedCodeCacheSize=128m -XX:ParallelGCThreads=1"
$ ./make-distribution.sh --name sparkk --tgz -Psparkr
</pre>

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

****

<pre>
3.3  	「京」でのコンパイル方法

ビルドはすべて「京」のログインノードで行います。なお「京」Spark 起動終了機構のビルドはすべてスクリプトで構成されているため、ビルド作業は不要となります。

3.3.1	必要ソフトウェアのインストール

この節ではApache Spark のビルドに必要なソフトウェアのビルド、および、インストール手順について説明いたします。なおこれらのソフトウェアはビルド時のみにだけ使用されるため、ユーザのホームディレクトリ下にインストールすることを想定しています。

maven 3.3.3 のインストール

次のコマンドを実行し maven 3.3.3 のインストールを行います。

$ wget http://ftp.yz.yamagata-u.ac.jp/pub/network/apache/maven/maven-3/3.3.3/binaries/apache-maven-3.3.3-bin.zip
$ unzip apache-maven-3.3.3-bin.zip
$ mkdir -p ~/local/opt
$ mv apache-maven-3.3.3 ~/local/opt/maven

R 3.2.3 のビルドとインストール

次のコマンドを実行し R 3.2.3 のインストールを行います。

$ wget https://cran.r-project.org/src/base/R-3/R-3.2.3.tar.gz
$ tar zxf R-3.2.3.tar.gz
$ ./configure --prefix=~/local/opt/R
$ make
$ make install

3.3.2	依存するライブラリのクロスビルド

Apache Spark が依存する次のライブラリは Sparc 64-bit アーキテクチャで使用するため、Apache Spark のビルド前に前もってクロスビルドを行う必要があります。

ライブラリ名	バージョン
snappy-java	1.1.2

ビルドのための環境変数

以降の手順ではJavaと、前節でインストールを行ったソフトウェアを使用するため、次のコマンドでそれぞれに必要な環境変数を設定します。

$ export JAVA_HOME=/usr/java/jdk1.7.0_67/
$ export JAVA_OPTS="-Xms1024m -Xmx1024m -Xss128m -XX:MaxPermSize=256m -XX:ReservedCodeCacheSize=1024m -XX:ParallelGCThreads=2"
$ export _JAVA_OPTIONS="-Xms1024m -Xmx1024m -Xss128m -XX:MaxPermSize=256m -XX:ReservedCodeCacheSize=1024m -XX:ParallelGCThreads=2"
$ export MAVEN_OPTS="-Xms1024m -Xmx1024m -Xss128m -XX:MaxPermSize=256m -XX:ReservedCodeCacheSize=1024m -XX:ParallelGCThreads=2"
$ export PATH=~/local/opt/mave/bin:~/local/opt/R/bin:${PATH}

snappy-java 1.1.2

次のコマンドにより、snappy-java 1.1.2 のビルドを行います。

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
$ make \
  USE_GIT=yes \
  GIT_REPO_URL=https://github.com/google/snappy.git \
  GIT_SNAPPY_BRANCH=1ff9be9b8fafc8528ca9e055646f5932aa5db9c4
$ mvn install install:install-file \
  -Dfile=`pwd`/target/snappy-java-1.1.2.jar \
  -DgroupID=org.xerial.snappy \
  -DartifactId=snappy-java \
  -Dversion=1.1.2 \
  -Dpackaging=jar \
  -DgeneratePom=true

3.3.3	Apache Spark のビルド

納品物件「ソースコード」中のsparkディレクトリをログインノードにコピーし、次のコマンドを実行します。

$ cd spark
$ ./make-distribution.sh --name custom-spark --tgz -Psparkr

以上で Apache Spark のビルドは完了となります。

3.4  	「京」での導入手順説明

3.4.1	「京」でのインストール方法

本節では「京」の計算ノードに Apache Spark、及び、「京」Spark 起動終了機構をインストールする方法について説明いたします。

3.4.2	Apache Spark のインストール

前節「Apache Spark のビルド」で作成した spark-1.6.0-bin-custom-spark.tgzを計算ノードにコピーし、次のコマンドを実行します。

$ tar zxf spark-1.6.0-bin-custom-spark.tgz
$ sudo mv spark-1.6.0-bin-custom-spark /opt/spark
$ sudo chmod -R a+x /opt/spark/sbin
$ sudo chmod -R a+x /opt/spark/bin
$ sudo chmod -R a+r /opt/spark/bin

以上で Apache Spark のインストールは完了となります。

3.4.3	「京」Spark 起動終了機構

納品物件「ソースコード」中のspark-k ディレクトリを計算ノードにコピーし、次のコマンドを実行します。

$ cd spark-k
$ python setup.py build
$ sudo cp ./scripts/* /opt/spark-k
$ sudo chmod -R a+rx /opt/spark-k

以上で「京」Spark 起動終了機構のインストールは完了となります。
</pre>