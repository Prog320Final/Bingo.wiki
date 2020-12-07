# Bingo 🐾  

Team Members: Mahmmoud Alnouri, Sam Carson, Stephanie McGinty, Ivy Tran
11/04/20
 V1.1

### User Story
Bingo is the latest way to search and connect with adoptable dogs in the user’s area. Simply navigate to the site, sign up, and begin swiping through lists of animals by category; dog, breed, sex, and age. All suggestions are curated to be within the user's desired proximity and supply the contact information to the shelter of the animals. The user can swipe left if they would like to pass on the suggested animal, or swipe right to save the animal for a later reference. The user can tap on the suggested animal to find more in-depth information. Further contact information is supplied to the shelter, making the adoption process convenient.
### Scope
Bingo is an easy-to-use application for anyone looking for a new best friend. The application searches local shelters for dogs up for adoption in the user’s area. Users can swipe through dogs in nearby shelters, save the ones they like, and get links to find out how to adopt them.
Users can make an account with Bingo, add a profile with their name, email address, and zip code, and then search for dogs within their search radius. Users can also filter search results depending on their preferences (age, breed, gender, size of the dog, etc.). Bingo presents users with a card with a dog’s photo, name, age, gender, and location. If the user is interested, they can click on the card for more information. The user then either swipe left if they are not interested in the dog or swipes right if they are interested. When a card is swiped right, it is saved and available for later viewing. 
In this version of Bingo, users are given contact information for the local shelters where they find pet matches. At this time, Bingo does not provide its own messaging system to contact shelters. 

### Use Case Scenario
<img src="https://user-images.githubusercontent.com/49166726/101299572-87306180-37e7-11eb-9fef-ced397acb793.jpeg" alt="Screen-Shot-2020-11-05-at-3-14-57-PM" border="0">

### Activity Flow Diagram

<img src="https://i.ibb.co/9VcJv2k/Screen-Shot-2020-11-05-at-3-23-40-PM.png" alt="Screen-Shot-2020-11-05-at-3-23-40-PM" border="0">

### State Diagram
<img src="https://i.ibb.co/5FKLPk8/Screen-Shot-2020-11-05-at-3-26-44-PM.png" alt="Screen-Shot-2020-11-05-at-3-26-44-PM" border="0">

### Entity Relationship Diagram 
<img src="https://i.ibb.co/f2SB4PQ/Screen-Shot-2020-11-05-at-3-30-45-PM.png" alt="Screen-Shot-2020-11-05-at-3-30-45-PM" border="0">

### System Technical Requirements
<img src="https://user-images.githubusercontent.com/49166726/101301899-06756380-37ef-11eb-8d08-7ea0533d7a05.jpeg" alt="Screen-Shot-2020-11-05-at-3-39-27-PM" border="0">

### Sequence Diagram
<img src="https://user-images.githubusercontent.com/49166726/101300529-c0b69c00-37ea-11eb-9e77-5e1ad0fdcaa5.jpeg" alt="Screen-Shot-2020-11-05-at-3-42-33-PM" border="0">

### Preliminary Interface Design 
<img src="https://i.ibb.co/7XX7g8w/IMG-1036.png" alt="IMG-1036" border="0">
<img src="https://i.ibb.co/c1Y9jLV/IMG-1038.png" alt="IMG-1038" border="0">
<img src="https://i.ibb.co/NmJzZLQ/IMG-1037.png" alt="IMG-1037" border="0">

### Class Diagram
<img src="https://i.ibb.co/V3PsF5T/Screenshot-2020-11-05-153355.png" alt="Screenshot-2020-11-05-153355" border="0">


### Class Responsibility Collaborator

| Class | Collaborator | Responsibility |
| ---- | ---- | ---- |
| Dog || get, save and return the name, breed, gender, and location of a dog |

### Task Object Responsibility

| Task | Object | Responsibility |
| ---- | ---- | ---- |
| Get and return name, breed, gender, and location of a dog | pet.get | Communicates with PetFinder API shelter database to provide a pet ID and returns the information of the dog |


### Assumptions

Bingo is a proof of concept to show how such a pet finding app could work given more time and budget. The app will be confined to looking for dogs to keep the search functions simple and easy to keep track of. The user will be able to create a list of saved dogs at shelters near them. Users are only able to see dogs from shelters that are in their search radius (using the pet finder API), they cannot set dogs up for adoption. 



### List of Steps

Users opens the app
User navigates to search page
User fills out the search requirements for what dog they are looking for
Search requirements
* Zip Code
* Gender of dog
* Breed
* Age of dog

The user looks through dogs filtered through the search requirements swiping left if they do not like the dog and swiping right if they do like it
The user can tap on the dog for more information
After compiling a list of dogs the user likes they can store it for later use
The following steps apply if the user does not have an account on Bingo but they need to create one before they can start looking or saving dogs


### Requirements

The system must be able to search within a radius from a location, for nearby animal shelters and available dogs for adoption, filtered by characteristics such as breed and age. The system should also allow for users to easily scroll through a list of dogs retrieved from its search and allow them to access a page, link, or information to move towards adopting the dog.

### System Technical Requirments

|ID|Requirement|Test
| ---- | ---- | ---- |
|1|Launch app|System returns homepage
|2|System requests login|System returns user authentication
|2.1|System requests Create Account|App returns unique user authentication
|3|System presents a way to search and filter|System presents filter function on page
|3.1|Sytem filters results by given parameters|System returns results of filter function from PetFinder API 
|3.2|System presents a way to like dog profile|System presents 'like' button to right of dog photo
|3.2.1|System adds 'liked' dog to saved list|System calls addDogToList function
|3.3|System presents a way to dislike/skip dog profile|System presents 'skip' button to left of dog photo
|3.3.1|System presents next dog to search results|System skips addDogToList function and returns next dog in search list to page
|3.4|System presents the ability to view more information|System returns additional information of dog when photo is clicked
|4|System presents a link to edit account and view saved list|Hamburger menu is presented on page in top right corner
|4.1|System presents dropdown menu when hamburger menu is clicked|Dropdown menu function is returned on page
|4.1.1|System presents saved list on click|System returns URL of saved list to page
|4.1.2|System presents edit account on click|System returns URL of edit account to page
|5|System presents list of the user's saved dogs|System returns save dog information from PetFinder API in list fromat on list page
|6|System presents a way to edit user's username|Update function is returned on page

### Test Plan/Requirements

|ID|Requirement|Test
| ---- | ---- | ---- |
|1|Launch app|Home page loads successfully
|2|Search|Search page loads successfully
|2.1|Filtered search|Search reloads with filter parameters
|2.2|Liking/Saving dog profile|Like action saves dog to user’s account
|2.3|Disliking/Skipping dog profile|Skip action loads new dog profile
|2.4|View more information|View more info action reveals extended dog profile information
|2.5|Linking/accessing dog PetFinder page|Link on dog profile leads the user to dog’s adoption page on PetFinder.com
|3|Saved dog profiles page|Page loads list of dog profiles the user has saved to their session

### Test Plan

**Objective**
The Test Plan will describe the team’s methodology, documentation, cycle, and process for testing tasks during the course of the project, including what features will require testing across the project development.

**Methodology**
Each week, Mahmmoud will meet and discuss the conduct unit tests on the application. The tester will list the features being tested, the requirements, assumptions, and steps taken to perform the test with an expected. After the test is performed, the tester will compare the expected results to the actual results, note what went wrong, and re-conduct testing to solve or find the root cause of the issue.

List of features to be tested
* Basic search
* Filtered search
* Skipping dog profile
* Liking/Saving dog profile
* Adding and viewing saved dogs page
* Linking and accessing dog PetFinder page

Features that were cut
* User account creation
* User account login
* Viewing more information
* Editing the save dogs list

### API Calls and Data Models

Method: curl -d "grant_type=client_credentials&client_id={Client ID}" https://api.petfinder.com/v2/oauth2/token

Data: 
```JSON
{
  "token_type": "Bearer",
  "expires_in": 3600,
  "access_token": "eyJ0..."
}
```

Notes: Returns a temporary API access token to make calls. Client ID is obtained after signing up for a PetFinder API developer account at https://www.petfinder.com/developers.

Method: curl -H "Authorization: Bearer {access token}" https://api.petfinder.com/v2/animals?type=dog&location=98102

Data:
```JSON
{
  "animals": [
    {
      "id": 49785015,
      "url": "https:\/\/www.petfinder.com\/dog\/layla-49785015\/wa\/wenatchee\/wenatchee-valley-humane-society-wa139\/?referrer_id=5aedba08-fd84-47e9-a120-f57276aeec7f",
      "breeds": {
        "primary": "Great Dane",
        "secondary": "Retriever",
      },
      "age": "Young",
      "gender": "Female",
      "name": "Layla",
      "primary_photo_cropped": {
        "full": "https:\/\/dl5zpyw5k3jeb.cloudfront.net\/photos\/pets\/49785015\/1\/?bust=1605309449"
      }
    }
  ]
}
```

Notes: Returns list of dogs with default distance of 100 miles of location parameter. Access token is retrieved from previous API method.

### Beginning Application Design
<img src="https://i.ibb.co/SKG3M62/Screen-Shot-2020-11-17-at-7-12-40-PM.png" alt="Screen-Shot-2020-11-17-at-7-12-40-PM" border="0">
<img src="https://i.ibb.co/9v8f0zf/Screen-Shot-2020-11-15-at-11-22-53-AM.png" alt="Screen-Shot-2020-11-15-at-11-22-53-AM" border="0">


### Test Cases

|ID|Unit Tested|Preconditions|Environment|Test Data|Steps|Expected Results|Actual Results|Pass/Fail|Priority|Severity|Comments|
| ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
|1.1|API Access Token|||API Key & Secret||Return access token|Access token was returned successfully|Pass||||
|1.2|API Get|1.1||Access token & Request URL||Return list of dogs|List of dogs returned with given parameters|Pass||||
|2|Filter Button|2||Filter button appearing at the correct time||Displays all filter options|User can see all options|Pass||||
|3.1|Card Swipe|||Card able to "swipe" to right or left||Card can be clicked and dragged either right or left.|Card swipes in both directions|Pass||||
|3.2|Card Like/Not Like|3.1||Card can be "liked" or not liked||When dragged to right, card gets saved as "liked". When dragged to left, card gets tossed. New card appears.|When dragged to right, card is "liked" and saved. When dragged to left, card is discarded. New card appears.|Pass||||
|3.3|Card Like Button|||Like button (heart) able to be clicked||Like button can be clicked and card swipes to right. New card appears.|Button is clicked and card swipes to right, is saved. New card appears.|Pass|||
|3.4|Card Dislike Button|||Dislike button ("X") able to be clicked||Dislike button can be clicked and card swipes to left. New card appears.|Button is clicked and card swipes left, new card appears.|Pass|||
|4.1|Save dog to list on swipe/like|3.1, 3.3||Like button (heart) clicked or card swiped to the right||Dog card is saved to list and displayed on saved dogs page with a link to the adoption page|Dog info successfully saved and linked to list page|Pass|