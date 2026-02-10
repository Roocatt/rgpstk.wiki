A guide to using the RGPSTK library.

# Building

```sh
# Generate build files with CMake
# Optional: Add -DUSE_PICO_LIB=1 to target the Raspberry Pi Pico. See the
# `Raspberry Pi Pico` section for details.
cmake .

# Build
make

# Optional: run tests
make test

# Install library
make install
```

# Raspberry Pi Pico

Compiling RGPSTK for Raspberry Pi Pico can be done easily if `-DUSE_PICO_LIB=1` is passed to CMake when going to build the project. If CMake was run with that argument, then `make` will create `librgpstk_pico.a` in the `build` directory. You can then add the `lib` directory to the include path and static link against `librgpstk_pico.a` in your Pico project. As the project is under a BSD-style licence and not under a copyleft licence like GPL, there are no licensing implications to static linking.

An example `CMakeLists.txt` snippet for your Pico project:

```cmake
# Assuming `${PROJECT_NAME}` is your target name, and an environment variable `$RGPSTK_PATH` is
# set to a copy of the RGPSTK repo, and that `librgpstk_pico.a` has been built.
target_include_directories(${PROJECT_NAME} PRIVATE $ENV{RGPSTK_PATH}/lib)
target_link_directories(${PROJECT_NAME} PRIVATE $ENV{RGPSTK_PATH}/build)
target_link_libraries(${PROJECT_NAME} pico_stdlib rgpstk_pico)
```

# Geography

```c
double	rgpstk_geo_calculate_distance(const rgpstk_geo_coordinate_t *, const rgpstk_geo_coordinate_t *,
   const rgpstk_geo_coordinate_t *, const rgpstk_geo_coordinate_t *);
double	rgpstk_geo_calculate_distance_haversine(const rgpstk_geo_coordinate_t *, const rgpstk_geo_coordinate_t *,
   const rgpstk_geo_coordinate_t *, const rgpstk_geo_coordinate_t *);
double	rgpstk_geo_calculate_distance_spherical_law_of_cosines(const rgpstk_geo_coordinate_t *,
    const rgpstk_geo_coordinate_t *, const rgpstk_geo_coordinate_t *, const rgpstk_geo_coordinate_t *);

bool	rgpstk_geo_is_direction(uint8_t);
bool	rgpstk_geo_direction_is_lat(rgpstk_geo_direction_t);
bool	rgpstk_geo_direction_is_long(rgpstk_geo_direction_t);
```

## Distance Calculation

There are multiple library functions available for calculating geographical distance. All take the same arguments of four `rgpstk_geo_coordinate_t`s (defined below) for point A latitude, point A longitude, point B latitude, point B longitude. They also all  return a `double` representing the distance in metres. The specifics of each are all defined below, though for most purposes `rgpstk_geo_calculate_distance` is the function to use.

```c
typedef struct {
	double degrees; /* The degrees associated with the coordinate part. */
	rgpstk_geo_direction_t direction; /* the direction per the following enum */
} rgpstk_geo_coordinate_t;

typedef enum {
	RGPSTK_GEO_DIR_UNKNOWN = '\0',
	RGPSTK_GEO_DIR_NORTH = 'N',
	RGPSTK_GEO_DIR_SOUTH = 'S',
	RGPSTK_GEO_DIR_EAST = 'E',
	RGPSTK_GEO_DIR_WEST = 'W',
} rgpstk_geo_direction_t;

{ /* Example for the latitude portion of 3953.88008971 N, 10506.75318910 W */
    .degrees = 3953.88008971,
    .direction = RGPSTK_GEO_DIR_NORTH
}
```

### rgpstk_geo_calculate_distance

The `rgpstk_geo_calculate_distance` function is used to calculate a distance between two positions using Vincenty's formulae. This is the most accurate distance calculation function provided, and it is the recommended approach. This is the only one of the functions provided for the purpose that does not assume a perfectly spherical earth, contributing to the accuracy advantage.

### rgpstk_geo_calculate_distance_haversine

The `rgpstk_geo_calculate_distance_haversine` function will calculate the distance using the haversine formula. This equation assumes a perfectly spherical earth which decreases its accuracy.

### rgpstk_geo_calculate_distance_spherical_law_of_cosines

The `rgpstk_geo_calculate_distance_spherical_law_of_cosines` function will calculate distance using the spherical law of cosines. This is a simpler calculation compared to the other, though it is less precise. In general, this is not recommended even if the lower precision is not an issue and you should use `rgpstk_geo_calculate_distance_haversine` instead (or `rgpstk_geo_calculate_distance` for more precise calculation). This equation assumes a perfectly spherical earth which contributes to its inaccuracy.

# NMEA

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

## Loading/Parsing Messages

### rgpstk_nmea_message_load

The `rgpstk_nmea_message_load` library function is used to parse/load a message. This function takes a `char *` pointing to a buffer with the NMEA message, and a `uint8_t` holding the length of the message. Per the NMEA 0183 spec, the message length can be up to 82. The function also requires a `rgpstk_nmea_message_t *` which points to where the parsed data must be written. Important to note that the `rgpstk_nmea_message_t *` **must** be passed to `rgpstk_nmea_message_free` otherwise this will result in a memory leak. This function returns `0` on success, or a non-zero value on failure.

### rgpstk_nmea_message_free

Free any allocated memory held within a `rgpstk_nmea_message_t`. The `rgpstk_nmea_message_load` does not allocate memory for a `rgpstk_nmea_message_t` itself, only for fields within it. As such the `free(void *)` function in `stdlib.h` shouldn't be used on a `rgpstk_nmea_message_t` itself (unless you allocated the memory in which it resides with `malloc` or a similar function).

## Conversions and Calculations

### rgpstk_nmea_checksum_calculate

`rgpstk_checksum_calculate` is used to calculate an NMEA checksum.

### rgpstk_nmea_dm2d

For converting the NMEA coordinate format of degrees and minutes (`dddmm.mmmm` where `d` is degrees and `m` is minutes) to just degrees.

## 'GGA' and 'GLL' Sentences

### rgpstk_nmea_message_has_lat_long

Check if a message holds latitude and longitude data.

### rgpstk_nmea_message_lat_long

Generic latitude and longitude retrieval function. This will delegate to the appropriate specific retrieval function.

### rgpstk_nmea_gga_lat_long

Retrieve latitude and longitude from a GGA NMEA 0183 message.

### rgpstk_nmea_gll_lat_long

Retrieve latitude and longitude from a GGA NMEA 0183 message.