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
bin/streamer local dspbench-local/release/dspbench-local-FINAL.jar com.streamer.examples.wordcount.WordCountTask WordCount dspbench-applications/src/main/resources/config/word-count.properties
```

Storm:

```bash
bin/streamer local dspbench-storm/release/dspbench-storm-FINAL.jar com.streamer.examples.wordcount.WordCountTask WordCount dspbench-applications/src/main/resources/config/word-count.properties storm.local.mode=true,metrics.output=/tmp/storm-logs
```

### Trending Topics

Locally:

```bash
bin/streamer local dspbench-local/release/dspbench-local-FINAL.jar com.streamer.examples.trendingtopics.TrendingTopicsTask TrendingTopics dspbench-applications/src/main/resources/config/trending-topics.properties
```

Storm:

```bash
bin/streamer local dspbench-storm/release/dspbench-storm-FINAL.jar com.streamer.examples.trendingtopics.TrendingTopicsTask TrendingTopics dspbench-applications/src/main/resources/config/trending-topics.properties storm.local.mode=true,metrics.output=/tmp/storm-logs
```

### Trending Topics

Locally:

```bash
bin/streamer local dspbench-local/release/dspbench-local-FINAL.jar com.streamer.examples.trendingtopics.TrendingTopicsTask TrendingTopics dspbench-applications/src/main/resources/config/trending-topics.properties
```

Storm:

```bash
bin/streamer local dspbench-storm/release/dspbench-storm-FINAL.jar com.streamer.examples.trendingtopics.TrendingTopicsTask TrendingTopics dspbench-applications/src/main/resources/config/trending-topics.properties storm.local.mode=true,metrics.output=/tmp/storm-logs
```

### Spike Detection

Locally:

```bash
bin/streamer local dspbench-local/release/dspbench-local-FINAL.jar com.streamer.examples.spikedetection.SpikeDetectionTask SpikeDetection dspbench-applications/src/main/resources/config/spike-detection.properties
```

Storm:

```bash
bin/streamer local dspbench-storm/release/dspbench-storm-FINAL.jar com.streamer.examples.spikedetection.SpikeDetectionTask SpikeDetection dspbench-applications/src/main/resources/config/spike-detection.properties storm.local.mode=true,metrics.output=/tmp/storm-logs
```

### Spam Filter

Locally:

```bash
bin/streamer local dspbench-local/release/dspbench-local-FINAL.jar com.streamer.examples.spamfilter.SpamFilterTask SpamFilter dspbench-applications/src/main/resources/config/spam-filter.properties
```

Storm:

```bash
bin/streamer local dspbench-storm/release/dspbench-storm-FINAL.jar com.streamer.examples.spamfilter.SpamFilterTask SpamFilter dspbench-applications/src/main/resources/config/spam-filter.properties storm.local.mode=true,metrics.output=/tmp/storm-logs
```

### Sentiment Analysis

Locally:

```bash
bin/streamer local dspbench-local/release/dspbench-local-FINAL.jar com.streamer.examples.sentimentanalysis.SentimentAnalysisTask SentimentAnalysis dspbench-applications/src/main/resources/config/sentiment-analysis.properties
```

Storm:

```bash
bin/streamer local dspbench-storm/release/dspbench-storm-FINAL.jar com.streamer.examples.sentimentanalysis.SentimentAnalysisTask SentimentAnalysis dspbench-applications/src/main/resources/config/sentiment-analysis.properties storm.local.mode=true,metrics.output=/tmp/storm-logs
```

### Machine Outlier

Locally:

```bash
bin/streamer local dspbench-local/release/dspbench-local-FINAL.jar com.streamer.examples.machineoutlier.MachineOutlierTask MachineOutlier dspbench-applications/src/main/resources/config/machine-outlier.properties
```

Storm:

```bash
bin/streamer local dspbench-storm/release/dspbench-storm-FINAL.jar com.streamer.examples.machineoutlier.MachineOutlierTask MachineOutlier dspbench-applications/src/main/resources/config/machine-outlier.properties storm.local.mode=true,metrics.output=/tmp/storm-logs
```

### Log Processing

Locally:

```bash
bin/streamer local dspbench-local/release/dspbench-local-FINAL.jar com.streamer.examples.logprocessing.LogProcessingTask LogProcessing dspbench-applications/src/main/resources/config/log-processing.properties
```

Storm:

```bash
bin/streamer local dspbench-storm/release/dspbench-storm-FINAL.jar com.streamer.examples.logprocessing.LogProcessingTask LogProcessing dspbench-applications/src/main/resources/config/log-processing.properties storm.local.mode=true,metrics.output=/tmp/storm-logs
```

### Fraud Detection

Locally:

```bash
bin/streamer local dspbench-local/release/dspbench-local-FINAL.jar com.streamer.examples.frauddetection.FraudDetectionTask FraudDetection dspbench-applications/src/main/resources/config/fraud-detection.properties
```

Storm:

```bash
bin/streamer local dspbench-storm/release/dspbench-storm-FINAL.jar com.streamer.examples.frauddetection.FraudDetectionTask FraudDetection dspbench-applications/src/main/resources/config/fraud-detection.properties storm.local.mode=true,metrics.output=/tmp/storm-logs
```

### Click Analytics

Locally:

```bash
bin/streamer local dspbench-local/release/dspbench-local-FINAL.jar com.streamer.examples.clickanalytics.ClickAnalyticsTask ClickAnalytics dspbench-applications/src/main/resources/config/click-analytics.properties
```

Storm:

```bash
bin/streamer local dspbench-storm/release/dspbench-storm-FINAL.jar com.streamer.examples.clickanalytics.ClickAnalyticsTask ClickAnalytics dspbench-applications/src/main/resources/config/click-analytics.properties storm.local.mode=true,metrics.output=/tmp/storm-logs
```