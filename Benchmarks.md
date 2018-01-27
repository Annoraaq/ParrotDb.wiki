# Benchmarks

## XML-based database

### First implementation
|  | Insert (1000) | Select (1000) | Update (1000) | Delete (1000) |
| -------- | -------- | -------- | -------- | -------- |
| MySQL    | 2s   | 1s   | 7s   | 2s |
| ParrotDb | 23s   | 83s   | 254s | 37s |

## Feather-based

### First implementation
|  | Insert (1000) | Select (1000) | Update (1000) | Delete (1000) |
| -------- | -------- | -------- | -------- | -------- |
| MySQL    | 2s   | 1s   | 7s   | 2s |
| ParrotDb | 9s   | 56s   | 56s | 75s |

### Buffer implementation
|  | Insert (1000) | Select (1000) | Update (1000) | Delete (1000) |
| -------- | -------- | -------- | -------- | -------- |
| MySQL    | 2s   | 1s   | 7s   | 2s |
| ParrotDb | 12s   | 2s   | 1s | 21s |


## Plots

### 1000-5000 operations
![insert](https://github.com/Annoraaq/ParrotDb/blob/master/benchmarks/1000-5000/insert.png)
![select](https://github.com/Annoraaq/ParrotDb/blob/master/benchmarks/1000-5000/select.png)
![update](https://github.com/Annoraaq/ParrotDb/blob/master/benchmarks/1000-5000/update.png)
![delete](https://github.com/Annoraaq/ParrotDb/blob/master/benchmarks/1000-5000/delete.png)