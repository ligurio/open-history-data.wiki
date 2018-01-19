- https://wiby.me/about.html
- https://www.monkey.org/~provos/crawl/
- http://www.aosabook.org/en/500L/a-web-crawler-with-asyncio-coroutines.html

## Setup custom web-search

* [Apache Solr + Nutch](solrnutch)
* [Xapian](xapian)

### Web-crawlers

- Solr 5+ DOES in fact now do web crawling! http://lucene.apache.org/solr/
- Nutch - http://lucene.apache.org/nutch/
- Websphinx - http://www.cs.cmu.edu/~rcm/websphinx/
- JSpider - http://j-spider.sourceforge.net/
- Heritrix - http://crawler.archive.org/
- Web-archive https://webarchive.jira.com/wiki/spaces/Heritrix/overview
- http://www.crawl-anywhere.com/

- [Simple web crawler](https://gist.github.com/debrice/a34563fb078d9d2d15e8)

### Sphinx

- wget as a crawler and sphinx as search engine https://www.ivinco.com/blog/using-wget-as-a-simple-web-crawler-for-sphinx-search-engine/

```
$ pkg_add postgresql-server
$ wget -c http://sphinxsearch.com/files/sphinx-2.2.10-release.tar.gz
$ tar xzvf sphinx-2.2.10-release.tar.gz
$ cd sphinx-2.2.10-release
$ ./configure --with-pgsql --with-pgsql-includes=/usr/local/include/postgesql/server/ --with-pgsql-libs=/usr/local/lib/postgresql/
$ make install
/usr/local/bin/searchd -h
```