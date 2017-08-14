## Changelog

The following represents the [code changes](https://github.com/AhmadFCheema/openshift-elasticsearch-cartridge/compare/master...elasticsearch-5.2.2) that were made from OpenShift ElasticSearch cartridge for ES [v5.2.2](https://github.com/AhmadFCheema/openshift-elasticsearch-cartridge/tree/elasticsearch-5.2.2).

* *env/ELASTICSEARCH_VERSION*; *metadata/manifest.yml*; usr/bin/elasticsearch.in.sh - Updated Elasticsearch version from `5.2.2` to `5.3.2`.
* *template/plugins.txt* - Updated plugin versions and URLs for commented out example plugins corresponding to newer Elasticsearch version.
* *usr/bin/elasticsearch*, *usr/bin/config/log4j2.properties* - Replaced with the newer (slightly changed) versions from Elasticsearch core.
* *usr/lib*, *usr/modules* - Replaced all contents of these directories with the ones from Elasticsearch core.
* *usr/NOTICE.txt*, *usr\README.textile* - Replaced with the ones from Elasticsearch core.
* */LICENSE* - Replaced with LICENSE.txt from Elasticsearch core.