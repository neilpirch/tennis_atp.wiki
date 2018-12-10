# Racquet Science
### David Walsh, Neil Pirch, Charles Mcullough
***

## Introduction

Sporting events have a history of gambling associated with them. In order to work out the correct odds structure, the probabilities of certain events need to be calculated. With the goal of aiding the decision process on which player to place a wager for winning a given match, the probability of such an event can be calculated to a certain degree of accuracy. This information can then be displayed to a user.

## Architecture
The application is based primarily on the MEAN stack. It makes use of Bootstrap, HTML5, CSS, and the R statistics language to provide an interactive comparison tool that can aid in predicting the outcome of a Men’s ATP singles match.

![](https://github.com/neilpirch/tennis_atp/blob/master/Racquet_Science/pictures/architecture.PNG)

## Dataset
The data used in this project is sourced from the Github repository of JeffSackman, tennis_atp. This repository contains information for tennis matches, including the winner, loser, rank, rank points, age, handedness, surface, etc. The data covers matches ranging back to 1968, and rankings data from the 1970s to the present.

## Modeling
Using the R statistical package, a generalized linear model can be constructed from the data present. Since the datapoint of interest is a dichotomous variable (win/loss), a logistic regression was performed on the data. The model was constructed from all the matches recorded in the data (file 1 through 107). The model looks at age, rank, the difference in rank between the players, rank points, the difference in rank points between the players, and the interaction of rank and rank points as shown below; the model indicates that rank points are not significant in the model, however, it will remain in the model due to the interaction effect of rank and rankpoints.

![](https://github.com/neilpirch/tennis_atp/blob/master/Racquet_Science/pictures/model.PNG)

```R
Coefficients:
Estimate Std. Error  z value Pr(>|z|)
(Intercept)   1.750e-01  1.568e-02   11.160  < 2e-16
rank         -1.506e-05  7.278e-06   -2.070 0.038493
rankDif      -1.824e-03  7.402e-06 -246.374  < 2e-16
age          -7.398e-03  5.799e-04  -12.759  < 2e-16
rankpts      -3.026e-06  5.348e-06   -0.566 0.571553
rankPtDif     5.327e-04  5.720e-06   93.137  < 2e-16
rank:rankpts  5.275e-07  1.389e-07    3.798 0.000146
```
## Requirements
The server must be equipped to run a Node.js server and have R installed. R requires two library dependencies, needs and jsonlite, which may also require the permissions for the R library folder to be updated to allow write access. In addition, R must be added to the PATH variables on the host system in order to run the r-script node.js module. Users accessing the site will need to enable Cross-Origin Resource Sharing, or CORS, in their browsers via an addon after the page initially loads. Failing to enable this will prevent the pictures from loading and cause the remaining functionality to be disabled since CORS will prevent retrieving player webIDs and result in an error causing the process to terminate.

## Player comparison page
The user is presented an overhead look of a tennis court a couple of input boxes and a button showing that the page is loading. During this time a large spinner is displayed in the center of the court to also indicate the page is loading. Eventually the spinner will be removed, and the user can select players from the input boxes. Clicking the input box opens a large scrollable list containing players. Selecting a player will load the player’s stats and will fetch an image from another online resource. This information is displayed in the context of a media object on either side of the tennis court. If the player does not have an image stored, a placeholder image is retrieved from the remote server. Once both players have been selected, the button will become clickable and display “Evaluate”. Additionally, a table then displays records of the most recent matches in which either player has participated. Clicking this button disables the button and changes the content of it to “Loading” with a spinner while the server calculates the probability each player will win given the other. Once the statistics are returned from the server, a radial progress bar displays the probability of each player winning this match. Deleting the information from either search box removes the associated player, the matches table, and resets the probabilities. Most elements are set up using bootstrap, others contain some custom CSS, while others still use inline style properties to achieve the desired look.

![](https://github.com/neilpirch/tennis_atp/blob/master/Racquet_Science/pictures/loading.PNG)
![](https://github.com/neilpirch/tennis_atp/blob/master/Racquet_Science/pictures/list.PNG)
![](https://github.com/neilpirch/tennis_atp/blob/master/Racquet_Science/pictures/player_load.PNG)
![](https://github.com/neilpirch/tennis_atp/blob/master/Racquet_Science/pictures/results.PNG)
![](https://github.com/neilpirch/tennis_atp/blob/master/Racquet_Science/pictures/recentTable.PNG)

## App.js
App.js contains the angular, jQuery, and D3 javascript to allow this page to run correctly. The main section is the homecontroller portion. Within this section, scoped variables are created to control various portions of the webpage: the player stats, the content for the datalist to select a player, the text of the button. Upon first visiting the page, the data is retrieved, and a few elements are altered for correct presentation; the spinner is displayed in the button, and the interactive parts are disabled until the page loads. The data retrieval makes a call on the Node.js server to get the information from the database. This JSON is parsed and pushed into an array which is read by the data list HTML elements to populate the player lists; each of these list elements also has the playerID (the database version) associated with them.

When a player enters information in the search bars, or the user selects a player from the list, a function is triggered via jQuery to check that the entry matches an element in the list. If it does, it sets the associated player name as a scoped variable and retrieves the player information. Several calls are made at this point. The first call sends the player name to www.atpworldtour.com to retrieve a JSON from their web API. The JSON is parsed and the player overview page is parsed to extract the webID. This webID is further used to get the player’s picture from ws.protennislive.com. Afterwards, a call is made on the Node.js server to retrieve the player’s age, and stats. This information is saved as a scoped variable for direct use in the webpage. While the information is loading, a spinner is displayed with the panel display inside the media object for the player being retrieved. After retrieving the data, a check is made to see if each scoped player variable isn’t empty, at which point, if true, the button will be enabled and changed to display “Evaluate”. After this, a GET request is sent to Node.js to pull information on recent matches involving either player.

Clicking evaluate disables the button, and changes the button display to show “Loading” with a spinner icon. The calculations for rank difference and rank point difference are made for each player. This information is then packed up into a JSON array and sent via POST to the node server. The resulting array contains two probabilities in the order in which the information was sent ([player1,player2]). This information is again packed into a scoped variable and the D3 start() method is engaged. Here, the radial progress bar is drawn within the context of div1 or div2 for player1 or player2 respectively. The code for the radial progress bar is open source and is available via www.brightpointinc.com.

## Backend.js
Backend.js contains the node.js and express.js logic for running the services required of the player compare page. The major components discussed here involve the npm components mongodb and r-script.

The initial data load calls the /get method. This queries the tennis database with a “find all” on the players collection. The resulting JSON is sent back to the calling process.

Selecting a player packs the player id and calls the /stats/:id1 method. Two queries are run in this function. The first gets the birthdate from the players collection, and the second gets the rank and rank points from the ranks collection. After getting the birthdate, the age is calculated via the CalcAge method. The current year is subtracted from the birth year, if the date has not yet occurred by the calendar date, 1 is subtracted from the age.  To get the fractional age, the player age is calculated by considering a year in terms of the player; a year starts on the player’s birthday and not Jan 1. The current date is translated to the day number in the current birthday-cycle and is divided by the total number of days in the current birthday-cycle (this can change from year to year due to leap years). The resulting values are added and packaged into a JSON with the other player stats and returned to the calling method.

Just prior to the availability of calculating and displaying the probabilities, a GET request is sent to the ‘matches’ collection. This request finds matches in which player 1 or player 2 has participated. The most recent twenty matches are displayed in a table containing columns for date, tournament name, round of the tournament, surface played on, winner, loser, and score.

Finally, the probabilities are calculated via a POST to /calculate. A JSON is sent via the parameters in the format that the R model is expecting. This information is passed to the predict method which submits an R script and the data to the R processor on the system. An array of two probabilities is returned and is sent back to the calling method.

## R scripts
Two scripts are potentially used in the application: tennisR.R and predict.R. The predict.R script will use the generalized linear model if it already exists to predict the probability of winning. If the model does not exist, the model will be created via the tennisR.R script and then have the probability calculated. This requires that the data be installed in the working directory set via the R scripts. The ideal method is to ship with the tennis.RData file, which will load the saved model, but the file is too large to upload to Github. The working directories will need to be customized on the host system as in order to build the model, the collection of match CSVs must be present in this working directory.

## Discussion
This project provided an opportunity to combine various elements taught in class: bootstrap, CSS, HTML5, jQuery, MongoDB, Express.js, Angular.js, Node.js. It also provided an opportunity to combine elements from other academic programs in the statistical processing of data. Some elements need to be improved, most notably the entire software development process of the project. The UI of the player comparison page is not entirely what was desired, but it is functional and conveys necessary information in a manner that is somewhat intuitive while also demonstrating that loading is happening and that the page has not simply locked up. This highlights the need for optimization in the code. Database calls take a bit to process at present, this could be due to several factors like a lack of indexing in the current collection, processing power, and inefficient queries. The latency experienced from the call to R cannot be avoided at present as even R takes some time to process the prediction.

## Test cases
![](https://github.com/neilpirch/tennis_atp/blob/master/Racquet_Science/pictures/real_data1.PNG)
![](https://github.com/neilpirch/tennis_atp/blob/master/Racquet_Science/pictures/real_data2.PNG)
![](https://github.com/neilpirch/tennis_atp/blob/master/Racquet_Science/pictures/real_data3.PNG)
![](https://github.com/neilpirch/tennis_atp/blob/master/Racquet_Science/pictures/real_data4.PNG)