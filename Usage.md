# Installation

```bash
$ git clone git@github.com:GMAP/DSPBench.git
$ cd DSPBench
$ mvn clean install
```

This will clone and install all the necessary dependencies for the project

# Bulding the Package

```
$ mvn clean install package -P <profile>
```

Use the `local` profile to run the applications in local mode or `storm`, `spark` and `flink` to run in a remote cluster. The generated package is a JAR file with the `dspbench-api`, `dspbench-applications` and the `dspbench-<profile>`. This JAR file can then be submitted for execution on the target platform (defined by the `<profile>`) using the necessary arguments for the application.

The package JAR will be located at `dspbench-<profile>/release/dspbench-<profile>-FINAL.jar`.

