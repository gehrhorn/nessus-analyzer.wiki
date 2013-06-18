# Description
Nessus analyzer has the ability to display a simple statistics table. To do this you need to use the ```--show-statistics``` flag.

## Example
```sh
$ ./nessus-analyzer.rb -f report.nessus --show-statistics
 +------------------------------------------+---------------+
 |                   SCAN TITLE GOES HERE                   |
 +------------------------------------------+---------------+
 | Total hosts                              |           826 |
 | High severity issues                     |          1547 |
 | Medium severity issues                   |          7475 |
 | Low severity isseus                      |          1576 |
 +------------------------------------------+---------------+
 | CVSS / host                              |         58.67 |
 | Ports / host                             |         12.00 |
 | % Hosts with a high severity issue       |        88.01% |
 | Events per host                          |         12.83 |
 +------------------------------------------+---------------+
```
### [Home, James!](https://github.com/gehrhorn/nessus-analyzer/wiki)