# Tool Learning Log

## Tool: FireBase

## Project: **Wishing Sim** 

---

### 10/25/X26:
* Today I mainly researched the [Firebase Website](https://firebase.google.com/) 
    
* Firebase allows to build, manage, and scale web and mobile applications
    * Cloud Firestore 
        * document data base
    *Realtime DataBase
        * cloud hosted database that suncs data across all users
    * Data connect
        * SQL based database powered by Cloud SQL
    * Firebase authentication
        * quickly sets up secure sign in using email, phone numbers and third party provdiers
    * Firebase App Check
        * protects backend resources and apis from abuse
    * Cloud storage
        * Allows to uploud and store user generated content like imagess audio and videos directly through client SDKs
There are more but these are the general ones.

### 11/02/2026:
* I found a video playlist that will help me learn how to use firebase and I will actually follow what it has me to do, and here is the repo where each branch is one lesson on firebase so i can learn the basics!
    * [Youtube Playlist](https://www.youtube.com/watch?v=9zdvmgGsww0&list=PL4cUxeGkcC9jERUGvbudErNCeSZHWUVlb)
    * [Github Repo](https://github.com/iamshaunjp/Getting-Started-with-Firebase-9)

Lesson two: Setting up Webpack
- Webpack Will help with running firebase
- I learned that Node is pre-installed on all github codespaces
- Here is the github repo where I will tinker with firebase:
    - [repo](https://github.com/evangelinae1225/firebase-tinker1)
- Installed Webpack, as well It took so long because I last minute realized it would be better to make it in a seperate repository
- I will start Lesson three soon later today or tomorrow


### 11/03/2026

Lesson Three: Setting up firebase

- I created a project on firebase itself and added it to my repo
- The video was working in Firebase nine, so I had to edit my code when I installed firebase so that it overrides any new versions and I had to search up how to change my `package.json` file so that it downloads with zero vulnerabilities 
- connected front end to back end 

### 11/16/2026 
- I figured out a way to add a github repository, within a reposiory. I used github submodules! So now it is easier for people to find where I tinker! It is [here](https://github.com/evangelinae1225/firebase-tinker1/tree/e6b07c0bdfca45a2873885a69d66783564ef4b77/firebase-tinker)

### 11/22/2026 

Lesson Four: Firestore Setup & Fetching Data

- I created a Firestore Database 
- Created a collection in the Firestore Databse
    - created documents in that collection
        - a property is a field
            - in the videos example we used the title of a book or author
        - you can also say the datatype of something like if it is a string or boealn
        - Create Document ID's (might be helpful for remebering the charachters each person gets)
- Back to coding and not setting up:
    - imported fire store function so we can see it in the front end        
    - you will always write `get` then whatever service you need for example `getFirestore` 
    - `const db = getFirestore()` db represents database, and if we want to get data we use this constant 
    - `const colRef = collection(db, 'books')` I imported the collection, and pulled the specific database I need which I called "books" 
    - we got data from doc and pushed it into array
    
Before: I had this code where I checked the console for data it was messy and didn't show what i needed: 

``` js
getDocs(colRef)
  .then((snapshot) => {
    console.log(snapshot.docs)
  } )

```
 <img src="images/firebase_console_image_before.PNG">

After: I made it specifc so it gets the document and Id and makes it look cleaner, here is code: 

``` js

getDocs(colRef)
  .then((snapshot) => {
    let books = [] // adds new object to the books array
    snapshot.docs.forEach((doc) => {
      books.push({...doc.data(), id: doc.id}) // get data and id
    })
    console.log(books)
  } )

``` 
<img src="images/firebase_console_image.PNG" >


### 11/23/2026

- Combined AnimeJs and Firebase in the main app

<!-- 
* Links you used today (websites, videos, etc)
* Things you tried, progress you made, etc
* Challenges, a-ha moments, etc
* Questions you still have
* What you're going to try next
-->
