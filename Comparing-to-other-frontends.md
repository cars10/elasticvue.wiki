This is a list of some similar tools with some pros and cons to compare them to elasticvue. Please open an issue if you think an important tool or point is missing (or wrong).

## [elasticsearch-head](https://github.com/mobz/elasticsearch-head)

pros 

* lightweight
* great query builder

cons

* seems to be unmaintained
* no pagination or sort functionality while browsing data
* no error handling or information to help users
* not all installation methods working for newest version of elasticsearch (docker image for example)


## [dejavu](https://github.com/appbaseio/dejavu)

pros

* maintained
* import/export of data
* great query builder and filter options
* shows your documents in a table

cons

* does only provide functionality for browsing data (one index at a time?), nothing more
* no error handling or information to help users


## [kibana](https://www.elastic.co/de/products/kibana)

pros

* official client by elastic
* integration with elasticsearch services
* does way more then showing your data (for example analytics and cluster management)

cons

* very complex and (in my experience) hard to use
* cannot show your documents in a table (as far as i know)

## [cerebro](https://github.com/lmenezes/cerebro)

pros

* great ui
* cluster oriented: offers everything you need to manage your cluster settings

cons

* no easy way to browse your documents (only offers manual rest calls, no table views)
* java dependency


## elasticvue

Elasticvue tries to solve most of the *cons* mentioned above. Namely:

* Elasticvue is "document oriented" rather then "cluster oriented":
  * You can browse your documents in a table
  * It has all features needed to browse a big dataset (pagination, sorting, filtering, sticky table headers, ..)
* It is actively maintained and all deployment methods work with the latest versions of elasticsearch
* It tries to be as small as possible. (the chrome extension for example is < 1mb, docker image is half the size of dejavu)
* It handles errors and shows help and explanation for users, making it easier to use.
* It also shows basic cluster information and provides an interface to run any custom query against your cluster
* Dark and light theme