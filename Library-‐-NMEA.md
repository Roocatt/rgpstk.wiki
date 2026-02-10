Library functionality for handling NMEA 0183 messages.

```c
double	rgpstk_nmea_dm2d(double);
int	rgpstk_nmea_checksum_calculate(const char *, uint8_t, uint8_t *);

bool	rgpstk_nmea_message_has_lat_long(const rgpstk_nmea_message_t *);
int	rgpstk_nmea_message_lat_long(const rgpstk_nmea_message_t *, rgpstk_geo_coordinate_t *, rgpstk_geo_coordinate_t *);
int	rgpstk_nmea_gga_lat_long(const rgpstk_nmea_message_t *, rgpstk_geo_coordinate_t *, rgpstk_geo_coordinate_t *);
int	rgpstk_nmea_gll_lat_long(const rgpstk_nmea_message_t *, rgpstk_geo_coordinate_t *, rgpstk_geo_coordinate_t *);

int	rgpstk_nmea_gsv(const rgpstk_nmea_message_t *, rgpstk_nmea_gsv_t *);
int	rgpstk_nmea_gsv_sv(const rgpstk_nmea_message_t *, const rgpstk_nmea_gsv_t *, uint8_t, rgpstk_nmea_gsv_sv_t *);

int	rgpstk_nmea_message_load(const char *, uint8_t, rgpstk_nmea_message_t *);
void	rgpstk_nmea_message_free(rgpstk_nmea_message_t *);

```

# Loading/Parsing Messages

## rgpstk_nmea_message_load

The `rgpstk_nmea_message_load` library function is used to parse/load a message. This function takes a `char *` pointing to a buffer with the NMEA message, and a `uint8_t` holding the length of the message. Per the NMEA 0183 spec, the message length can be up to 82. The function also requires a `rgpstk_nmea_message_t *` which points to where the parsed data must be written. Important to note that the `rgpstk_nmea_message_t *` **must** be passed to `rgpstk_nmea_message_free` otherwise this will result in a memory leak. This function returns `0` on success, or a non-zero value on failure.

## rgpstk_nmea_message_free

Free any allocated memory held within a `rgpstk_nmea_message_t`. The `rgpstk_nmea_message_load` does not allocate memory for a `rgpstk_nmea_message_t` itself, only for fields within it. As such the `free(void *)` function in `stdlib.h` shouldn't be used on a `rgpstk_nmea_message_t` itself (unless you allocated the memory in which it resides with `malloc` or a similar function).

# Conversions and Calculations

## rgpstk_nmea_checksum_calculate

`rgpstk_checksum_calculate` is used to calculate an NMEA checksum.

## rgpstk_nmea_dm2d

For converting the NMEA coordinate format of degrees and minutes (`dddmm.mmmm` where `d` is degrees and `m` is minutes) to just degrees.

# 'GGA' and 'GLL' Sentences

## rgpstk_nmea_message_has_lat_long

Check if a message holds latitude and longitude data.

## rgpstk_nmea_message_lat_long

Generic latitude and longitude retrieval function. This will delegate to the appropriate specific retrieval function.

## rgpstk_nmea_gga_lat_long

Retrieve latitude and longitude from a GGA NMEA 0183 message.

## rgpstk_nmea_gll_lat_long

Retrieve latitude and longitude from a GGA NMEA 0183 message.