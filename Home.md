
This stack demonstrates the following useful AWS automation techniques: 
* Creates a lambda function based on repository code so the latest code is pulled at deployment time using cloudformation custom callouts 
* Creates an API gateway in front of a lambda function exposing this API as a microservice stack

# How to deploy
Obtain a NewAPI key from newsapi.org
In AWS create a stack using the newshoundCFTempate.yaml file in this repository as the template.
When prompted enter the newsapi key you obtained earlier.

# How to test
From the output variable of the stack get the WhatsHotUrl value  then using curl or something like Chromes Rest Console post to this url. Ensure that the status code response is 200. Initially there may be no results as the newshound takes time to populate the database but after no more than an hour you should start to see a json response with news items and counts in it.

