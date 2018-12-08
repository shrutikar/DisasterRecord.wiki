<img src="https://github.com/shrutikar/DisasterRecord/blob/master/static/drecord-logo.png" align="left" alt="DR Logo" width="120"/>

# DisasterRecord 

The DisasterRecord tool processes social media and crowdsourced data including imagery gathered during disaster events to support both individuals and community responders.


<p align="center">
<img src="https://github.com/shrutikar/DisasterRecord/blob/master/static/layers.png" width="600">
</p>


## Project Description

DisasterRecord substantially reduces the burden of analysis, interpretation, and decision making in comparison with tools like Ushahidi and Sahana Foundation Software. It enables automatic filtering, categorizing, and crucially, geolocating textual as well as image objects of social media data. Additionally, the tool analyzes geographical data and integrates satellite imagery processed for relevant features (such as flooded urban areas) for better decision making. All social media data processing is in real-time. Thus, DisasterRecord remains up-to-date to meet real-time coordination during the unfolding of a disaster. The iterative design of the tool, along with our ability to test and demonstrate it with real-world data (millions of tweets, background knowledge, satellite images, etc.) of disasters (such as Kerala flood 2018, Houston flood 2016, and Chennai flood 2015) allowed us to benefit from professional feedback of some of the most active humanitarian and non-profit organizations in the area, e.g., Joint IDP Profiling Service, Nepal Monitor, and Digital Humanitarian Network.

DisasterRecord meets the requirements of a variety of users. A humanitarian organization may analyze the situation at a community level for deploying and mobilizing necessary help. A first response coordinator can monitor a specific type of emergency needs. Affected individuals may need to know about the nearest available help. Persons wishing to provide support can identify current needs in the geographic proximity for the type of assistance they can afford.

In the aggregation level of analysis, DisasterRecord analyzes, categorizes, and geolocates location names extracted from non-georeferenced tweets. It visualizes aggregated information in a selected geographical bounding box. DisasterRecord eliminates the low-level clutter to surface essential information about disasters to responders. It also abstracts and categorizes data to provide community-level analysis and insights. Upon choosing a location of interest, the key aggregated information includes:

* Location-specific textual data:
     * Categorizing tweets to need types
     * Aggregating tweets with respect to location vicinity.
* Location-specific image features:
     * Filtering for ‘Flooded images’
     * Detecting objects of interest to assess severity and needs, including objects like people (to allow for learning about the disaster impact), animals (for monitoring livestock), and vehicles (to assess traffic maneuverability).
* Location-specific available help:
     * Categorization of OpenStreetMap features to types and their counts.
* Location-specific thematic profile:
     * Highlighting and summarizing the most discussed concepts in a region.


<p align="center">
<img src="https://github.com/shrutikar/DisasterRecord/blob/master/static/4.PNG" width="600">
</p>


In the individual level analysis, DisasterRecord preserves low-level details to provide individuals with the situational awareness and the kind of available help for their needs. These include:

* Flooded areas around their location vicinity
* The possible available help around their location matching their needs
* Route guidance of non-flooded routes for relief workers and individuals seeking help.


<p align="center">
<img src="https://github.com/shrutikar/DisasterRecord/blob/master/static/combined_big.png" width="600">
</p>


## DisasterRecord Components & Functionalities



        .
        └── DisasterRecord
            ├── Aggregate Level  
            │   ├── Need classification
            │   │   └── need    : rescue
            │   │   └── need    : shelter
            │   ├── Object detection from flooded images
            │   │   └── object    : animals
            │   │   └── object    : people
            │   │   └── object    : vehicles
            │   ├── Available help location from OpenStreetMap
            │   │   └── osm    : rescue
            │   │   └── osm    : shelter
            │   └── Word cloud concepts
            │       
            │
            └── Individual Level 
                ├── Need markers
                │   └── need    : rescue
                │   └── need    : shelter
                ├── Available Location markers
                │   └── Available    : rescue
                │   └── Available    : shelter
                └── Flood Mapping



[![Watch the video](https://github.com/shrutikar/DisasterRecord/blob/master/static/8.PNG)](https://www.youtube.com/watch?v=LuTqBxiIIZc)



## Related Publications
* Shruti Kar, Hussein S. Al-Olimat, Krishnaprasad Thirunarayan, Valerie Shalin, Amit Sheth, and Srinivasan Parthasarathy. ["D-record: Disaster Response and Relief Coordination Pipeline"](#http://knoesis.org/node/2915). In Proceedings of the ACM SIGSPATIAL International Workshop on Advances in Resilient and Intelligent Cities (ARIC 2018). ACM, 2018.
* Hussein S. Al-Olimat, Krishnaprasad Thirunarayan, Valerie Shalin, and Amit Sheth. [Location Name Extraction from Targeted Text Streams using Gazetteer-based Statistical Language Models](#https://aclanthology.info/papers/C18-1169/c18-1169). The 27th International Conference on Computational Linguistics (COLING 2018).
* Jiongqian Liang, Peter Jacobs and Srinivasan Parthasarathy (2016). Human Guided Flood Mapping on Satellite Images. ACM SIGKDD Interactive Data Exploration and Analytics.

## Additional Resources
* [Paper](#http://knoesis.org/node/2915)
* [Video](#https://goo.gl/wNp3S2)
* [DisasterRecord wiki page](#http://wiki.knoesis.org/index.php/DisasterRecord)
* [Github repo](#https://github.com/shrutikar/DisasterRecord)
* [Ontology link](#https://goo.gl/k344EH)
* [Slides](#https://www.slideshare.net/knoesis/multiscale-and-multimodal-streaming-data-aggregation-and-processing-for-decision-support-during-natural-disasters)

## Acknowledgments
This project is part of [Kno.e.sis Center](www.knoesis.org) NSF funded project, [HazardSEES](http://wiki.knoesis.org/index.php/Social_and_Physical_Sensing_Enabled_Decision_Support).

<img src="http://knoesis.org/resources/images/hazardssees_logo_final.png" align="left" alt="Knoesis Hazards SEES Project Logo" width="90"/>