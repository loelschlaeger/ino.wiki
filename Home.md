## The ino object

Default structure:
```
List of 4
  $ f             : NA
  $ data          : NA
  $ optimizer     : NA
  $ optimizations : NA
```

General structure:
```
List of 4
  $ f             : List of 3
                      $ f    : function
                      $ npar : integer
                      $ add  : List
  $ data          : List
                      $ [[1]] : data.frame or matrix
                      $ ...
  $ optimizer     : List
                      $ [[1]] : optimizer
                                  $ fun  : function
                                  $ args : List
                                  $ out  : List of 2
                                             $ value    : character
                                             $ estimate : character
                      $ ...
  $ optimizations : List
                      $ [[1]] : List of 3
                                  $ strategy : character
                                  $ res      : List
                                  $ time     : difftime
                      $ ...
```

## The specification functions

## The strategies

## The evaluations