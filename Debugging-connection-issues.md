Please try the following steps if you have trouble connecting to your cluster:

## 1. Check if you can connect to your cluster on the commandline

Try to `curl` your cluster directly, for example

```bash
# curl an unprotected cluster
curl -X GET "http://localhost:9200"

# curl a cluster that uses ssl
curl -k -X GET "https://localhost:9200"

# curl a cluster that uses authorization
```  