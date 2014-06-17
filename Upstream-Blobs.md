Some commands for updating upstream blobs...

**elasticsearch/elasticsearch**

    wget https://download.elasticsearch.org/elasticsearch/elasticsearch/elasticsearch-1.2.1.tar.gz
    bosh add blob elasticsearch-1.2.1.tar.gz elasticsearch

**sonian/elasticsearch-jetty**

    wget https://oss-es-plugins.s3.amazonaws.com/elasticsearch-jetty/elasticsearch-jetty-1.2.1.zip
    bosh add blob elasticsearch-jetty-1.2.1.zip elasticsearch

**elasticsearch/marvel**

    wget http://download.elasticsearch.org/elasticsearch/marvel/marvel-1.2.1.zip
    bosh add blob marvel-1.2.1.zip elasticsearch

**elasticsearch/kibana**

    wget https://download.elasticsearch.org/kibana/kibana/kibana-3.1.0.tar.gz
    bosh add blob kibana-3.1.0.tar.gz elasticsearch

**logstash/logstash**

    wget https://download.elasticsearch.org/logstash/logstash/logstash-1.4.1.tar.gz
    bosh add blob logstash-1.4.1.tar.gz logstash

**logstash/logstash-contrib**

    wget http://download.elasticsearch.org/logstash/logstash/logstash-contrib-1.4.1.tar.gz
    bosh add blob logstash-contrib-1.4.1.tar.gz logstash