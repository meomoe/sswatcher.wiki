By default, all provided sizes (e.g. limits and usage data) through the **command line interface** are considered to be in gigabytes. 
```
sswatcher limit 20000 20
```
The above instruction sets the limit on port 20000 to 20 GB.

To specify another unit, append the size by the appropriate unit:
```
- B - Byte
- K/KB = 1000 B
- M/MB = 1000 KB
- G/GB = 1000 MB
- T/TB = 1000 GB
```

For example, to set data cap to 500 MB for all users:
```
sswatcher limit_all 500M
```

You can also use lower case letters to specify the units. 

You should **not** put any spaces when specifying sizes. However, you may use `_` or `,` to separate the numbers.  
The following representations ...
```
5_000  3,400  49,04,34
```
are equivalent to ...
```
5000   3400   490434
```

Imported config files should only use bytes as their units. In addition, the unit "B" should not be present in the config file.