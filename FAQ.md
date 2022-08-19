## Which versions of elasticsearch are supported?

Elasticvue supports the following versions of elasticsearch:

* `7.x`
* `8.x` see [Elasticsearch 8](https://github.com/cars10/elasticvue/wiki/Elasticsearch-8)

It also provides limited support for the following, outdated versions:

* `5.6`
* `6.8`

In these versions you cannot use the utility "Create twitter index and add 100 tweets" that can be used to create test data. Apart from that, most things should just work.

## Which languages are supported in elasticvue?

* English
* Chinese

## How to access a cluster that uses SSL?
[Wiki: Access clusters using SSL](https://github.com/cars10/elasticvue/wiki/Access-clusters-using-SSL)

## How to build elasticvue?

[Wiki: Building elasticvue](https://github.com/cars10/elasticvue/wiki/Building-Elasticvue)

## Is there a read-only mode?

No. Login with a user that only has `read` rights, for example by using the built-in `viewer` role. [Docs](https://www.elastic.co/guide/en/elasticsearch/reference/current/built-in-roles.html)