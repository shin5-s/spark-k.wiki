Over View
=========

`spark-k` is a tool to use simply Apache Spark in the K environment.

## Install

Run:

```
# python setup.py build
# cp build/scripts-2.7/*   <path to install>/
```

## Example

To use `spark-k`, write a K job script like:

```shell
#!/bin/sh
#PJM ...

. <path to install>/spark-k-initialize

${SPARK_HOME}/bin/spark-submit --master ${SPARK_MASTER} <other options>...

. <path to install>/spark-k-finalize
```

For more examples, see the `templates` directory.


## Stage In/Out

### Input

Input files for Spark applications should be put in the common file directory.

To stage in the input files, write the following line in the K job script:

```
#PJM --stgin "rank=0 <path to the input file> ./../"
```

### Output

To retrieve output files from Spark application,
it is recommend to put output files in the common file directory.

To stage out the output files, write the following line in the K job script:

```
#PJM --stgout-dir "rank=0 <path to the output> ./"
```

### Log files

Logs of Spark master/worker are created in `logs` directory
in the rank directory.

To stage out these logs, write the following line in the K job script:

```
#PJM --stgout-dir "rank=* ./logs/ ./logs/ recursive=10"
```

### Workspaces

The workspace of a Spark executor is the `work` directory
in the rank directory.

To stage out these workspaces, write the following line in the K job script:

```
#PJM --stgout-dir "rank=* ./work/ ./work/ recursive=10"
```

## Usage

### spark-k-initialize

```shell
. <path to install>/spark-k-initialize
```

Initializes Spark environment in K,
and defines these shell variables:

* **NODE_NUMBER**   the number of K nodes
* **SPARK_HOME**    the Spark home directory in the K environment
* **K_MASTER_NODE** the node in which Spark master running (the rank 0 node in default)
* **SPARK_MASTER**  the spark url (i.e. **spark://${K_MASTER_NODE}:7077**)
* **COMMON_DIR**    the common file directory

You can change behavior of this script with shell variables:

* **DRIVER_SEPARATE** if not empty, run Spark master in the rank 1 node if the node exists

### spark-k-finalize

```shell
. <path to install>/spark-k-finalize
```

Waits all spark job finish, then stop Spark master and all Spark workers.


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

Waits until all Spark jobs have finished.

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
