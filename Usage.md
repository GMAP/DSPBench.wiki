# Installation

```bash
$ git clone git@github.com:GMAP/DSPBench.git
$ mvn clean install package -P <profile>
```

Use the `local` profile to run the applications in local mode or `storm`, `spark` and `flink` to run in a remote cluster.

