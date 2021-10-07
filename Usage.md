[<img alt="flow" src="https://raw.githubusercontent.com/GMAP/DSPBench/master/img/flow.png" width="300">](https://raw.githubusercontent.com/GMAP/DSPBench/master/img/flow.png)

# Requirements

* JDK >= 1.8
* Maven (tested with 3.8.2)
* Git
* [statsd](https://github.com/statsd/statsd)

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

# Running the Experiments

## How to Run Each Application

### Word Count

Locally:

```bash
bin/dspbench local dspbench-local/release/dspbench-local-FINAL.jar com.streamer.examples.wordcount.WordCountTask WordCount dspbench-applications/src/main/resources/config/word-count.properties
```

Storm:

```bash
bin/dspbench local dspbench-storm/release/dspbench-storm-FINAL.jar com.streamer.examples.wordcount.WordCountTask WordCount dspbench-applications/src/main/resources/config/word-count.properties storm.local.mode=true,metrics.output=/tmp/storm-logs
```

### Trending Topics

Locally:

```bash
bin/dspbench local dspbench-local/release/dspbench-local-FINAL.jar com.streamer.examples.trendingtopics.TrendingTopicsTask TrendingTopics dspbench-applications/src/main/resources/config/trending-topics.properties
```

Storm:

```bash
bin/dspbench local dspbench-storm/release/dspbench-storm-FINAL.jar com.streamer.examples.trendingtopics.TrendingTopicsTask TrendingTopics dspbench-applications/src/main/resources/config/trending-topics.properties storm.local.mode=true,metrics.output=/tmp/storm-logs
```

### Trending Topics

Locally:

```bash
bin/dspbench local dspbench-local/release/dspbench-local-FINAL.jar com.streamer.examples.trendingtopics.TrendingTopicsTask TrendingTopics dspbench-applications/src/main/resources/config/trending-topics.properties
```

Storm:

```bash
bin/dspbench local dspbench-storm/release/dspbench-storm-FINAL.jar com.streamer.examples.trendingtopics.TrendingTopicsTask TrendingTopics dspbench-applications/src/main/resources/config/trending-topics.properties storm.local.mode=true,metrics.output=/tmp/storm-logs
```

### Spike Detection

Locally:

```bash
bin/dspbench local dspbench-local/release/dspbench-local-FINAL.jar com.streamer.examples.spikedetection.SpikeDetectionTask SpikeDetection dspbench-applications/src/main/resources/config/spike-detection.properties
```

Storm:

```bash
bin/dspbench local dspbench-storm/release/dspbench-storm-FINAL.jar com.streamer.examples.spikedetection.SpikeDetectionTask SpikeDetection dspbench-applications/src/main/resources/config/spike-detection.properties storm.local.mode=true,metrics.output=/tmp/storm-logs
```

### Spam Filter

Locally:

```bash
bin/dspbench local dspbench-local/release/dspbench-local-FINAL.jar com.streamer.examples.spamfilter.SpamFilterTask SpamFilter dspbench-applications/src/main/resources/config/spam-filter.properties
```

Storm:

```bash
bin/dspbench local dspbench-storm/release/dspbench-storm-FINAL.jar com.streamer.examples.spamfilter.SpamFilterTask SpamFilter dspbench-applications/src/main/resources/config/spam-filter.properties storm.local.mode=true,metrics.output=/tmp/storm-logs
```

### Sentiment Analysis

Locally:

```bash
bin/dspbench local dspbench-local/release/dspbench-local-FINAL.jar com.streamer.examples.sentimentanalysis.SentimentAnalysisTask SentimentAnalysis dspbench-applications/src/main/resources/config/sentiment-analysis.properties
```

Storm:

```bash
bin/dspbench local dspbench-storm/release/dspbench-storm-FINAL.jar com.streamer.examples.sentimentanalysis.SentimentAnalysisTask SentimentAnalysis dspbench-applications/src/main/resources/config/sentiment-analysis.properties storm.local.mode=true,metrics.output=/tmp/storm-logs
```

### Machine Outlier

Locally:

```bash
bin/dspbench local dspbench-local/release/dspbench-local-FINAL.jar com.streamer.examples.machineoutlier.MachineOutlierTask MachineOutlier dspbench-applications/src/main/resources/config/machine-outlier.properties
```

Storm:

```bash
bin/dspbench local dspbench-storm/release/dspbench-storm-FINAL.jar com.streamer.examples.machineoutlier.MachineOutlierTask MachineOutlier dspbench-applications/src/main/resources/config/machine-outlier.properties storm.local.mode=true,metrics.output=/tmp/storm-logs
```

### Log Processing

Locally:

```bash
bin/dspbench local dspbench-local/release/dspbench-local-FINAL.jar com.streamer.examples.logprocessing.LogProcessingTask LogProcessing dspbench-applications/src/main/resources/config/log-processing.properties
```

Storm:

```bash
bin/dspbench local dspbench-storm/release/dspbench-storm-FINAL.jar com.streamer.examples.logprocessing.LogProcessingTask LogProcessing dspbench-applications/src/main/resources/config/log-processing.properties storm.local.mode=true,metrics.output=/tmp/storm-logs
```

### Fraud Detection

Locally:

```bash
bin/dspbench local dspbench-local/release/dspbench-local-FINAL.jar com.streamer.examples.frauddetection.FraudDetectionTask FraudDetection dspbench-applications/src/main/resources/config/fraud-detection.properties
```

Storm:

```bash
bin/dspbench local dspbench-storm/release/dspbench-storm-FINAL.jar com.streamer.examples.frauddetection.FraudDetectionTask FraudDetection dspbench-applications/src/main/resources/config/fraud-detection.properties storm.local.mode=true,metrics.output=/tmp/storm-logs
```

### Click Analytics

Locally:

```bash
bin/dspbench local dspbench-local/release/dspbench-local-FINAL.jar com.streamer.examples.clickanalytics.ClickAnalyticsTask ClickAnalytics dspbench-applications/src/main/resources/config/click-analytics.properties
```

Storm:

```bash
bin/dspbench local dspbench-storm/release/dspbench-storm-FINAL.jar com.streamer.examples.clickanalytics.ClickAnalyticsTask ClickAnalytics dspbench-applications/src/main/resources/config/click-analytics.properties storm.local.mode=true,metrics.output=/tmp/storm-logs
```

## Loading Input Data

### Loading Data into Kafka


To start reading the dataset from a local directory `<data-dir>` into a Kafka topic (reading line by line of all files within the directory) you will need to run the following command:
```
dspbench-producer/bin/producer.sh start <properties-file> <topic> <partitions> <replicas> <data-dir>
```

The `<topic>` is the name of the topic which must already exists, as well as the number of `<partitions>` and `<replicas>` should have been already defined when creating the topic.

The `<properties-file>` should have the following properties:

```
zk.connect=localhost:2181
serializer.class=kafka.serializer.StringEncoder
producer.type=async
request.required.acks=1
statsd.prefix=streamer.producer
statsd.host=localhost
statsd.port=8125
```

The [statsD](https://github.com/statsd/statsd) is a very small daemon for aggregating metrics and can be installed locally to receive metrics from the producer.

The producer can be stopped at any time with the following command:

```
dspbench-producer/bin/producer.sh stop <topic>
```

### Loading Data into Socket

To start reading the dataset from a local directory `<data-dir>` into a local socket you will need to run the following command:
```
dspbench-producer/bin/producer.sh start <properties-file> <data-dir>
```

The `<properties-file>` should have the following properties:

```
producer.port=8080
statsd.prefix=streamer.producer
statsd.host=localhost
statsd.port=8125
```

The `producer.port` is the port where the socket will be created.
