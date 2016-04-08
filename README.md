spark-k
=======

`spark-k` is a tool for using Apache Spark in the K environment.

## Installation

Run:

```
# python setup.py build
# cp build/scripts-2.7/*   <path to install>/
```

## Example

To use `spark-k`, write a K job script like:

```shell
#!/bin/sh

. <path to install>/spark-k-initialize

${SPARK_HOME}/bin/spark-submit --master ${SPARK_MASTER} <other options> ...

. <path to install>/spark-k-finalize
```

For more examples, see the `templates` directory.

### How it works

```
         rank 0                 rank 1              rank N-1
    +---------------+     +---------------+     +---------------+
    |               |     |               |     |               |
    | K job script  |     |               |     |               |
    |               |     |               |     |               |
    | Spark Master  |     | Spark Worker  | ... | Spark Worker  |
    |               |     |               |     |               |
    +-------+-------+     +-------+-------+     +-------+-------+
            |                     |                     |
 -----------+---------------------+---------------------+-----------
```

After you submit the above example with `pjsub`,
your job script runs in a rank 0 node
(each K node has a positive integer which is called *rank*).

When the script sources `spark-k-initialize`,
it starts a Spark Master in a rank 0 node and
also starts Spark Workers in all other nodes.

When the script sources `spark-k-finalize`,
it waits until all Spark jobs finishes.
Then it stops a Spark Master and all Spark Workers.

## Write K job script

The K job script is a shell script.
K user submits K job written in this script with the `pjsub` command.

You can write `pjsub` options in the K job script like:

```
#PJM <pjsub option>
```

For more detail, see manpage or help of `pjsub`.

### spark-k scripts

You should use `spark-k-initialize` before any spark commands.

### Directories

While writing K job scripts, you should consider there are two types of directories:
* The common file directory
* The rank number directory

#### The rank number directory

you can use the rank number directory by executing `pjsub` with `--mpi "use-rankdir"`,

All K node have own rank number directory,
and the rank number directory is never accessd from other nodes.

When you use the rank number directory, your job script runs in it.

`spark-k` recommends to use the rank number directory for the peformance of Spark.

#### The common file directory

The common file directory is able to accessd from all nodes
and its contents are synced for all nodes.

When you use the rank number directory,
the common file directory is a parent directory of it.

When you don't use the rank number directory,
your job script runs in it.

## Stage In/Out

### Input for Spark apllications

Input files for Spark applications should be put in the common file directory.

To stage in the input files, write the following line in the K job script:

```
#PJM --stgin "rank=0 <path to the input file> ./../"
```

### Output of Spark apllications

To retrieve output files from Spark application,
it is recommend to put output files in the common file directory.

To stage out the output files, write the following line in the K job script:

```
#PJM --stgout-dir "rank=0 <path to the output directory> ./"
```

### Log files

Log files of Spark Master/Worker are created in `logs` directory
in the rank number directory.

To stage out these logs, write the following line in the K job script:

```
#PJM --stgout-dir "rank=* ./logs/ ./logs/ recursive=10"
```

### Workspaces

The workspace of a Spark executor is the `work` directory
in the rank number directory.

To stage out these workspaces, write the following line in the K job script:

```
#PJM --stgout-dir "rank=* ./work/ ./work/ recursive=10"
```

## Usage

### spark-k-initialize

```shell
. <path to install>/spark-k-initialize
```

Initializes a Spark environment in K,
and defines these shell variables:

* **NODE_NUMBER**   the number of K nodes
* **SPARK_HOME**    the Spark home directory in the K environment
* **K_MASTER_NODE** the node in which Spark master running (default: the rank 0 node)
* **SPARK_MASTER**  the spark url (i.e. **spark://${K_MASTER_NODE}:7077**)
* **COMMON_DIR**    the absolute path of the common file directory

*DON'T* *FORGET* to `source` this script,
or you cann't use these shell variables.

You can change behavior of this script by defining
the following shell variables before source ths script:

* **SEPARATE_DRIVER_NODE** if this variable isn't empty,
  Spark master runs in the rank 1 node if the node exists

If you want to run Spark driver and Spark master in different nodes,
define `SEPARATE_DRIVER_NODE` and sumbmit a Spark application with `--deploy-mode client`.

### spark-k-finalize

```shell
. <path to install>/spark-k-finalize
```

Waits all spark job finish,
then stops a Spark master and all Spark workers.

### spark-k-wait-initialize

```
usage: spark-k-wait-initialize [-h] [--host HOST] [--port PORT]
                               [--interval INTERVAL]
                               [--retry-max RETRY_MAX]
                               [--node-num NODE_NUM]

optional arguments:
  -h, --help            show this help message and exit
  --host HOST           specify the host of Spark master (default: localhost).
  --port PORT           specify the port of Spark master UI (default: 8080).
  --interval INTERVAL   wait INTERVAL seconds between check Spark master UI
                        (default: 3).
  --retry-max RETRY_MAX
                        stop after RETRYMAX times chekcing (default: 0). When
                        RETRYMAX is 0, never stop until initilization finish.
  --node-num NODE_NUM   wait NODENUM workers connected to Spark master
                        (default: 0).
```

Waits until Spark workers connect to the Spark master.

#### Note

`spark-k-initialize` executes this script,
so you might not use this script explictly.

### spark-k-wait-spark-job-finish

```
usage: spark-k-wait-spark-job-finish [-h] [--host HOST] [--port PORT]
                                     [--interval INTERVAL]
                                     [--retrymax RETRYMAX]

optional arguments:
  -h, --help           show this help message and exit
  --host HOST          specify the host of Spark master (default: localhost).
  --port PORT          specify the port of Spark master UI (default: 8080).
  --interval INTERVAL  wait INTERVAL seconds between check Spark master UI
                       (default: 3).
  --retrymax RETRYMAX  stop after RETRYMAX times chekcing (default: 0). When
                       RETRYMAX is 0, never stop until all spark jobs finish.
```

Waits until all Spark jobs finish.

#### Note

`spark-k-finalize` executes this script,
so you might not use this script explictly.

### spark-k-submit

```
Usage: spark-k-submit [-h|--help] spark_arguments ...
    -h,--help    Show this help
```

`spark-k-submit` is a wrapper script for `spark-sumbmit`.

```shell
spark-k-submit <other options>...
```

is the same as the following:

```shell
. <path to install>/spark-k-initialize

${SPARK_HOME}/bin/spark-submit --master ${SPARK_MASTER} <other options>...

. <path to install>/spark-k-finalize
```

`spark-k-submit` add or replace the **--master** option
for the Spark environment on K.

### spark-k

```
spark-k <command>...:
    --help|-?    show this help.
```

`spark-k` is wrapper for any command for the Spark environment on K.

```shell
spark-k <command> <option>...
```

is the same as the following:

```shell
. <path to install>/spark-k-initialize

<command> <option>...

. <path to install>/spark-k-finalize
```

## Limitation

### Upper bound of the number of K nodes

For using Spark on K, the upper bound of K nodes is `1021`.

### Compression codec

Don't choose `lzf` for compression codec.
The library doesn't work in K.
