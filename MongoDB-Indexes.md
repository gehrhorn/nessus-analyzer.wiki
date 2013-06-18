# Description
MongoDB has better [guidance](http://docs.mongodb.org/manual/applications/indexes/) than I do on indexing strategies. The big takeaway is that **your indexes need to support the queries you run**. When I query Nessus scan data I'm generally looking for only a few things:
* [IP address](https://github.com/gehrhorn/nessus-analyzer/wiki/MongoDB-Indexes#index-on-ip-address)
* [Hostname](https://github.com/gehrhorn/nessus-analyzer/wiki/MongoDB-Indexes#index-on-hostname)
* [Operating System](https://github.com/gehrhorn/nessus-analyzer/wiki/MongoDB-Indexes#index-on-operating-system)
* [Scan Date](https://github.com/gehrhorn/nessus-analyzer/wiki/MongoDB-Indexes#index-on-scanned_on)
* [CVE](https://github.com/gehrhorn/nessus-analyzer/wiki/MongoDB-Indexes#index-on-severity)
* [Severity](https://github.com/gehrhorn/nessus-analyzer/wiki/MongoDB-Indexes#index-on-severity)

## Indexes
### Index on IP address
```javascript
db.scans.ensureIndex( { "ip": 1 } )[
```
### Index on Hostname
```javascript
db.scans.ensureIndex( { "hostname": 1 } );
```
### Index on Operating System
```javascript
db.scans.ensureIndex( { "os_name": 1 } );
```
### Index on "scanned_on"
```javascript
db.scans.ensureIndex( { "scanned_on": -1 } );
```
The -1 creates the index in reverse order. This is a single-key index, so MongoDB can traverse it in either direction. In this case -1 has no effect. Nevertheless, it feels right.

## Multikey Indexes
The commands below create [multikey indexes](http://docs.mongodb.org/manual/core/indexes/#multikey-indexes). These will be larger than single key indexes, but will drastically improve read queries that are of the ilk: "Show me all systems that exhibit event element *X*".
### Index on [CVE](http://cve.mitre.org/)
```javascript
db.scans.ensureIndex( {"events.cve": 1} );
```
This makes a [Multikey Index](http://docs.mongodb.org/manual/core/indexes/#multikey-indexes) on the CVE field of the events array. , but if you query on plugin ID (show me all systems that were scanned with CVE *x*).
### Index on Severity
```javascript
db.scans.ensureIndex( {"events.severity": 1} );
```