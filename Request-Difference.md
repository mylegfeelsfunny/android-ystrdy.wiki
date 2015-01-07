**Description:**  
The actor request to know the difference between the current temperature where he is now, against the current temperature where he was yesterday

**Actors:**  
Primary:  
_The application owner_  

Secondary:  
_database_  
_web service_  


**Basic Flow:**  
The Actor opens the app prompting a request for the temperature for the actors current location. Once received, the system compares that temperature to the temperature where the actor was 24 hours ago. The difference is displayed to the actor in either Fahrenheit or Celsius.  The Actor's current city is also shown.  

**Alternate Flows:**  
1. The same request was made less than an hour ago  
2. There is no weather information from yesterday  
3. Web Service Error

**Exception Flows:**
1. There is no internet  
2. The location cannot be determined  
