**Description:**  
The actor creates a presentation made up of small descriptions and timers on the phone to be run on their watch.

**Actors:**  
Primary:  
_The Mobile Phone_  
Secondary:  
_The Watch_  

**Basic Flow:**  
The start screen lists all the presentations in order of most recently created. The 'Mobile Phone Actor' scrolls to select the presentation to edit and navigates to the presentation edit screen. The presentation is displayed as a list of title and clue cells. The 'Mobile Phone Actor' can tap on cell and gets navigated to the title/clue edit screen. If the screen is the title edit, the 'Mobile Phone Actor' can edit the 'title' of the presentation. If the screen is the clue edit, the 'Mobile Phone Actor' can edit the 'clue' of the presentation. If the content of the page (title/clue) is invalid the 'save' button and 'swiping to next' is disabled. When the content of the page (title/clue) is valid the 'save' button and 'swiping to next' is enabled.  When the 'Mobile Phone Actor' is done the 'save' button is pressed, updating the presentation in 'Mobile Phone Actors' database and the 'Watch Actors' database. 

**Alternate Flows:**  
1. The Actor leaves creating the Presentation before Completing because of unannounced interruption, the presentation should be not be saved in the database as a draft.  

**Exception Flows:**  