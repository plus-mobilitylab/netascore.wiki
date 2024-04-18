In order to calculate the respective indicators for index calculation,  attributes are derived from Open Street Map (`OSM`), by utilizing the `Overpass-API` and thereby sending a request for data from `OSM`. For this reason the tags from `OSM` that constitute the different attributes are shown below in order to explain the composition of the attributes better. 


Since `OSM` is maintained by volunteers via open collaboration some attributes included do not reflect the current best practice in `OSM`, they are included brackets(`()`) because there are still numerous cases using outdated practices.

Please note that while some of the categories are adjacent to OSM-categories, the categories as they are defined within NetAScore differ in some cases, consolidate the description of the attributes for further information.


# Attributes
_More Information about the exact derivation of individual attributes will follow soon!_ 
## bicycle_infrastructure_[tf/ft]

**Description:** Defines the bicycle infrastructure along a segment in both directions.


## pedestrian_infrastructure_[tf/ft]

**Description:** Defines the pedestrian  infrastructure along a segment in both directions. 

## designated_route[tf/ft]
**Description:** Designated bicycle routes (in Austria, e.g. Donauradweg), in both directions. 
 	        
## road_category[tf/ft]
**Description:** Defines the road category along a segment in both directions. 

## pavement
**Description:** Defines the pavement of segments. 

## number_lanes[tf/ft]
**Description:** Defines the number of lanes along one segment in both directions. 

## max_speed_[tf/ft]
**Description:** Defines maximum speed for motorized vehicles along segments in both directions. 

## max_speed
**Description:** Defines maximum speed for motorized vehicles.


## facility_ratio
**Description:** Counts the facilities (POIs) within a distance of 30 meters along a segment and ratios it to the segment length.

## greenness_ratio
**Description:** Describes the proportion of the green area within a 30 meters buffer: `0` to `100`.

## water_ratio
**Description:** Detects whether a water area is within a 30 meter distance to a segment or if a stream runs along a segment.

## crossing_ratio
**Description:** Counts the number of crossings within a 10 meter distance to the segment and ratios it to the segment length. 

## building_ratio
**Description:** Ratios the area of buildings within a 30 meter Buffer along a segment to the total area of the buffer.

## directional properties
Directional properties, while they are not a category in itself are used in addition to other key-value pairs in order to identify the side of the road the mapped infrstructure is on.
In order to implement directional properties, for ways that are accessible, but with directional restrictions the following are used:
either for countries with the standard driving side being right:
* driving_side=right + *:forward=* + *:right=*/*:left=*
* driving_side=right + *:backward=* + *:right=*/*:left=*

or left:
* driving_side=left + *:forward=* + *:right=*/*:left=*
* driving_side=left + *:backward=* + *:right=*/*:left=*

the countries can be filtered by adding

_admin_level=2 name=*+ [the attributes mentioned above]_

In OSM _forawrd_ and _backward_ signify if a mapped attribute is in or against the direction of mapping and the side of the road an item is on is defined by the attribute _left_ or _right_.
