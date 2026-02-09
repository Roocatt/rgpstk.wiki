# Tools

## nmea_checksum

A tool which can be used to validate or calculate NMEA 0183 checksums. Simply pass it the arguments 'calc' or 'valid' based on desired functionality, and the message to validate. See the example below.

```
roos@Roos-MacBook-Pro:rgpstk> ./build/rgpstk_nmea_checksum valid "\$GPGGA,092750.000,5321.6802,N,00630.3372,W,1,8,1.03,61.7,M,55.2,M,,*78"
FAIL
roos@Roos-MacBook-Pro:rgpstk> ./build/rgpstk_nmea_checksum valid "\$GPGGA,092750.000,5321.6802,N,00630.3372,W,1,8,1.03,61.7,M,55.2,M,,*76"                               
OK
roos@Roos-MacBook-Pro:rgpstk> ./build/rgpstk_nmea_checksum calc "\$GPGGA,092750.000,5321.6802,N,00630.3372,W,1,8,1.03,61.7,M,55.2,M,,*"    
76
```

## nmea_parser

A command line tool for parsing NMEA 0183 data.