elk官方的docker启动方案,读取Redis日志写入elastic

# 1.新建一个.env文件修改相关密码
```
# Project namespace (defaults to the current folder name if not set)
#COMPOSE_PROJECT_NAME=myproject

# Password for the 'elastic' user (at least 6 characters)
ELASTIC_PASSWORD=elastic123

# Password for the 'kibana_system' user (at least 6 characters)
KIBANA_PASSWORD=kibana123

# Version of Elastic products
STACK_VERSION=8.19.2

# Set the cluster name
CLUSTER_NAME=docker-cluster

# Set to 'basic' or 'trial' to automatically start the 30-day trial
LICENSE=basic
#LICENSE=trial

# Port to expose Elasticsearch HTTP API to the host
ES_PORT=9200

# Port to expose Kibana to the host
KIBANA_PORT=5601

# Increase or decrease based on the available host memory (in bytes) 1GB
ES_MEM_LIMIT=1073741824
KB_MEM_LIMIT=1073741824
LS_MEM_LIMIT=1073741824

# SAMPLE Predefined Key only to be used in POC environments
ENCRYPTION_KEY=9286c7bc-87cc-11f0-9eef-e5ae8195d2a5
```

# 2.创建logstash/pipeline目录,新建logstash.conf配置文件
```
input {
  redis {
    host => "127.0.0.1"
    port => 6379
    password => redispassword#没有密码删掉这一行
    db => 0
    data_type => "list"
    key => "elk:logs" #Redis写入的key
    codec => "json"
  }
}

filter {
  json {
    source => "message"
    target => "[@metadata][parsed]"
  }
  mutate {
    copy => {
      "[@metadata][parsed][timestamp]" => "timestamp"
      "[@metadata][parsed][level]" => "level"
      "[@metadata][parsed][message]" => "message"
      "[@metadata][parsed][context]" => "context"
    }
    remove_field => ["[@metadata][parsed]"]
  }
  date {
    match => ["timestamp", "yyyy-MM-dd HH:mm:ss", "yyyy/MM/dd HH:mm:ss", "ISO8601"]
    target => "@timestamp"
    timezone => "Asia/Shanghai"
  }
  if [message] == "" { drop {} }
  mutate { add_field => { "log_source" => "saas" } }
}

output {
  elasticsearch {
    # 关键修正1：使用ES的服务名"es01"（与docker-compose中一致）
    hosts=> "${ELASTIC_HOSTS}"
    user=> "${ELASTIC_USER}"
    # 引用环境变量中的密码（与docker-compose保持一致）
    password => "${ELASTIC_PASSWORD}"
    ssl_enabled => false
    index => "saas-logs-%{+YYYY.MM.dd}" #普通索引模式不能用logs-* 这种会走数据流模式
  }
  stdout { codec => rubydebug } #上线注释这行
}

```

# 3.运行 
`docker compose up -d`


# 4.日志写入Redis格式如下,
`LPUSH elk:logs`
```
{
    "timestamp": "2025-09-02 15:26:35",
    "level": "info",
    "message": "这个是日志格式",
    "context": []
}
```

https://github.com/elastic/elasticsearch

参考来源:
https://www.elastic.co/cn/blog/getting-started-with-the-elastic-stack-and-docker-compose/

https://github.com/elkninja/elastic-stack-docker-part-one

要注意磁盘空间否则可能会启动失败
可以通过查找以下日志
```
flood stage disk watermark
```


替代kabana的管理界面可以考虑下面这个

https://github.com/cars10/elasticvue