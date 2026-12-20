# Entry 2
##### 12/18/2026
---
## Content: 

### How I was Learning FireBase: 

 I was learning [Firebase](https://firebase.google.com/) through a [Youtube Playlist](https://www.youtube.com/watch?v=9zdvmgGsww0list=PL4cUxeGkcC9jERUGvbudErNCeSZHWUVlb) made by **Net Ninja**. Throughout these past couple weeks, i've been learning how to connect the frontend and backend using firebase with generally simple code. I learned how to add documents from my website and also delete them. Here the example of the code below: 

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

Above is my code, and there are comments explaining what each part is doing, so in the future, when I want to implement this code in my project, I understand what to use. 
As well, I also wrote code where I get information about my collection when it is changed, without needing to reload my website. The example of the code below: 

``` js 
// real time collection data
onSnapshot(q, (snapshot) => { // Runs once first, then runs every time there is a change and sends a new snapshot
  let books = [] // adds new object to the books array
  snapshot.docs.forEach((doc) => { 
  books.push({...doc.data(), id: doc.id}) // get data and id
  })
  console.log(books)
}) 
```

This will be useful If i want to track live updates within the game in general. This means I can use this code to show the user the history of which charachter they recieved. 

### My Freedom Project Goal over break: 

My freedom project goal over the break is to complete the playlist I was watching on learning Firebase so I can try experimenting on my actual project. Since I have a couple videos left, during the break, I will have time to complete them. So when I finish the playlist, I will have general understanding of how to use firebase and how to implement what I learned. With what I already know, I have an idea where I want to create a collection, and each document would be the charachters that are going to be in the game. As well, I might work more on character design, so my partner and I would have something to work with. 


## Engineering Design Process
I am still on the first step of the engineering design process because I haven't done much research on the issue that I have been making my project for. So far I've been mostly learning my tool, so that by the end of the year, I have a general understanding of it. The next step for me, would be to do more research on gambling addictions and also implement the information I learned to create a better website to solve this issue. The main reason for this game is to give users the excitement of gambling, without wasting any actual money, which will do less harm in the long run. 




## Skills

### Communication 

One Skill I learned throughout this time was communication. Despite not directly working on the project, my partner and I communicated about what have we learned with our tools and how we can use the knowledge we gained. For example, my partner explained how she is learning how to do the animation of when you recieve a charachter, and what can she do to make our ideas a reality. I explain how I can use firbase to help users see what characters they received through collections. We also had to communicate the due dates for designs of charachters so we can stay on track and have charachters to work with while programming the actual freedom project. 



### Creativity 

Another skill I learned is creativity. For the game, I had to think of charachters design for 2 charachters of the four my partner and I wanted to create. For each charachter I had to make them have unique features but also fit the personality. We wanted to have charachters based of playing cards. I recieved the suits of Diamonds and Clubs. So I had to imagine these suits as human beings. For clubs, my character looks similar to a lepercon since clubs remind me of clovers. As well, we are trying to make the charachters magic looking. For diamonds, I made my charachter look sharp, and even have a sword as a weapon because diamonds have sharp edges. As well, I gave her a light blue and white color scheme because those are the general colors, natual diamonds are assoisiated with in drawings.  




## Summary 





[Previous](entry01.md) | [Next](entry03.md)

[Home](../README.md)

