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

# Distance Calculation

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

## rgpstk_geo_calculate_distance

The `rgpstk_geo_calculate_distance` function is used to calculate a distance between two positions using Vincenty's formulae. This is the most accurate distance calculation function provided, and it is the recommended approach. This is the only one of the functions provided for the purpose that does not assume a perfectly spherical earth, contributing to the accuracy advantage.

## rgpstk_geo_calculate_distance_haversine

The `rgpstk_geo_calculate_distance_haversine` function will calculate the distance using the haversine formula. This equation assumes a perfectly spherical earth which decreases its accuracy.

## rgpstk_geo_calculate_distance_spherical_law_of_cosines

The `rgpstk_geo_calculate_distance_spherical_law_of_cosines` function will calculate distance using the spherical law of cosines. This is a simpler calculation compared to the other, though it is less precise. In general, this is not recommended even if the lower precision is not an issue and you should use `rgpstk_geo_calculate_distance_haversine` instead (or `rgpstk_geo_calculate_distance` for more precise calculation). This equation assumes a perfectly spherical earth which contributes to its inaccuracy.
