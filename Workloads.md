
## <a id="applications"></a>Applications and Datasets

| Application Name      | Prefix | Sample Data              | Download       | Dataset
|-----------------------|--------|--------------------------|----------------|----------
| ads-analytics         | ad     | [ad-clicks.dat][13]      | [download][28] | [KDD Cup 2012][8] (12GB)
| bargain-index         | bi     | [stocks.csv][27]         | [download][29] | [Kaggle Stock Market Dataset of NASDAQ][26] (3GB), [Yahoo Finance][2], [Google Finance][3]
| click-analytics       | ca     | [click-stream.json][14]  |                | [1998 WorldCup][7] (104GB)
| fraud-detection       | fd     | [credit-card.dat][15]    |                | <generated>
| linear-road           | lr     |                          |                | <generated>
| log-processing        | lp     | [http-server.log][16]    |                | [1998 WorldCup][7] (104GB)
| machine-outlier       | mo     | [cluster-traces.csv][17] | [download][31] | [Google Cluster Traces][6] (36GB), [Alibaba Machine Usage][30] (8.4GB)
| reinforcement-learner | rl     |                          |                | <generated>
| sentiment-analysis    | sa     |                          |                | [Twitter Streaming][5]
| spam-filter           | sf     | [enron.json][18]         | [download][33] | [TREC 2007][9] (547MB, labeled)<br />[SPAM Archive][10] (~1.2GB, spam)<br />[Enron Email Dataset][11] (2.6GB, raw)<br />[Enron Spam Dataset][12] (50MB, labeled)
| spike-detection       | sd     | [sensors.dat][19]        |                | [Intel Berkeley Research Lab][4] (150MB)
| traffic-monitoring    | tm     | [taxi-traces.csv][22]    |                | [Beijing Taxi Traces][21]<br />Shapefile from: https://download.bbbike.org/osm/bbbike/
| trending-topics       | tt     |                          |                | [Twitter Streaming][5]
| voipstream            | vs     |                          |                | <generated>
| word-count            | wc     | [books.dat][20]          | [download][32] | [Project Gutenberg][1] (~8GB)
| smart-grid            | sg     | [smart-grid.csv][23]     | [download][24] | [DEBS 2014 Grand Challenge] (3.2GB)


[1]: http://www.gutenberg.org/
[2]: https://finance.yahoo.com/
[3]: https://www.google.com/finance
[4]: http://db.csail.mit.edu/labdata/labdata.html
[5]: https://dev.twitter.com/docs/api/streaming
[6]: http://code.google.com/p/googleclusterdata/
[7]: http://ita.ee.lbl.gov/html/contrib/WorldCup.html
[8]: http://www.kddcup2012.org/c/kddcup2012-track2/data
[9]: http://plg.uwaterloo.ca/~gvcormac/spam/
[10]: http://untroubled.org/spam/
[11]: http://www.cs.cmu.edu/~./enron/
[12]: http://nlp.cs.aueb.gr/software_and_datasets/Enron-Spam/index.html

[13]: data/ad-clicks.dat
[14]: data/click-stream.json
[15]: data/credit-card.dat
[16]: data/http-server.log
[17]: data/cluster-traces.csv
[18]: data/enron.json
[19]: data/sensors.dat
[20]: data/books.dat

[21]: http://anrg.usc.edu/www/downloads/
[22]: data/taxi-traces.csv
[23]: data/smart-grid.csv
[24]: https://gmap.pucrs.br/public_data/dspbench/datasets/debs-2014/debs-2014-grand-challenge.csv.gz
[25]: http://corsi.dei.polimi.it/distsys/2013-2014/projects.html

[26]: https://www.kaggle.com/jacksoncrow/stock-market-dataset

[27]: data/stocks.csv
[28]: https://gmap.pucrs.br/public_data/dspbench/datasets/ads-dataset/ads-dataset.tar.xz
[29]: https://gmap.pucrs.br/public_data/dspbench/datasets/stock-dataset/stock-dataset.tar.xz
[30]: https://github.com/alibaba/clusterdata/blob/master/cluster-trace-v2018/trace_2018.md
[31]: https://gmap.pucrs.br/public_data/dspbench/datasets/alibaba-machine-usage/machine_usage.tar.gz
[32]: https://gmap.pucrs.br/public_data/dspbench/datasets/gutenberg/gutenberg.tar.xz
[33]: https://gmap.pucrs.br/public_data/dspbench/datasets/trec-2007/trec-2007.tar.xz