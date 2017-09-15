## Setup custom web-search

- ```apt-get install default-jdk default-jre ant```
- ```export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64/jre/bin/```
- Setup [Solr](https://lucene.apache.org/solr/)
  - Download http://www.us.apache.org/dist/lucene/solr/6.0.1/
  - ```tar xzf solr-6.0.1.tgz solr-6.0.1/bin/install_solr_service.sh --strip-components=2```
  - ```sudo ./install_solr_service.sh solr-6.0.1.tgz```
  - ```service solr status```
  - ```sudo su - solr -c "/opt/solr/bin/solr create -c gettingstarted -n data_driven_schema_configs"```
  - Open http://192.168.1.100:8983/solr/
- Setup [Nutch](https://nutch.apache.org/) - https://wiki.apache.org/nutch/NutchTutorial
  - ```export ANT_OPTS="-Dhttp.proxyHost=proxy -Dhttp.proxyPort=8080"``` https://ant.apache.org/manual/proxy.html
  - ant
- Set up your nutch-site.xml:
```
<property>
 <name>http.agent.name</name>
 <value>MyBot</value>
 <description>MUST NOT be empty. The advertised version will have Nutch appended.</description>
</property>
<property>
 <name>http.robots.agents</name>
 <value>MyBot,*</value>
 <description>The agent strings we'll look for in robots.txt files,
 comma-separated, in decreasing order of precedence. You should
 put the value of http.agent.name as the first agent name, and keep the
 default * at the end of the list. E.g.: BlurflDev,Blurfl,*. If you don't, your logfile will be full of warnings.
 </description>
</property>
<property>
 <name>fetcher.store.content</name>
 <value>true</value>
 <description>If true, fetcher will store content. Helpful on the getting-started stage, as you can recover failed steps, but may cause performance problems on larger crawls.</description>
</property>

<property>
 <name>fetcher.max.crawl.delay</name>
 <value>-1</value>
 <description>
 If the Crawl-Delay in robots.txt is set to greater than this value (in
 seconds) then the fetcher will skip this page, generating an error report. If set to -1 the fetcher will never skip such pages and will wait the amount of time retrieved from robots.txt Crawl-Delay, however long that might be.
 </description>
</property>

<!-- Applicable plugins-->
 <property>
 <name>plugin.includes</name>
 <value>protocol-http|urlfilter-regex|parse-(html|tika|metatags)|index-(basic|anchor|metadata)|query-(basic|site|url)|response-(json|xml)|summary-basic|scoring-opic|indexer-solr|urlnormalizer-(pass|regex|basic)</value>
<description> At the very least, I needed to add the parse-html, urlfilter-regex, and the indexer-solr.
</description>
 </property>
```
- Set your regex_urlfilter.xml. The regex_urlfilter.xml defines a set of include and exclude rules, which evaluates which urls from the crawldb will be fetched and indexed. The format of the rules is:
```
```
- Crawling: ```bin/crawl urls/ testCrawl/ http://127.0.0.1:8888/solr/yourcore 1```
- Validate: ```http://127.0.0.1:12888/solr/test/select?q=*%3A*&wt=json&indent=true```

### Helpful documents

- http://opensourceconnections.com/blog/2014/05/24/crawling-with-nutch/
- https://wiki.apache.org/nutch/NutchTutorial
- https://cwiki.apache.org/confluence/display/solr/Running+Solr
- https://cwiki.apache.org/confluence/display/solr/Taking+Solr+to+Production

### Web-crawlers

- Solr 5+ DOES in fact now do web crawling! http://lucene.apache.org/solr/
- Nutch - http://lucene.apache.org/nutch/
- Websphinx - http://www.cs.cmu.edu/~rcm/websphinx/
- JSpider - http://j-spider.sourceforge.net/
- Heritrix - http://crawler.archive.org/
- Web-archive https://webarchive.jira.com/wiki/spaces/Heritrix/overview
- http://www.crawl-anywhere.com/