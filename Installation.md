### Using Docker

```
$ docker pull marija/marija
$ docker run -d -p 8080:8080 --name marija marija/marija
```

### Installation from source
Marija depends on Golang version 1.7 or higher. If you do not have a working Golang environment setup or are using an older version, please follow [Golang Installation Guide](https://golang.org/doc/install).
Elasticsearch is also 

Installing Marija is easy.

```
$ go get github.com/dutchcoders/marija
```

### Installation using Homebrew (macOS)

```
$ brew tap dutchcoders/homebrew-marija
$ brew install marija
```

### Running Marija
First, add your data sources to config.toml. To be able to use Elasticsearch as a datasource it should be installed, but Bitcoin and Twitter searches work out of the box. 
When finished, run the application by simply invoking ```marija```.
Optionally specify the configuration file with the parameter ```--config config.toml```. Open http://127.0.0.1:8080 in your browser to view the application.
		
## Enabling Data Sources
 Take the following steps in the configuration window in the application:

* enable the data sources by clicking on the eye icon next to the source.
* click the refresh icon of the FIELDS section to display the list of available fields for that datasource
* add the fields you want to use as nodes in the overview
* additionally you can add the date field you want to use for the histogram
* and add some normalizations (e.g. removing part of the identifier) using regular expressions

You're all set up now, just type your queries and start exploring your data in the mesh. 

For detailed information, the nodes in the mesh can be selected, which adds them to the Node window on the right-hand side of the screen. When selecting one or more nodes, the table view below can be opened. The data itself is displayed here, and columns can be added to the view. 
