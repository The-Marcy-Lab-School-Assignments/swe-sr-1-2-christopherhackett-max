# swe-sr-1-2

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Prompt

You are building an app and have to store data about user profiles. Each user profile is represented by an Object with an `id`, `username` and `password`. Below you will find two ways of grouping together these user objects, an array of objects and an object of objects:
```js
const usersArray = [
  {
    id: 214,
    username: 'Spongebob',
    password: 'dandelion'
  },
  {
    id: 592,
    username: 'Squidward',
    password: 'clarinet'
  },
  {
    id: 723,
    username: 'Patrick',
    password: 'whoareyoupeople???'
  }
]

const usersObject = [
  Spongebob: {
    id: 214,
    username: 'Spongebob',
    password: 'dandelion'
  },
  Squidward: {
    id: 592,
    username: 'Squidward',
    password: 'clarinet'
  },
  Patrick: {
    id: 723,
    username: 'Patrick',
    password: 'whoareyoupeople???'
  }
]
```

Compare and contrast these two options. Which would _you_ choose and why? What are the tradeoffs of each container? Consider how the container you choose makes it easy / difficult to find a user, to iterate through the users, etc...

### Response

I’d go with an array of objects instead of an object of objects because it’s easier to work with, more flexible, and usually less messy overall. With an array of objects, you can loop through everything really easily using a regular for loop or built-in array methods like **.map()**, **.forEach()**, **.find()**, or **.filter()**. Those methods make it simple to modify, copy, or remove specific elements without having to manually handle each one. Arrays also keep their elements in order by index, which is super helpful if the data needs to stay in a specific sequence or if you care about the order of items. On top of that, arrays are kind of the standard way to handle collections of similar data in JavaScript.

An object of objects does have some upsides though. It’s faster to look up items by key since you can directly access them using something like `users[userId]` instead of searching through an array. That can make it really efficient when you’re constantly retrieving specific entries by ID or name. But the trade-off is that it’s more awkward to loop through or manipulate, since you have to use methods like Object.keys() or Object.values() to iterate. It’s also just not as common, which can make the code a little harder to read or maintain if other developers aren’t used to that pattern. Overall, arrays of objects give you a good balance of structure, usability, and flexibility for most use cases.
