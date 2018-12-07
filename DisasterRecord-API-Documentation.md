

# **Introduction**

DisasterRecord API lets you to retrieve data about help seekers and first responders during natural disaster events. The data is retrieved based on a list of parameters such as time, distance range, and current location, of a help seeker or a first responder. Full list of parameters is described in the [next section](#url-parameters).  
The response body is defined with URL parameters sent through a standard HTTP request, and is returned as a JSON object.

samle request:
```
http://130.108.86.163:8085/disaster_record/api?dataset=chennai&user=individual&request=rescue&time=1471677320000&lat=13.0529181&lon=80.2039631&radius=5000&key=YOUR_API_KEY
```

sample response:
```json
{
    "Matches": [
        {
            "status": "available",
            "OSM_feature": {
                "value": "hospital",
                "key": "amenity",
                "icon": "https://wiki.openstreetmap.org/w/images/thumb/2/22/Hospital-16.svg/32px-Hospital-16.svg.png"
            },
            "name": "Right Hospitals",
            "destination": {
                "type": "Point",
                "coordinates": [
                    80.2405731,
                    13.0787952
                ]
            },
            "class": "rescue_match",
            "other_info": ""
        }
    ],
    "request": {
        "time_of_the_request": "1471677320000",
        "type": "rescue_match",
        "user": "individual",
        "coordinates": [
            13.0529181,
            80.2039631
        ]
    }
}
```

## Before you begin
Make sure you have a valid API key, which you can request [here](link to the agreement and api request form)

## Definitions
* **First responder** - first responder is a person who is among the first to arrive and provide assistance at the event of natural disasters
* **Help seeker** - help seeker is a person who is seeking an assistance during the event of a natural disaster due to potential harm to his/her health caused by lack of supplies (food, water, medications, etc.), flooding, and any type of environment created by the natural disaster.  

In general, as you will see later, all requests and corresponding responses can be divided into to groups. The first group includes all requests made by help seekers in order to receive information about available location that can provide help. The second group consists of all requests made by first responders, where the response contains information about individuals who seek any form of help.

# URL Parameters

DisasterRecord API request is an HTTP URL of the following form:
```
http://130.108.86.163:8085/disaster_record/api?parameters
```
As is standard in URLs, all parameters are separated using the ampersand (&) character. Allowed parameters and examples of their possible values and units are described below.
* `dataset` - a parameter that must be a text string regarding to a particular natural disaster event. The full list of possible values can be found by issuing the following HTTP request to DisasterRecord API `link goes here`

* `user` - a parameter that must be a text string and have a value of either _individual_ or _responder_. If the value passed with this parameter is _individual_ then the response data gives information about all places that are able to provide help for help seekers. If the parameter's value is _responder_ then the response provides information about all help seekers.

* `request` - a parameter that must be a text string and have value either _rescue_ or _shelter_. The output data specified by this parameter is affected by the `user` parameter also.  
  * As a _responder_ `user` -  
  if the parameter value is _rescue_ then the API requests to view the needs related to death 
  reports/Missing/trapped/injured/dead/affected/found people and require rescue/health/medical help.  
  if the parameter value is _shelter_ then the API requests to view the needs related to donations/volunteering 
  services/displaced people/evacuations and require shelter/food/supplies help.  
  * As an _individual_ `user` -  
  if the parameter value is _rescue_ then the API requests to view available locations providing 
  rescue/health/medical help.  
  if the parameter value is _shelter_ then the API requests to view available locations providing 
  shelter/food/supplies help.  

* `key` - a parameter that must be a text string and is an API key provided to you
* `time` - specifies the time of the request represented as an integer number in milliseconds
* `time_delta` - specifies a time range in which the information about help seekers must be returned since the request of needs was created. The parameter value is the number of minutes back relatively to the `time` represented as an integer number. If not specified, the default value is 120 (minutes).
* `radius` - specifies a distance range of the requested locations in the radius of n meters from the `user` location. The parameter value as an integer number in meters. If not specified, the default value is 5000 (meters).
* `lat` - specifies the latitude of the `user` as a floating point value
* `lon` - specifies the longitude of the `user` as a floating point value

## First responder request

First responder HTTP request requires the following list of parameters in any order:
* `dataset`
* `user` 
* `request` 
* `key`
* `time`
* `time_delta` 
* `radius`
* `lat` 
* `lon`

Example requests are shown below.
* `http://130.108.86.163:8085/disaster_record/api?dataset=chennai&time=1471677320000&time_delta=180&lat=12.9461192&lon=80.1387107&radius=5000&user=responder&request=shelter&key=YOUR_API_KEY`  
The request is made by a first responder whose coordinates are (lat=12.9461192, lon=80.1387107) at the given time 1471677320000. The API will return information about the needs related to donations/volunteering services/displaced people/evacuations and individuals who require shelter/food/supplies help within 5000m radius within last 180 minutes since the request for the needs have been made.

* `http://130.108.86.163:8085/disaster_record/api?dataset=chennai&time=1471677320000&time_delta=240&lat=12.9461192&lon=80.1387107&radius=2000&user=responder&request=rescue&key=YOUR_API_KEY`  
The request is made by a first responder whose coordinates are (lat=12.9461192, lon=80.1387107) at the given time 1471677320000. The API will return information about the needs related to death reports/Missing/trapped/injured/dead/affected/found people and who require rescue/health/medical help within 2000m radius within last 240 minutes since the request for the needs have been made.

## Help seeker request

Help seeker HTTP request requires the following list of parameters in any order:
* `dataset`
* `user` 
* `request` 
* `key`
* `time`
* `radius`
* `lat` 
* `lon`

Examples:  
* `http://130.108.86.163:8085/disaster_record/api?dataset=chennai&time=1471677320000&lat=13.0529181&lon=80.2039631&radius=5000&user=individual&request=rescue&key=YOUR_API_KEY`\
The request is made by a help seeker whose coordinates are (lat=12.9461192, lon=80.1387107) at the given time 1471677320000. The API will return information about available locations providing rescue/health/medical help within 5000m radius.

* `http://130.108.86.163:8085/disaster_record/api?dataset=chennai&time=1471677320000&lat=13.0529181&lon=80.2039631&radius=5000&user=individual&request=shelter&key=YOUR_API_KEY`\
The request is made by a help seeker whose coordinates are (lat=12.9461192, lon=80.1387107) at the given time 1471677320000. The API will return information about available locations providing shelter/food/supplies help within 5000m radius.

# JSON response
This section describes structure of responses from DisasterRecord API returned as JSON objects and provides examples for requests made by either a first responder or a help seeker\

In general, json response has the following structure:
```json
{
  "Matches": [],
  "request": {
    "time_of_the_request": "1471677320000",
    "type": "shelter_matching",
    "user": "responder",
    "coordinates": [
      12.9461192,
      80.1387107
    ]
  }
}
```
* `request` key contains information about the `user` who issued a request
  * `time_of_the_request` key is the time of the request passed as a part of the HTTP request
  * `type` is the request type that corresponds to a `request` parameter
  * `user` is the user type that corresponds to a `user` parameter
  * `coordinates` is a JSON array that contains two values `lat` and `lon` to represent coordinates of the `user` issuing the request
* `Matches` JSON array contains information about either locations, which are able to provide help in disaster recovery or people who seek help based on `user` parameter. **Important**: matches array can be empty if no matches have been found based on the provided search parameters.
  * First responder matches:
    Each element of array is enclosed in `{}` and has the following keys if the request is issued by a first responder:
    * `text` is the text message of the tweet posted by a help seeker
    * `created_at` is the time when the tweet was created in milliseconds
    * `destination` is the location of the help seeker
    * `flood` is an indication if the location of the help seeker is flooded or not (true or false)
    * `match_icon` contains a link to an icon that can be displayed as an indicator of the location of the help seeker
    * `class` is the help seeker's class that corresponds to the `request` parameter. Possible values: _shelter_matching_ or _rescue_match_
    * `images` is the JSON array that contains more information about the help seeker: number of people, animals, vehicles, presence, existence of drinking water (see example below). **Important**: images array can be empty
  * Help seekers matches:
    Each element of array is enclosed in `{}` and has the following keys if the request is issued by a help seeker:
    * `status` represents the availability of the location, which can provide help
    * `OSM_feature` describes the location's type and provides a link to an icon that depicts the location
    * `name` is the name of the location
    * `destination` is the coordinates of the location
    * `class` is the class type of the location that depends on the `request` parameter. Possible values: _shelter_matching_ or _rescue_match_
    * `other_info` includes other information about the location
### First responder response examples:
```json
{
  "Matches": [
    {
      "text": "RT @ArunkumarR: #URGENT #CHENNAI: 15 units of A1B+ blood needed at Global hosp Chennai by tmrw morning. Cont: Arun +9190032 77770 @Chinmayi...",
      "created_at": 1452097982000,
      "destination": {
        "type": "Point",
        "coordinates": [
          80.1387107,
          12.9461192
        ]
      },
      "flood": false,
      "match_icon": "https://github.com/shrutikar/DisasterRecord/blob/CFC/static/shelter_need.png",
      "images": [{"water": true, "objects": {"person":"5", "dogs": "1", "vehicles": "0"}, "imageURL": url}],
      "class": "shelter_matching"
    }
  ],
  "request": {
    "time_of_the_request": "1471677320000",
    "type": "shelter_matching",
    "user": "responder",
    "coordinates": [
      12.9461192,
      80.1387107
    ]
  }
}
```

  

```json
{
  "Matches": [
    {
      "text": "RT @ArunkumarR: #URGENT #CHENNAI: 15 units of A1B+ blood needed at Global hosp Chennai by tmrw morning. Cont: Arun +9190032 77770 @Chinmayi...",
      "created_at": 1452097982000,
      "destination": {
        "type": "Point",
        "coordinates": [
          80.1387107,
          12.9461192
        ]
      },
      "flood": false,
      "match_icon": "https://github.com/shrutikar/DisasterRecord/blob/CFC/static/shelter_need.png",
      "images": [{"water": false, "objects": {"person":"5", "dogs": "1", "vehicles": "0"}, "imageURL": url}],
      "class": "rescue_match"
    }
  ],
  "request": {
    "time_of_the_request": "1471677320000",
    "type": "rescue_match",
    "user": "responder",
    "coordinates": [
      12.9461192,
      80.1387107
    ]
  }
}
```

### Help seeker response examples:

```json
{
  "Matches": [
    {
      "status": "available",
      "OSM_feature": {
        "value": "hospital",
        "key": "amenity",
        "icon": "https://wiki.openstreetmap.org/w/images/thumb/2/22/Hospital-16.svg/32px-Hospital-16.svg.png"
      },
      "name": "Right Hospitals",
      "destination": {
        "type": "Point",
        "coordinates": [
          80.2405731,
          13.0787952
        ]
      },
      "class": "rescue_match",
      "other_info": ""
    }
  ],
  "request": {
    "time_of_the_request": "1471677320000",
    "type": "rescue_match",
    "user": "individual",
    "coordinates": [
      13.0529181,
      80.2039631
    ]
  }
}
```



```json
{
  "Matches": [
    {
      "status": "available",
      "OSM_feature": {
        "value": "hospital",
        "key": "amenity",
        "icon": "https://wiki.openstreetmap.org/w/images/thumb/2/22/Hospital-16.svg/32px-Hospital-16.svg.png"
      },
      "name": "Right Hospitals",
      "destination": {
        "type": "Point",
        "coordinates": [
          80.2405731,
          13.0787952
        ]
      },
      "class": "shelter_matching",
      "other_info": ""
    }
  ],
  "request": {
    "time_of_the_request": "1471677320000",
    "type": "shelter_matching",
    "user": "individual",
    "coordinates": [
      13.0529181,
      80.2039631
    ]
  }
}
```

# Errors
* DisasterRecord API will return an error message as a JSON object if the HTTP request is constructed in inappropriate format or if the parameters are provided using a wrong data type.
```
{"message": "Internal Server Error"}
```

* The authorization error indicates that your API key is not valid or missing in the list of parameters passed as a part of the URL:
```
{"message": 'Authorization Error'}
```
* The incorrect user type error indicates that provided value for the `user` parameter is invalid
```
{"message": "Incorrect User Type"}
```
* The incorrect request type error indicates that provided value for the `request` parameter is invalid
```
{"message": "Incorrect Request Type"}
```



