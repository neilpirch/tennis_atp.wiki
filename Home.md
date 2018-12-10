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

```js
    //Get the players and their ids from the database
    $scope.getData=function(){
        var req = $http.get('http://127.0.0.1:8081/get');
        req.success(function(data, status, headers, config) {
            for(dat in data){
                //Build the array to populate data lists
                $scope.playerList.push({"name":data[dat].firstname + " " + data[dat].lastname,"id":data[dat].id});
            } data;
            console.log(data);
            $('#pageLoad').remove();
            $("#evalButton").prop("disabled",false);
            $("#searchBar").prop("disabled",false);
            $("#searchBar2").prop("disabled",false);
            $scope.probText="Select Players";
            $("#probSpinner").addClass("hide");
        });
        req.error(function(data, status, headers, config) {
            //alert( "failure message: " + JSON.stringify({data: data}));
        });
    };
```

When a player enters information in the search bars, or the user selects a player from the list, a function is triggered via jQuery to check that the entry matches an element in the list. If it does, it sets the associated player name as a scoped variable and retrieves the player information.
```js
    //Checks the input bar to see if it matches the item selected
    //in the data list.
    $("#searchBar").on('input', function () {
        var val = this.value;
        if($('#players1 option').filter(function(){
            return this.value.toUpperCase() === val.toUpperCase();
        }).length) {
        var value = $('#players1').val();
        //var option = $("[value='" + value + "']");
        $scope.id1 = $('[value="' + val + '"]').data('id'); //get the player's id number from the selection
        $scope.player1name = val; //write the player name to a scoped variable
        $scope.playerSelect(1); //get player information
        }else{
            $scope.player1name="";
            $scope.reset1();
        }
    });
```
Several calls are made at this point. The first call sends the player name to www.atpworldtour.com to retrieve a JSON from their web API. The JSON is parsed and the player overview page is parsed to extract the webID. This webID is further used to get the player’s picture from ws.protennislive.com. Afterwards, a call is made on the Node.js server to retrieve the player’s age, and stats. This information is saved as a scoped variable for direct use in the webpage.

```js
    //Get basic player information
    $scope.playerSelect=function(num){
        let q="";
        let pid=0;

        //Select if player1 or player2
        if(num===1){
            q = $scope.player1name;
            pid = $scope.id1;
        }else{
            q = $scope.player2name;
            pid = $scope.id2
        }

        if (q != null && q !== "") { //check if there is input in the field to search

            //Get the web player id from the atpworldtour website
            // which is different from the id in the database
            // **added method to prevent confusion between similarly named people
            let handler = $http.get(urlPlayer + q);
            handler.success(function (response) { //if the call was successful

                $scope.id = "Z007";
                console.log(response);
                angular.forEach(response, function(values){
                    angular.forEach(values, function(item){
                        if(item.Key === q){
                            $scope.id = item.Value.split("/")[4]; //extract the player id from the returned json
                        }
                    });
                });

                //use the player id to get the player picture from protennislive.com
                if (num==1){
                    $scope.player1Pic = urlPicture + $scope.id;
                    $("#p1media").removeClass("invisible");
                }else{
                    $scope.player2Pic = urlPicture + $scope.id;
                    $("#p2media").removeClass("invisible");
                }
            });
            handler.error(function (response) {
                alert("There was some error processing your request.")
            });

            //Get the player stats and assign the resulting json to either p1 or p2
            $http.get('http://127.0.0.1:8081/stats/'+pid)
                .success(function(data){
                    if (num===1){
                        $scope.p1 = data;
                        $("#p1spinner").addClass("hide");
                        $("#p1info").removeClass("invisible");
                    }else{
                        $scope.p2 = data;
                        $("#p2spinner").addClass("hide");
                        $("#p2info").removeClass("invisible");
                    }
                    $scope.checkButton()
                });

        }

    };
```

While the information is loading, a spinner is displayed with the panel display inside the media object for the player being retrieved. After retrieving the data, a check is made to see if each scoped player variable isn’t empty, at which point, if true, the button will be enabled and changed to display “Evaluate”. After this, a GET request is sent to Node.js to pull information on recent matches involving either player.

```js
    //Check to make sure that information for both players exist
    //before updating and enabling the Evaluate button
    $scope.checkButton=function(){
        if($scope.p1 && $scope.p2){

            var player1 = $scope.id1;
            var player2 = $scope.id2;

            //Send player IDs to getMatches function
            var reqMatch = $http.get('http://127.0.0.1:8081/matches/'+ player1 + '/' +  player2);
            reqMatch.success(function(data, status, headers, config) {
                //Returns list of matches
                $scope.matchList = data;
                document.getElementById("recentTable").style.display = "block";

                console.log(data);
            });
            $scope.probText = "Evaluate";
            $("#evalButton").prop("disabled",false);
        }
    }
```

Clicking evaluate disables the button, and changes the button display to show “Loading” with a spinner icon. The calculations for rank difference and rank point difference are made for each player. This information is then packed up into a JSON array and sent via POST to the node server. The resulting array contains two probabilities in the order in which the information was sent ([player1,player2]).

```js
    //Process the player information to return the probability of each winning if they were
    //to play each other.
    $scope.calculate=function(){

        //Ensure the function will not run until the data had been loaded
        if($scope.probText != "Evaluate") return;

        //Disable the button while processing
        $("#evalButton").prop("disabled",true);
        $("#probSpinner").removeClass("hide");
        $scope.probText="Loading";

        //Calculate the differences between the players to use with the prediction model
        var rankDif1 = $scope.p1.rank - $scope.p2.rank;
        var rankDif2 = $scope.p2.rank - $scope.p1.rank;
        var rankptsDif1 = $scope.p1.rankpts - $scope.p2.rankpts;
        var rankptsDif2 = $scope.p2.rankpts - $scope.p1.rankpts;

        //Package the information into a form expected by the model
        var params = JSON.stringify([{"rank":$scope.p1.rank,"rankDif":rankDif1,"age":$scope.p1.age,"rankpts":$scope.p1.rankpts,"rankPtDif":rankptsDif1},
        {"rank":$scope.p2.rank,"rankDif":rankDif2,"age":$scope.p2.age,"rankpts":$scope.p2.rankpts,"rankPtDif":rankptsDif2}]);

        //Send the data to the predict function
        var req = $http.post('http://127.0.0.1:8081/calculate',params);
            req.success(function(data, status, headers, config) {
                //Returns 2 probabilities
                $scope.prob1=data[0]; //player1 prob
                $scope.prob2=data[1]; //player2 prob
                //Make the radial progress bars visible
                $("#div1").removeClass("invisible");
                $("#div2").removeClass("invisible");

                //Change the button back to normal
                $("#probSpinner").addClass("hide");
                $scope.probText="Evaluate";
                $("#evalButton").prop("disabled",false);

                //Run the D3 to update the radial progress bars
                start();
                console.log(data);
                console.log($scope.prob1);

            });
    };
```

This information is again packed into a scoped variable and the D3 start() method is engaged. Here, the radial progress bar is drawn within the context of div1 or div2 for player1 or player2 respectively. The code for the radial progress bar is open source and is available via www.brightpointinc.com.

## Backend.js
Backend.js contains the node.js and express.js logic for running the services required of the player compare page. The major components discussed here involve the npm components mongodb and r-script.

The initial data load calls the /get method. This queries the tennis database with a “find all” on the players collection. The resulting JSON is sent back to the calling process.

```js
//Retrieve the full list of players and their ids from the database
app.get('/get', function (req, res) {

    MongoClient.connect(url, function (err, client) {
        if (err) {
            if (err) {
                res.write("Failed, Error while connecting to Database");
                res.end();
            }
        }
        var tennisDB = client.db('tennis');

        tennisDB.collection('players').find().toArray(function(err, result) {
            if (err) {
                res.write("get Failed");
                res.end();
            } else {

                res.send(JSON.stringify(result));
            }
            console.log("Got All Documents");
        });
    });
});
```

Selecting a player packs the player id and calls the /stats/:id1 method. Two queries are run in this function. The first gets the birthdate from the players collection, and the second gets the rank and rank points from the ranks collection.

```js
//Call on the database to retrieve player stats
app.get('/stats/:id1',function(req,res){
    MongoClient.connect(url, function (err, client) {
        if (err) {
            if (err) {
                res.write("Failed, Error while connecting to Database");
                res.end();
            }
        }
        var tennisDB = client.db('tennis');
        var tempJson = {};
        var age = 0;
        var id1 = req.params.id1-0; //convert the string id to integer
        var playerJson = {};

        //Get the players stats from the ranks database: Rank, and RankPoints
        tennisDB.collection('ranks').find({"id": id1}).sort({"date": -1}).limit(1).toArray(function (err, result) {
            console.log(JSON.stringify(result));
            result.forEach(function (item) {
                if (item.id === id1) {
                    tempJson = item;
                }
            });
            //Get the birthday of the player
            tennisDB.collection('players').find({"id":id1}).limit(1).toArray(function(err,result1){
                result1.forEach(function (item) {
                    if (item.id === id1) {
                        age = CalcAge(item.birthdate); //calculate the current age of the player
                    }
                });

                if(tempJson.rank===null)tempJason.rank = 0; //error correction if nulls returned
                if(tempJson.rankpts===null)tempJson.rankpts = 0; //error correction if nulls returned

                //Compile the new json and return it
                playerJson = {"rank":tempJson.rank,"age":age,"rankpts":tempJson.rankpts};
                res.send(playerJson);

            });
        });
    });
});
```

After getting the birthdate, the age is calculated via the CalcAge method. The current year is subtracted from the birth year, if the date has not yet occurred by the calendar date, 1 is subtracted from the age.  To get the fractional age, the player age is calculated by considering a year in terms of the player; a year starts on the player’s birthday and not Jan 1. The current date is translated to the day number in the current birthday-cycle and is divided by the total number of days in the current birthday-cycle (this can change from year to year due to leap years). The resulting values are added and packaged into a JSON with the other player stats and returned to the calling method.

```js
function CalcAge(birthdate) {

    //Convert the birthdate to a string and subsequently to a Date object
    var birth = birthdate.toString();
    var today = new Date();
    var bDate = new Date(birth.substr(0,4)-0, birth.substr(4,2)-1, birth.substr(6,2)-0);

    //Consider a year to be from birthday to birthday, and get the number of days in one year for that year
    var nextBirthDay = new Date(today.getFullYear() + 1, bDate.getMonth(), bDate.getDate());
    var thisBirthDay = new Date(today.getFullYear(), bDate.getMonth(), bDate.getDate());
    var daysInBirthYear = ((nextBirthDay - thisBirthDay) / 1000 / 60 / 60 / 24);

    //Calculate what number day of the year it is in reference to the birthday
    var todayInBirthYear = ((today - thisBirthDay) / 1000 / 60 / 60 / 24);

    //Subtract a modifier if the birthday has not yet happened in the calendar year
    var ageMod = 0;
    if (thisBirthDay > today) {
        ageMod = -1;
    }

    //Calculate the percent of the birth year that has passed.
    var dateAge = todayInBirthYear / daysInBirthYear;

    //Calculate the age and round to two decimal places
    var age = today.getFullYear() - bDate.getFullYear() - ageMod + dateAge;
    age = Math.round(age*100)/100;
    return age;
}
```

Just prior to the availability of calculating and displaying the probabilities, a GET request is sent to the ‘matches’ collection. This request finds matches in which player 1 or player 2 has participated. The most recent twenty matches are displayed in a table containing columns for date, tournament name, round of the tournament, surface played on, winner, loser, and score.

```js
// find most recent 20 matches that player1 or player2 participated in
function getMatches(player1, player2, res) {
    MongoClient.connect(url, function (err, client) {
        if(err)
        {
            res.write("Failed, Error while connecting to Database");
            res.end();
        }
        var tennisDB = client.db('tennis');

        tennisDB.collection('matches').find({"winner_id": {"$in": [player1, player2]}},
            {"loser_id":{"$in": [player1, player2]}})
            .sort({"tourney_date": -1}).limit(20).toArray(function(err, result){
            if(err)
            {
                res.write("get Failed");
                res.end();
            }else
            {
                res.send(JSON.stringify(result));
            }
            console.log("Got All Matches");
        });
    });
}
```

Finally, the probabilities are calculated via a POST to /calculate. A JSON is sent via the parameters in the format that the R model is expecting. This information is passed to the predict method which submits an R script and the data to the R processor on the system. An array of two probabilities is returned and is sent back to the calling method.

```js
//Process a JSON to return a probability of winning
function predict(tennis,res){

    console.log(JSON.stringify(tennis));

    //Using an R connection created via the r-script library,
    //send the JSON to be received as a data.frame for processing.
    R("PATH_TO\\predict.R")
        .data({df: tennis})
        .call(function(err,d){
            if(err) throw err;
            res.send(d);
            prob1 = d[0];
            prob2 = d[1];
            console.log(prob1);
            console.log(prob2);
        });
}
```

## R scripts
Two scripts are potentially used in the application: tennisR.R and predict.R.

The predict.R script will use the generalized linear model if it already exists to predict the probability of winning.

```R
setwd("PATH_TO_ATP_TENNIS_CSVs")
if(length(list.files(pattern="model.RData"))>0){
  load("WORKING_DIRECTORY/model.RData")
}else{
  source("WORKING_DIRECTORY/tennisR.R")
}
attach(input[[1]])


predict(model,newdata = df,type="response")
```

If the model does not exist, the model will be created via the tennisR.R script and then have the probability calculated.

```R
temp = list.files(pattern="*.csv")
tennis <- do.call(rbind,lapply(temp[1:107],read.csv))
tennis <- as.data.frame(tennis)


tennisWins <- cbind(tennis$winner_rank,tennis$winner_rank - tennis$loser_rank,tennis$winner_age
                    ,tennis$winner_rank_points,tennis$winner_rank_points-tennis$loser_rank_points)
wins <- rep(1,nrow(tennisWins))
losses <- rep(0,nrow(tennisWins))
tennisWins <- cbind(tennis$winner_rank,tennis$winner_rank - tennis$loser_rank,tennis$winner_age
                    ,tennis$winner_rank_points,tennis$winner_rank_points-tennis$loser_rank_points, wins)
tennisLosses <- cbind(tennis$loser_rank,tennis$loser_rank - tennis$winner_rank,tennis$loser_age
                      ,tennis$loser_rank_points,tennis$loser_rank_points-tennis$winner_rank_points, losses)
tennis2<-data.frame(rbind(tennisWins,tennisLosses))
colnames(tennis2) <- c("rank","rankDif", "age","rankpts","rankPtDif","wins")
model<-glm(wins~rank+rankDif+age+rankpts+rankPtDif+rank*rankpts, data = tennis2, family="binomial")
```

This requires that the data be installed in the working directory set via the R scripts. The ideal method is to ship with the model.RData file, which will load the saved model, but the file is too large to upload to Github. The working directories will need to be customized on the host system as in order to build the model, the collection of match CSVs must be present in this working directory.

## Discussion
This project provided an opportunity to combine various elements taught in class: bootstrap, CSS, HTML5, jQuery, MongoDB, Express.js, Angular.js, Node.js. It also provided an opportunity to combine elements from other academic programs in the statistical processing of data. Some elements need to be improved, most notably the entire software development process of the project. The UI of the player comparison page is not entirely what was desired, but it is functional and conveys necessary information in a manner that is somewhat intuitive while also demonstrating that loading is happening and that the page has not simply locked up. This highlights the need for optimization in the code. Database calls take a bit to process at present, this could be due to several factors like a lack of indexing in the current collection, processing power, and inefficient queries. The latency experienced from the call to R cannot be avoided at present as even R takes some time to process the prediction.

## Test cases
![](https://github.com/neilpirch/tennis_atp/blob/master/Racquet_Science/pictures/real_data1.PNG)
![](https://github.com/neilpirch/tennis_atp/blob/master/Racquet_Science/pictures/real_data2.PNG)
![](https://github.com/neilpirch/tennis_atp/blob/master/Racquet_Science/pictures/real_data3.PNG)
![](https://github.com/neilpirch/tennis_atp/blob/master/Racquet_Science/pictures/real_data4.PNG)