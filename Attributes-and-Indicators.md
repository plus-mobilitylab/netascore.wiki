# Attributes / Indicators

Attributes / Indicators describe a certain property of a road segment. In order to calculate the _bikeability / walkability_ of a road segment, different attributes that are derived from `OSM` / `GIP` are categorized into groups. These Groups make up the Indicators that are used for index-calculation. The values of the indicator are weighted and used to calculate the respective index. 
Attributes / Indicators indicated with `*` are differentiated by direction `[tf/ft]`.
NetAScore uses Indicators and Attributes for index calculation. The index is calculated as a weighted average for all available indicators for each edge in the network. Below an overview over the available attributes in NetAScore can be found, including the default weight for indexing adn a short description . If you want to know more about the classification of the Attributes / Indicators or how they are derived from the datasets, more information about [Attribute derivation from OSM](Attribute-derivation-from-OSM) and from the [GIP](Attribute-derivation-from-GIP) is also available.

## Attributes

### access_car\_* / access_bicycle\_* / access_pedestrian\_*

Indicates the accessibility of a road segment for cars, bicycles or pedestrians: `true`, `false`

Default-Weight:

### bridge

Indicates a bridge on a road segment: `true`, `false`

Default-Weight:

### tunnel

Indicates a tunnel on a road segment: `true`, `false`

Default-Weight:

## Core Indicators for _bikeability_ 

### bicycle_infrastructure_*

Describes the existence of dedicated bicycle infrastructure: `bicycle_way`, `mixed_way`, `bicycle_lane`, `bus_lane`, `no`.

Default data source: OpenStreetMap network geometry with attributes 

Default-Weight: 0.2

### designated_route_*

Describes the existence of designated cycling routes categorized by impact: `local`, `regional`, `national`, `international`, `unknown`, `no`.

Default data source: OpenStreetMap cycle networks 

Default-Weight: 0.1


### road_category

Describes the road category of a road segment: `primary`, `secondary`, `residential`, `service`, `calmed`, `no_mit`, `path`.

Default data source: OpenStreetMap network geometry with attributes 

Default-Weight: 0.3


### pavement

Describes the condition of the road surface: `asphalt`, `gravel`, `cobble`, `soft`.

Default data source: OpenStreetMap network geometry with attributes 

Default-Weight: 0.1*

*Note: weight is increased in case of gravel combined with steep gradient

### max_speed\_* / max_speed_greatest

`max_speed_*` describes the speed limit (car) in the direction of travel or the average speed (car), if speed limit is not available: `0` to `130`. `max_speed_greatest_*` uses the maximum value of speed limits for both directions of travel on this segment.

Default data source: OpenStreetMap network geometry with attributes 

Default-Weight (directional): 0.1

### number_lanes_*

Describes the number of lanes of a road segment.

Default data source: OpenStreetMap network geometry with attributes 

Default-Weight: -


### width

Describes the width of the road or bicycle structure

Default data source: OpenStreetMap network geometry with attributes 

Default-Weight: -

### buildings

Describes the proportion of the area of buildings within a 30 meters buffer: `0` to `100`.

Default data source: -

Default-Weight: -


### crossings

Describes the amount of crossings within a 10 meters buffer.

Default data source:

Default-Weight: -


### facilities

Describes the amount of facilities (POIs) within a 30 meters buffer.

Default data source: -

Default-Weight: -


### greenness

Describes the proportion of the green area within a 30 meters buffer: `0` to `100`.

Default data source: -

Default-Weight: -


### water

Describes the occurrence of water bodies within a 30 meters buffer: `true`, `false`.

Default-Weight: -

### parking_* (not in use)

Describes designated parking lots: `yes`, `no`. Currently, this indicator is not computed due to data availability. This will be documented accordingly in the `index_<mode>_*_robustness`-column in the output dataset.

Note: this indicator cannot be reliably computed from available data sets (implementation is planned for future)

Default-Weight: 0.1 

## Core Indicators for _walkability_

### pedestrian_infrastructure_*

Describes the existence of dedicated pedestrian infrastructure: `pedestrian_area`, `pedestrian_way`, `mixed_way`, `stairs`, `sidewalk`, `no`.

Default data source:

Default-Weight: 0.4


### number_lanes_*

Describes the number of lanes of a road segment.

Default data source: OpenStreetMap network geometry with attributes 

Default-Weight: 0.1

### road_category

Describes the road category of a road segment: `primary`, `secondary`, `residential`, `service`, `calmed`, `no_mit`, `path`.

Default data source:

Default-Weight: 0.3


### max_speed\_* / max_speed_greatest
`max_speed_*` describes the speed limit (car) in the direction of travel or the average speed (car), if speed limit is not available: `0` to `130`. `max_speed_greatest_*` uses the maximum value of speed limits for both directions of travel on this segment.

Default data source:

Default-Weight: 0.3


## Optional Indicators for _bikeability_ and _walkability_

### gradient_*

Describes the gradient class of a road segment for downhill and uphill: `-4` to `4`.

| Class | Definition  |
|-------|-------------|
| 0     | 0 - 1,5 %   |
| 1     | > 1,5 - 3 % |
| 2     | > 3 - 6 %   |
| 3     | > 6 - 12 %  |
| 4     | > 12 %      |

The influence of gradient classes on the final index can be assigned per mode using the section `indicator_mapping` within mode profile files.

Default data source: OpenStreetMap network geometry and digital elevation model (DEM) 

Default-Weight:
- bikeabilty: 0.1*
- walkability: 0.3

*Note: weight is increased in case of gravel combined with steep gradient

### noise

Describes the noise level of a road segment in decibel.

Default data source: Traffic noise polygons (open government data e.g. in Austria) 

Default-Weight: -



