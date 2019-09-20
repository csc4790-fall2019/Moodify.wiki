
The project is split into parts: 
* Using the Spotify API to pull in song suggestions into the website
* Have the song suggestions be based out of the user input. Ideally use sentiment analysis to atch the user input to the mood 

## General Risks of the Project
*  Broad Scope of Project
* Lack of knowledge on sentiment analysis
* Authentication and security to access Spotify User data

Part II of the project is based on performing sentiment analysis to determine the mood of the user then give them suggestions fit for the mood. User input would come from their tweets. Based on a user's tweets have it classified into a specific mood based on a set of moods determined by sentiment analysis of data provided by the Twitter API 

###  Risk of Using Sentiment Analysis to Determine Mood
* Lack of a clean well-labeled training dataset with tweets labeled mood.
* APIs that already perform sentiment analysis are not domain-specific.
* Inadequate knowledge of sentiment analysis algorithms 

Another option I have is to instead of using performing sentiment analysis, create a recommender system that would suggest sons to users based on a dropdown list of moods. 

### Risks of Using a Recommender System Plan
* I might not be able to get good quality training data for this.
* Hard to predict if it's accurate or not because the Spotify database is so large, if I train only a small set of data, how would I measure accuracy if I am comparing it to a large dataset.
* Inadequate knowledge of recommendation system algorithms

## Mitigation of Risk
Break down the project into 2 spefic parts. I have chosen to focus primariy on using the working with API and presenting data pulled in to the user. I will initially use a drop down list of a set of moods that a user can choose from and use Spotify song and playlist endpoints to present that data. For the sentiment analysis or recommender system I can work on that if it can fit the timeline of this semester. 

For the authentication and security requirements if using Spotify premium user data, I wil learn and test how to use OAuth to acceess private data. If it is too challenging I will opt to use public Spotify data from non-premium users.
 

 



