With version 3.9.0 of McJobs you can configure that all players will be lost the jobs automatic on a specificed time.

You are free to configure it by every x seconds or on specified second,minute,hour, day of week or day of month.


Some examples for the configuration:
`"timers.reset-every: 86400" leave the jobs all 24 hours`
`"timers.reset-every:`
`- '6 dow,0 h,0 m,0 s'`
`- '1 dow,6 h,0 m,0 s'" This leave the jobs on Saturday at 0 o'clock and Monday at 6 o'clock`

    dow/dayofweek = Day of the Week ( Sunday 0 => Saturday 6 )
    d/day = Day of Month ( 1 - 31 is the number higher as the month has days, it set it to the last day of the month )
    h/hour = Hour of the day ( 0 - 23 )
    m/min/minute = Minute of the Hour ( 0 - 59 )
    s/sec/second = Second of the Minute ( 0 - 59 )
