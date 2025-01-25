## Which versions of elasticsearch are supported?

Elasticvue always has full support for the two latest major versions of elasticsearch. Currently this means `8.x`, `7.x`. 
Older versions of elasticsearch also work, but because of missing APIs not all features of elasticvue might be fully supported.

## Which languages are supported in elasticvue?

* English
* Chinese
* French
* Russian

## How to access a cluster that uses SSL?
[Wiki: Access clusters using SSL](https://github.com/cars10/elasticvue/wiki/Access-clusters-using-SSL)

## How to build elasticvue?

[Wiki: Building elasticvue](https://github.com/cars10/elasticvue/wiki/Building-Elasticvue)

## Is there a read-only mode?

No. Login with a user that only has `read` rights, for example by using the built-in `viewer` role. [Docs](https://www.elastic.co/guide/en/elasticsearch/reference/current/built-in-roles.html)