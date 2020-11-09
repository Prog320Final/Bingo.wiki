# Bingo 🐾  

Team Members: Mahmmoud Alnouri, Sam Carson, Stephanie McGinty, Ivy Tran
11/04/20
 V1.1

### User Story
Bingo is the latest way to search and connect with adoptable dogs in the user’s area. Simply navigate to the site, sign up, and begin swiping through lists of animals by category; dog, breed, sex, and age. All suggestions are curated to be within the user's desired proximity and supplies the contact information to the shelter of the animals. The user can swipe left if they would like to pass on the suggested animal, or swipe right to save the animal for a later reference. The user can tap on the suggested animal to find more in-depth information. Further contact information is supplied to the shelter, making the adoption process convenient.
### Scope
Bingo is an easy-to-use application for anyone looking for a new best friend. The application searches local shelters for dogs up for adoption in the user’s area. Users can swipe through dogs in nearby shelters, save the ones they like, and get links to find out how to adopt them.
Users can make an account with Bingo, add a profile with their name, email address, and zip code, and then search for dogs within their search radius. Users can also filter search results depending on their preferences (age, breed, gender, size of the dog, etc.). Bingo presents users with a card with a dog’s photo, name, age, gender, and location. If the user is interested, they can click on the card for more information. The user then either swipe left if they are not interested in the dog or swipes right if they are interested. When a card is swiped right, it is saved and available for later viewing. 
In this version of Bingo, users are given contact information for the local shelters where they find pet matches. At this time, Bingo does not provide its own messaging system to contact shelters. 

### Use Case Scenario

<img src="https://i.ibb.co/gPVKjnX/Screen-Shot-2020-11-05-at-3-14-57-PM.png" alt="Screen-Shot-2020-11-05-at-3-14-57-PM" border="0">

### Activity Flow Diagram

<img src="https://i.ibb.co/9VcJv2k/Screen-Shot-2020-11-05-at-3-23-40-PM.png" alt="Screen-Shot-2020-11-05-at-3-23-40-PM" border="0">

### State Diagram
<img src="https://i.ibb.co/5FKLPk8/Screen-Shot-2020-11-05-at-3-26-44-PM.png" alt="Screen-Shot-2020-11-05-at-3-26-44-PM" border="0">

### Entity Relationship Diagram 
<img src="https://i.ibb.co/f2SB4PQ/Screen-Shot-2020-11-05-at-3-30-45-PM.png" alt="Screen-Shot-2020-11-05-at-3-30-45-PM" border="0">

### System Technical Requirements
<img src="https://i.ibb.co/sPVHTHY/Screen-Shot-2020-11-05-at-3-39-27-PM.png" alt="Screen-Shot-2020-11-05-at-3-39-27-PM" border="0">

### Sequence Diagram
<img src="https://i.ibb.co/qjG7qGS/Screen-Shot-2020-11-05-at-3-42-33-PM.png" alt="Screen-Shot-2020-11-05-at-3-42-33-PM" border="0">

### Preliminary Interface Design 
<img src="https://i.ibb.co/7XX7g8w/IMG-1036.png" alt="IMG-1036" border="0">
<img src="https://i.ibb.co/c1Y9jLV/IMG-1038.png" alt="IMG-1038" border="0">
<img src="https://i.ibb.co/NmJzZLQ/IMG-1037.png" alt="IMG-1037" border="0">

### Class Diagram
<img src="https://i.ibb.co/V3PsF5T/Screenshot-2020-11-05-153355.png" alt="Screenshot-2020-11-05-153355" border="0">


### Class Responsibility Collaborator

| Class | Collaborator | Responsibility |
| ---- | ---- | ---- |
| Dog || get, save and return the name, breed, gender and location of a dog |
| UserAccount | Dog | store and return information of saved dogs |


### Task Object Responsibility

| Task | Object | Responsibility |
| ---- | ---- | ---- |
| Get and return name, breed, gender and location of a dog | pet.get | Communicates with PetFinder API shelter database to provide a pet ID and returns the information of the dog |


### Assumptions

Bingo is a proof of concept to show how such a pet finding app could work given more time and budget. The app will be confined to looking for dogs to keep the search functions simple and easy to keep track of. The user will be able to create a list of saved dogs at shelters near them. Users are only able to see dogs from shelters that are in their search radius (using the pet finder API), they cannot set dogs up for adoption. 



### List of Steps

If the user has an account
User logs on 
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

### Test Plan/Requirements

|ID|Requirement|Test
| ---- | ---- | ---- |
|1|Launch app|Home page loads successfully
|2|Account creation|Registration successful
|2.1|Account login|Login successful
|3|Search|Search page loads successfully
|3.1|Filtered search|Search reloads with filter parameters
|3.2|Liking/Saving dog profile|Like action saves dog to user’s account
|3.3|Disliking/Skipping dog profile|Skip action loads new dog profile
|3.4|View more information|View more info action reveals extended dog profile information
|3.5|Linking/accessing dog PetFinder page|Link on dog profile leads user to dog’s adoption page on PetFinder.com
|4|Saved dog profiles page|Page loads list of dog profiles user has saved to their account

### Test Plan

**Objective**
The Test Plan will describe the team’s methodology, documentation, cycle, and process for testing tasks during the course of the project, including what features will require testing across the project development.

**Methodology**
Each week, Mahmmoud will meet and discuss the conduct unit tests on the application. The tester will list the features being tested, the requirements, assumptions, and steps taken to perform the test with an expected. After the test is performed, the tester will compare the expected results to the actual results, note what went wrong, and re-conduct testing to solve or find the root cause of the issue.

List of features to be tested
* User account creation
* User account login
* Basic search
* Filtered search
* Skipping dog profile
* Liking/Saving dog profile
* Adding and viewing saved dogs page
* Viewing more information
* Linking and accessing dog PetFinder page



