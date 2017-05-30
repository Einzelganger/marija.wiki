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

Each datasource needs at least a type field.
The current valid sources are: 

