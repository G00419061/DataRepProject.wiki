# **Overview**

ComicStack is a full-stack MERN-style application allowsing users to:
* Catalogue thier comic book collection virtually
* Upload comic covers images from their phone camera or files
* Sort, search, and edit existing entries
* Display quality of each comic using a 5-star rating system
* Take a comic knowledge quiz og questions pulled from a large database pool

ComicStack is split into:
* Frontend: React + Bootstrap
* Backend: Node.js + Express + MongoAtlas
* Database: MongoDB collections for comics and quiz questions


# **Features**

## Comic Collection
* Add new comics with:
> * Title
> * Issue Number
> * Publisher
> * Published Year
> * Comic Quality (0-5 star star rating)
> * Cover Image (file upload or phone camera)

* Edit existing comics (image preview included)
* Delete comics
* Sort comics by:
> * Lasted Added (default)
> * Alphbetical (A-Z)
> * Star Rating (highest first)
> * Year Released (oldest first)
* Real-time search by title
* Comic cards with cover thumbnails


## Quiz mode
* "Start Quiz" intro screen
* Pulls 10 random questions from large pool of 150 questions stored on MongoDB
* Multiple-choice format
* Answer feedback:
> * Correct answers highlighted green
> * Incorrect answers highlighted red
* Next question button after answer selection
* Final score screen with quiz summary (x/10 correct)
* Restart quiz button


# **Install & Setup**
## Prerequisites
You need:
* Node.js v18+
* MongoDB Atlas account
* Git Installed


# **Using the App**
## Navigation Bar
The navigation bar includes:
* My Collection -> shows all comics in database
* Add -> Allows users to add new entries to the database
* Quiz -> Comic trivia quiz

## Comic Collection page
### Search
Type anything to instantly filter comics by title

### Sorting
Drop-down menu allows sorting by:
* Lasted Added (default)
* Alphbetical (A-Z)
* Star Rating (highest first)
* Year Released (oldest first)

### Comic Cards
Each card shows:
* Cover image
* Title
* Issue Number
* Publisher
* Published Year
* Quality Rating
* Buttons:
> * Edit
> * Delete

## Adding a Comic
Form with included fields:
* Title
* Issue (optional)
* Publisher
* Published Year
* Quality (Star Rating)
* Cover Image Upload
> * Supports mobile camera
> * Base64 stored in DB

## Editing a Comic
* Fields hold exising values unless updated
* Updating image gives live preview
* "Cancel" button returns to list with no changes

## Quiz Mode
### Start Quiz Screen
* Click Start Quiz
* Questions load from database

### Question Screen
* 10 random questions from 150 question pool loaded
* Choose an answer
> * Correct -> Green
> * Incorrect -> Red
* Correct answer always highlighted
* Next Question button appears
* Choices locked after selection

### Results Screen
* Shows Score -> x/10
* Button to restart quiz













 