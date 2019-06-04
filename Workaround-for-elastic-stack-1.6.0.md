elastic-stack 1.6.0 is broken.

We can patch the tgz file changing these files:

**Kibana values.yaml**

In `elastic-stack/charts/kibana/values.yaml`, change `elasticsearch.url`:

```
files:
  kibana.yml:
    ## Default Kibana configuration from kibana-docker.
    server.name: kibana
    server.host: "0"
    elasticsearch.url: http://elasticsearch-client:9200
```

by this:

```
files:
  kibana.yml:
    ## Default Kibana configuration from kibana-docker.
    server.name: kibana
    server.host: "0"
    elasticsearch.url: http://tfm-almacar-elasticsearch-client:9200
```

**Logstash values.yaml**

In `elastic-stack/charts/logstash/values.yaml`, change the default `host` of `elasticsearch`:

```
elasticsearch:
  host: elasticsearch-client.default.svc.cluster.local
  port: 9200
```

by this:

```
elasticsearch:
  host: tfm-almacar-elasticsearch-client
  port: 9200
```