Welcome to the VODApp wiki!

## DevTeam:
Proposed payload need other object inside the original json. The reason is that the push must be marked as _silent_ to get to the device for data retrieval. 
The proposal are
    
    {
     "aps" : {
         "content-available" : 1
     },
     "playlist": {
       .
       .
       .
     }
    }

## PO
Proceed with the proposed format.