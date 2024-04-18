
## Description of the used indicators
In order to calculate the respective indicators for index calculation, attributes are derived from the graph integration platform GIP (the Austrian authoritative reference  system for transport infrastructure data), these attributes are imported into NetAScore using IDF-files provided by the platform, that can be accessed through the Austrian open data platform [data.gv.at](https://www.data.gv.at/katalog/en/dataset/3fefc838-791d-4dde-975b-a4131a54e7c5#resources).

The GIP attributes used were grouped  into the same categories as the attributes derived from OSM.

# Attributes
_More Information about the exact derivation of individual Indicators will follow soon!_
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

The influence of gradient classes on the final index can be assigned per mode using the section `indicator_mapping` within mode profile files.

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

