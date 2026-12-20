# asl-say

## NAME
`asl-say` - Cause Asterisk to speak

## SYNOPSIS
Usage: 

```
/usr/bin/asl-say -n <node> -w ( date | time | time24 | datetime | datetime24 | ip4 | ip6 )
```

Required arguments:

`-n <node>`: node number

`-w`: speak what from the list of options

`date`: the current date

`time`: the current time

`time24`: the current time in 24-hour format

`datetime`: the current date and time

`datetime24`: the current date and time, with the time in 24-hour format

`ip4`: the first IPv4 address of the system

`ip6`: the first global-scope IPv6 of the system

## DESCRIPTION
`asl-say` will speak one of the above things on the node specified with `-n` as directed by `-w`.

## EXAMPLE
`asl-say -n 1999 -w time` will speak the current time on node 1999.

## BUGS
Report bugs to https://github.com/AllStarLink/ASL3/issues

## COPYRIGHT
Copyright (C) 2025 Jason McCormick and AllStarLink under the terms of the AGPL v3.