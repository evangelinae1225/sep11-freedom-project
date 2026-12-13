# Tool Learning Log

## Tool: Firebase

## Project: **Wishing Sim** 

October: 
---

### 10/25/26:
* Today I mainly researched the [Firebase Website](https://firebase.google.com/) 
    
* Firebase allows you to build, manage, and scale web and mobile applications
    * Cloud Firestore 
        * Document database
    *Realtime DataBase
        * Cloud hosted database that syncs data across all users
    * Data Connect
        * SQL based database powered by Cloud SQL
    * Firebase authentication
        * Quickly sets up secure sign in using email, phone numbers, and third party provdiers
    * Firebase App Check
        * Protects backend resources and APIs from abuse
    * Cloud Storage
        * Allows uploading and store user generated content like images, audio, and videos directly through client SDKs
There are more, but these are the general ones.

November: 
---
### 11/02/2026:
* I found a video playlist that will help me learn how to use Firebase, and I will actually follow what it has me to do, and here is the repo where each branch is one lesson on firebase so i can learn the basics!
    * [Youtube Playlist](https://www.youtube.com/watch?v=9zdvmgGsww0&list=PL4cUxeGkcC9jERUGvbudErNCeSZHWUVlb)
    * [Github Repo](https://github.com/iamshaunjp/Getting-Started-with-Firebase-9)

Lesson two: Setting up Webpack
- Webpack will help with running Firebase
- I learned that Node is pre-installed on all GitHub Codespaces
- Here is the GitHub repo where I will tinker with Firebase:
    - [repo](https://github.com/evangelinae1225/firebase-tinker1)
- Installed Webpack as well. It took so long because I realized at the last minute it would be better to make it in a separate repository
- I will start Lesson three later today or tomorrow


### 11/03/2026

Lesson Three: Setting up Firebase

- I created a project on Firebase itself and added it to my repo
- The video was working in Firebase nine, so I had to edit my code when I installed Firebase so that it overrides any new versions, and I had to look up how to change my `package.json` file so that it downloads with zero vulnerabilities 
- connected front end to back end 

### 11/16/2026 
- I figured out a way to add a GitHub repository within a repository. I used GitHub submodules! So now it is easier for people to find where I tinker! It is [here](https://github.com/evangelinae1225/firebase-tinker1/tree/e6b07c0bdfca45a2873885a69d66783564ef4b77/firebase-tinker)

### 11/22/2026 

Lesson Four: Firestore Setup & Fetching Data

- I created a Firestore Database 
- Created a collection in the Firestore Database
    - Created documents in that collection
        - A property is a field
            - In the video example, we used the title of a book or author
        - You can also say the data type of something, like if it is a string or boolean
        - Create Document IDs (might be helpful for remembering the characters each person gets)
- Back to coding and not setting up:
    - Imported Firestore function so we can see it in the front end        
    - You will always write `get` then whatever service you need, for example `getFirestore` 
    - `const db = getFirestore()`: db represents the database, and if we want to get data, we use this constant 
    - `const colRef = collection(db, 'books')`: I imported the collection and pulled the specific database I need, which I called "books" 
    - We got data from the doc and pushed it into an array
    
    Before: I had this code where I checked the console for data. It was messy and didn't show what I needed: 
    
    ``` js
    getDocs(colRef)
      .then((snapshot) => {
        console.log(snapshot.docs)
      } )
    
    ```
     <img src="images/firebase_console_image_before.PNG">
    
    After: I made it specific so it gets the document and ID and makes it look cleaner. Here is the code: 
    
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

  - Added Firebase and Anime.js to [main project](https://github.com/evangelinae1225/sep11-freedom-project-app)
  - I made sure the node modules were hidden from GitHub

December: 
---

  ### 12/06/2026
Lesson 5: Adding & Deleting Documents

- Before I can code a function related to adding and deleting documents, I first had to create a front end. So I had to use my knowledge of HTML
- I used the code below to create a form that asks users for input:

``` html 
  <form class="add">
      <label for="title">Title:</label>
      <input type="text" name= "title" required> 
      <br>
      <br>
      <label for = "author">Author:</label>
      <input type="text" name= "author" required> 
      <br>
      <br>
      <button>add a new book</button>
  </form>

  <br>
  <br>

  <form class="delete">
    <label for="id">Document id:</label>
    <input type="text" name= "id" required> 
    <br>
      <br>
    <button>delete a book</button>
  </form>

``` 

- Here is how the front end turned out: 

- <img src="images/making_buttons_firebase.PNG" width = 300px >

- Then I had to write the actual Javascript code so it updates the documents in firebase. Below will be my code and also comments explaining what each part does: 

``` js
// adding documents

const addBookForm = document.querySelector('.add') // stores the add form we made into a constant
addBookForm.addEventListener('submit', (e) => { // fires function when form is submited
  e.preventDefault()

  addDoc(colRef, {  // first argument is collection which is stored in the 'colRef' const
    title: addBookForm.title.value, // second argument we get the inputs from the form and value
    author: addBookForm.author.value,})
  .then(() => { // after form is completed, it resets it 
    addBookForm.reset()
  })
})

// deleting documents

const deleteBookForm = document.querySelector('.delete') // stores the delete form we made into a constant
deleteBookForm = document.addEventListener('submit', (e) => { // fires function when form is submited
  e.preventDefault()

  const docRef = doc(db, 'books', deleteBookForm.id.value) // the function searches the database, collection, and ID

  deleteDoc(docRef)
   .then(() => { // after form is completed, it resets it 
    deleteBookForm.reset()
  })
})
```

- I am so happy my project actually does something now! 


### 12/12/2026

Lesson 6: Real Time Collection Data

When I created a document and deleted my document, I had to reload the page to see the updated collection of my documents. So the video taught me how to use the snapshot feature, so I won't have to reload the page. Here is my code, and the comments say what it does!  

``` js
onSnapshot(colRef, (snapshot) => { // Runs once first, then runs everytime there is change and send new snapshot
  let books = [] // adds new object to the books array
  snapshot.docs.forEach((doc) => { 
  books.push({...doc.data(), id: doc.id}) // get data and id
  })
  console.log(books)
}) 
```

Lesson 7: Firestore Queries 

- Before I even started coding, I wanted to know what a query is because I was genuinely confused.
  - A Query is when you request information from a database 
  - A Firebase Query helps filter and sort data, and then fetch it from the Database 

- Now that I understand what I am going to do, I followed the video's instructions: 

Here is how I wrote the query: 

``` js 
// queries 
const q = query(colRef, where("author", "==", "muneyuki kaneshiro")) // says search in specific collection & `where` helps sort out info like by a specific author(example: muneyuki kaneshiro)

```
That specific query is telling me to only show books whose author is Muneyuki Kaneshiro. So before, the console showed: 

``` 
(4) [{…}, {…}, {…}, {…}]
0: {author: 'hajime komoto', title: 'mashle', id: '1RLuA2QlSwsm506UzTe3'}
1: {author: 'muneyuki kaneshiro', title: 'Bluelock: Episode Nagi', id: '1kUWRKBxW2sP593supfg'}
2: {author: 'muneyuki kaneshiro', title: 'bluelock', id: '1nzfc0CFLw0dkUmURlKw'}
3: {author: 'tatsuki fujimoto', title: 'chainsaw man', id: 'VfeyVANbdU6jLEDDHyHU'}
length: 4

```

and now it shows: 

``` 
(2) [{…}, {…}]
0: {title: 'Bluelock: Episode Nagi', author: 'muneyuki kaneshiro', id: '1kUWRKBxW2sP593supfg'}
1: {author: 'muneyuki kaneshiro', title: 'bluelock', id: '1nzfc0CFLw0dkUmURlKw'}
length: 2
```










<!-- 
* Links you used today (websites, videos, etc)
* Things you tried, progress you made, etc
* Challenges, a-ha moments, etc
* Questions you still have
* What you're going to try next
-->
