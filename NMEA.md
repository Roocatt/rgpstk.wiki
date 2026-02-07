# NMEA

Library functionality for handling NMEA 0183 messages.

```c
bool   rgpstk_nmea_message_has_lat_long(const rgpstk_nmea_message_t *);
int    rgpstk_nmea_gps_get_lat_long(const rgpstk_nmea_message_t *, rgpstk_geo_coordinate_t *, rgpstk_geo_coordinate_t *);
int    rgpstk_nmea_message_load(const char *, uint8_t, rgpstk_nmea_message_t *);
void   rgpstk_nmea_message_start_end_index(const char *, int8_t, int8_t *, int8_t *);
void   rgpstk_nmea_message_free(rgpstk_nmea_message_t *);
```

## rgpstk_nmea_message_load

The `rgpstk_nmea_message_load` library function is used to parse/load a message. This function takes a `char *` pointing to a buffer with the NMEA message, and a `uint8_t` holding the length of the message. Per the NMEA 0183 spec, the message length can be up to 82. The function also requires a `rgpstk_nmea_message_t *` which points to where the parsed data must be written. Important to note that the `rgpstk_nmea_message_t *` **must** be passed to `rgpstk_nmea_message_free` otherwise this will result in a memory leak. This function returns `0` on success, or a non-zero value on failure.