## Technological solution and implementation
-----
<p>
The developed solution extracts data from the existing eProcurement systems and converts it to the OCDS standard while allowing the legacy solutions to continue running unaffected. Once the data has been converted to the OCDS it is consolidated in one database. Two reporting modules – one for public authorities and one for the general public – have been set up, which access this data directly through an API. These modules allow users to analyse the eProcurement data and view it through a number of different angles and filters. The overall result is a publicly accessible contract register together with the business intelligence tools to dig into and analyse the contract data.
<p>

### Data extraction and transformation
The data drawn upon is extracted in the following ways:
-	Directly from the eProcurement system of the National Centre of Marketing
-	Data from the eProcurement system of the Belarus Universal Commodity Exchange is sent for publication to the Publication centre for procurement data of the National Centre of Marketing. The data is extracted from the publication centre. 
o	Direct extraction from the Belarus Universal Commodity Exchange eProcurement system would have been preferable; however, the project team was not granted direct access to this data.
Middleware is used to extract this data, convert it to the OCDS and store it in a consolidated database. This process is shown in Figure 1. 

_Figure 1: OCDS Transformation and Analytics_
