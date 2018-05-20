### Data Sources
This module's intent is to create a uniform method of fetching and parsing data. Should be implemented in way of lambdas and interfaces. 

In order to aggregate data sources in a uniform-searchable format, we'd have to create our own copy of the CVE database. Having our own db accomplishes 3 things.  
A) Uniformity when searching.  
B) Not having to fetch data for every search.   
C) Organize the database to key on asset instead of CVE-Number, so we can search on asset to find all related CVEs.  



* Downloading/Fetch --- Custom per source  
  * Fetch the datasource from the internet.
* parse/format -- custom per source
  *  Parse: the fetched data into a programmatically searchable format. IE, array of strings or some other similiar format. 
    * - The parsing purpose is to find, isolate and extract the data we need.
* Format: Push the data into our pre-defined data-models.
  * the extracted data from the parse phase may need some extra massaging. 
    * change to lower case
    * re-format numbers
    * further splitting data to fit into data-models
    * ensure null/not-found values are replaced with defaults
    * analyze the data to set any other object flags
    * Load all the data into an object
* push -- Should be a simple function that recieves the object and saves it into the db
  * the only reason this is separated is for modularity in case we decide to change the db technology. This function should be independent of all data sources. 