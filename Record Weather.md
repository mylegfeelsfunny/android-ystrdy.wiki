**Description:**  
The temperature at the current location will be saved hourly.

**Actors:**  
Primary:  
_The application_  

Secondary:  
_database_  
_web service_  

**Basic Flow:**  
An hourly alarm will trigger the actor to request the current temperature for its location. Once received, a record for the time and temperature will be saved

**Alternate Flows:**  
1. Web Service Error

**Exception Flows:**  
1. There is no internet  
2. The location cannot be determined  
