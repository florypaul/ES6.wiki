In the below example for making ajax call if method is not passed then ajax will automatically make it a GET call. 

function makeAjaxRequest(url, method){
  if(!method){
     method = 'GET';
  }
}

makeAjaxRequest('google.com');
makeAjaxRequest('google.com', 'GET');

### instead of adding a condition to check if the argument is undefined we can directly assign default value to an argument

function makeAjaxRequest(url, method = 'GET'){
  return method;
}

makeAjaxRequest('google.com'y, 'POST');
makeAjaxRequest('google.com', 'GET')

Example - old function sum(a, b) {
  if (a === undefined) {
    a = 0; 
  }
  
  if (b === undefined) {
    b = 0; 
  }
  
  return a + b;
}


new 

function sum(a=0,b=0) { // default value of 0 to a and b arguments
  return a + b;
}

sum(5,1)