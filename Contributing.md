Contribuing to the benchmark can be done by creating/fixing issues, adding new applications to the benchmark or implementing the benchmark on a new platform.

## Implementing the Benchmark on a new Platform

In order to implement the benchmark in another platform one must follow the reference implementation [dspbench-threads](https://github.com/GMAP/DSPBench/tree/v2/dspbench-threads), both for the logic of each application as well as the organization and code styling (if new implementation is in Java).

Here are some guidelines for a new implementation:
 - Follow the [naming convention for applications](https://github.com/GMAP/DSPBench/wiki/Workloads#applications-and-datasets). For using the full name of the application use it removing the hyphens, and for prefixes follow the [table](https://github.com/GMAP/DSPBench/wiki/Workloads#applications-and-datasets).
 - Usually stream processing platforms need a `main` method or class that will create all the required artifacts to run the application. As a good practice, we centralize that into a single class/main method (examples: [StormRunner.class](https://github.com/GMAP/DSPBench/blob/v2/dspbench-storm/src/main/java/org/dspbench/StormRunner.java#L135), [SparkStreamingRunner.class](https://github.com/GMAP/DSPBench/blob/v2/dspbench-spark/src/main/java/spark/streaming/SparkStreamingRunner.java#L104), [LocalTaskRunner.class](https://github.com/GMAP/DSPBench/blob/v2/dspbench-threads/src/main/java/org/dspbench/topology/impl/LocalTaskRunner.java#L18)).
 - The benchmark main method should use a good argument parser library (we user in Java [JCommander](https://jcommander.org/)