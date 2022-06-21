### Promises

In JavaScript every line of code executes immediately-with no pauses, nothing goes to sleep, expect that setTimeOut and setInterval will only defer the code execution but does not put anything to sleep.

In this case if we make any request to Interne, JS will wait until that request has resolved and then will the next line of code execute.  
Sometimes these request take long time to resolve

### 3 States of Promises
1. unresolved/pending- waiting for something to finish
2. resolved - something finished and it all went okay
3. rejected - something finished and something went bad

### Promises terms
1. status 'resolved'
2. then (register callback functions)

3. status' rejected'
4. catch (register callback functions)

### Examples
* Promises works more with http requests.
* Empty shell of promise

   const promise = new Promise(()=>{ }); // return pending status

* To resolve or reject                                                
const promise = new Promise((resolve, reject)=>{ 
  resolve();
  reject();
});

* then and catch

promise
  .then(()=> {
    console.log('finished');
  })
  .then(()=>{
    console.log('chaining multiple callbacks')
  })
  .catch((error)=> {
     console.log(error)
   })
 
### How to use Promises with Fetch
url = "https://jsonplaceholder.typicode.com/posts/";
fetch(url)
.then(response => response.json())
.then(data => console.log(data))
.catch(error => console.log("Something" + error))

* use axios instead of fetch
* Axios - https://www.youtube.com/watch?v=NqdqnfzOQFE
request config - [https://axios-http.com/docs/req_config]
https://axios-http.com/docs/intro

Original doc - https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise