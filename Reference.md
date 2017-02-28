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