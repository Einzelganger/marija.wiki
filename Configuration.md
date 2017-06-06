## Configuration
The configuration file defines data sources and logging paths. Current valid data sources are: ```datasource.elasticsearch```, ```datasource.blockchain``` and ```datasource.twitter```. At a minimum, each datasource needs a ```type``` field.

#### Elasticsearch
An Elasticsearch resource needs the type and URL assigned, the username and password may remain empty.  

```
[datasource.elasticsearch]
type="elasticsearch"
url="http://127.0.0.1:9200/demo_index"
username="John"
password="TotallySecret"
```

#### Twitter
To find links between Twitter users, a ```consumer_key``` and ```consumer_secret``` are necessary. To post a message on Twitter an [OAuth token and secret](https://dev.twitter.com/oauth/overview/application-owner-access-tokens) are mandatory.

```
[datasource.twitter]
type="twitter"
consumer_key=""
consumer_secret=""
token=""
token_secret=""
```

#### Bitcoin
To trace Bitcoin wallet transactions, defining the type is sufficient.

```
[datasource.blockchain]
type="blockchain"
```

#### Logging
You might want to view logs at some point in time. This can be defined in the logging section.
The options for ```output``` are logging to the terminal (```stdout``` or ```stderr```), and logging to ```file```.
Valid loglevels are "debug", "info", "notice", "warning","err", "crit".


```
[[logging]]
output = "stdout"
level = "debug"
```

Bringing it all together:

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

