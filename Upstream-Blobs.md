Some commands for updating upstream blobs...

**elasticsearch/elasticsearch**

    wget -qO elasticsearch-1.2.1.tar.gz https://download.elasticsearch.org/elasticsearch/elasticsearch/elasticsearch-1.2.1.tar.gz
    bosh add blob elasticsearch-1.2.1.tar.gz elasticsearch

**sonian/elasticsearch-jetty**

    wget -qO elasticsearch-jetty-1.2.1.zip https://oss-es-plugins.s3.amazonaws.com/elasticsearch-jetty/elasticsearch-jetty-1.2.1.zip
    bosh add blob elasticsearch-jetty-1.2.1.zip elasticsearch

**elasticsearch/marvel**

    wget -qO marvel-1.2.1.zip http://download.elasticsearch.org/elasticsearch/marvel/marvel-1.2.1.zip
    bosh add blob marvel-1.2.1.zip elasticsearch

**elasticsearch/kibana**

    wget -qO kibana-3.1.0.tar.gz https://download.elasticsearch.org/kibana/kibana/kibana-3.1.0.tar.gz
    bosh add blob kibana-3.1.0.tar.gz elasticsearch

**logstash/logstash**

    wget -qO logstash-1.4.1.tar.gz https://download.elasticsearch.org/logstash/logstash/logstash-1.4.1.tar.gz
    bosh add blob logstash-1.4.1.tar.gz logstash