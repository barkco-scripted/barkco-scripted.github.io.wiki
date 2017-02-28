# Github

## Create a new repository
Go to https://github.com/new

## Fork a repository
Go to the project you want to fork and click "Fork"

## Command line
```git
git commit -am "a message about the commit" # commit changes
git push origin master                      # push local changes to github
git pull origin master                      # pull github changes to local code
```

# Javascript

## Arrays & Objects
```javascript
var pets = ['cat', 'dog', 'fish'];
var address = {
  full_name: 'Bark & Co',
  street1: '221 Canal St',
  street2: 'Fl 6',
  city: 'New York',
  state: 'NY',
  zip: '10013'
}
var addresses = [
 {
   full_name: 'Bark & Co',
   street1: '221 Canal St',
   street2: 'Fl 6',
   city: 'New York',
   state: 'NY',
   zip: '10013'
 },
 {
   full_name: 'Sherlock Holmes',
   street1: '221B Baker St',
   city: 'London',
   country: 'UK'
 }
]

for(var i=0; i<pets.length; i++) {
  console.log(i + ": " + pets[i]);
}
/**
0: cat
1: dog
2: fish
**/

for(var i in pets) {
  console.log(i + ": " + pets[i]);
}
/**
0: cat
1: dog
2: fish
**/

for(key in address) {
  console.log(key + ": " + address[key]);
}
/**
full_name: Bark & Co
street1: 221 Canal St
street2: Fl 6
city: New York
state: NY
zip: 10013
**/

for(i in addresses) {
  console.log("Address " + i);
  for(key in addresses[i]) {
    console.log("  " + key + ": " + addresses[i][key]);
  }
}
/**
Address 0
  full_name: Bark & Co
  street1: 221 Canal St
  street2: Fl 6
  city: New York
  state: NY
  zip: 10013
Address 1
  full_name: Sherlock Holmes
  street1: 221B Baker St
  city: London
  country: UK
**/
```

## Events with jQuery

```javascript
  $( document ).ready(function() {
    console.log( "The page loaded and is ready for javascript" );
  });

  $('#saveButton').click(function() {
   console.log('The button with id 'saveButton' was clicked');
  });
```

# HTML

## Basic page structure
```
<html>
<head>
  <title>Page Title</title>
  <link rel="stylesheet" type="text/css" href="style.css">
</head>
<body>
<h1>Heading</h1>
<p>Paragraph</p>

<img src='https://scontent-iad3-1.cdninstagram.com/t51.2885-15/e35/16123771_1315960748481926_2273542222332821504_n.jpg' alt='Image tag' width='200px' />


<a href='https://bit.ly/ScriptEd'>Script Ed Link</a>

<ul>
 <li>Unordered</li>
 <li>List</li>
</ul>
<ol>
 <li>Ordered</li>
 <li>List</li>
</ol>

</body>
</html>