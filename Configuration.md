## Configuration
The configuration file defines data sources and logging paths.

```
# $GOPATH/src/github.com/dutchcoders/marija/
#[datasource]

#[datasource.elasticsearch]
#type="elasticsearch"
#url="http://127.0.0.1:9200/demo_index"
#username=
#password=

[datasource.twitter]
type="twitter"
consumer_key=""
consumer_secret=""
token=""
token_secret=""

[datasource.blockchain]
type="blockchain"

[[logging]]
output = "stdout"
level = "debug"
```

The current valid datasources are: ```datasource.elasticsearch```, ```datasource.blockchain``` and ```datasource.twitter```. At a minimum, each datasource needs a ```type``` field.
* An Elasticsearch resource also needs a URL defined, the username and password may remain empty.  
* For Twitter, a ```consumer_key``` and ```consumer_secret``` are needed and for posting a message an [OAuth token and secret](https://dev.twitter.com/oauth/overview/application-owner-access-tokens)
* For tracing Bitcoin transactions, defining the type  


