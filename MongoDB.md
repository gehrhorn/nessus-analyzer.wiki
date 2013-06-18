# Vulnerability Scanning Over Time
Vanilla Nessus vulnerability is very good at providing you a point in time view of vulnerability scan data. It's not very good at looking at this data over time. [Nessus-analyzer](https://github.com/gehrhorn/nessus-analyzer) attempts to solve this by sending data to [MongoDB](http://www.mongodb.org/).

## Configuration
To use the "send to MongoDB" features you need to configure your ```config.yaml``` file. A ```config.yaml.example``` files is provided as a starting point.
```yaml
# Configure database environments
# Required fields are: server, port, database, collection

development:
  server:     devmongo
  port:       27017
  database:   nessus
  collection: scans

production:
  server:     mongo
  port:       27017
  database:   nessus
  collection: scans

```

## Sending data to MongoDB
On the command line you can use the ```--mongo <database>``` flag to specify one of the databases defined in ```config.yaml```. Optionally, you can tag the scan data with one or more tags. Syntax is ```--tag tag1,tag2,tag3```. Tags need to be separated by commas, with no spaces.

## Querying Data
[MongoDB](http://docs.mongodb.org/manual/core/read/) has excellent documentation on queries. Also, we have some [example queries](#) that may help get you started.

## Example
```sh
$ ./nessus-analyzer.rb -f report.nessus -m development -t web,dev
```
Sends data from the ```report.nessus``` file to the ```development``` database and tag it with ```web``` and ```dev``` tags.