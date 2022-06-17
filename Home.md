Welcome to the Wigwam wiki!

_Please note that documentation is not yet complete, and some features are still in development_

WigWam is an automation test language which is desinged to be easy to write and maintain.
[Why WigWam?](Why-Wigwam)
[Command Reference](Command-Reference)

# Quick Start
## Writing a test

Here's a simple hello world program in WigWam.  It'll simply print "hello world" to a console.

```
test | say hello
	echo | hello world
```

To run this code, create a .tpp file containing the code, then run the WigWam console app with your file as a parameter.

Alternatively, run the code in the WigWam online editor.

_Note: above two options not yet working at time of writing - I'm writing docs early to help drive testing_

The online editor has different output modes:
1. Console - Translates tests one by one into plain English descriptions of what should happen if the script is run.
2. Selenese - Translates code to Selenese, which is very similar to WigWam.  More structured than Console mode.
3. Json - Gives a Json representation of the script, useful if you want to do further processing in another tool we don't export to
4. C&#35; - Gives a C&#35; representation of the script
5. SIDE - Gives a .side file representation of the script, so that it can be exported and run in SeleniumIDE

## Comments
Lines that start with a hash are comments which are ignored by WigWam.
Lines with content, like tests or instructions, may contain a hash to indicate that the comment should be retained and used in the output.

For example:
```# This comment will be ignored in the output
test | say hello
	echo | hello world # This text will be included in the output from this file as a "description" for the echo instruction
```

## Tests

## Commands
Commands are built in instructions to do something.
See [Command Reference](Command-Reference) for the full list.

### Arguments

Typically, a command has a name, and 0, 1 or 2 "arguments" i.e. extra pieces of data specifying something.
For example, the echo command prints information and has a single argument specifying what to print:
` echo | hello world `
Here, echo is the command, and hello world is the argument.

` click | id=logInButton `
Here, click is the command, and id=logInButton is an argument which specifies what to click.

` type | id=username | bob `
Here, we want to type into the username field the word bob - the first argument is id=username and the second is bob.

Arguments may or may not be named and in the same order, and may or may not be needed.  For example, above, echo KNOWS that the only argument it needs is what to print, so 
it's simple to write.  Similarly, click knew that it requires a single argument, so interprets it correctly.

However, type is more interesting - normally the arguments are "what to type into" then "what to type", but they *can* be specified the other way round if you do so explicitly:
` type | value=bob | id=username `
This will do the same as the type instruction above.

However, consider the following code:
` type | bob | id=username `
Does this mean "type bob into the username field" or does it mean "type id=username into the bob field"?  This is therefore invalid code.

Some commands have optional arguments, for example echo:
` echo `
This code will print a blank line.

## Variables
Variables can be used to store data as a script runs.
This can be useful for storing what has happened for later use, for example:
```
test | Create a new user and check they can log in
open | NewUser.htm
click | id=generateNewUserButton # Click on the new user button to create a new user with a random username
store | id=username | ${generated username} # Read the generated user name and store it in a variable named ${generated username}
open | Login.htm
type |id=username | ${generated username} # Type the generated user name into the user name field on the login screen
```

Variables (and also controls) should be wrapped in ${ and } so that WigWam recognises that it should substitute something in.

## Controls
Controls are used to store the selector criteria for things on a web page.
Controls can be defined outside of tests and functions only.

```
control | name=Login Button | id=login

test | click log in
	click | ${Login Button}

```


## Functions
Functions can be created to simplify scripts, especially where there are common tasks.

```
test | I can log in
	log in as bob

test | Bob can send contact emails to admin
	log in as bob
	send email to admin

function | log in as bob
	open | login.htm
	type | id=username | bob
	type | id=password | alligator
	click | id=login

function | send email to admin
	open | contact.htm
	click | id=sendemail
```
Above, there are two tests which both rely on logging in as Bob first, but instead of both containing the instructions on how to do so, they reference functions instead.

### Parameters
Functions can specify parameters that alter their behavior - i.e. what arguments should be used when using a function.

```
test | Bob can log in
	log in | bob | alligator

test | Joe can log in
	log in | username=joe | password=qwerty
	
test | Fred can log in
	log in | password=iamgod | username=fred
	
function | log in | username | password
	open | login.htm
	type | id=username | ${username}
	type | id=password | ${password}
	click | id=login
	
```

Parameters can be made optional by specifying a default value.
```
test | Say hello
	say hello

test | Say hello to bob
	say hello | bob

function | Say hello | to=world
	echo | hello, ${to}

```

### Returning results from functions
Functions can set values of variables too.

```
Test | Generate user name then say hello
	Generate User name | ${user name}
	Say hello | ${user name}

Function | Generate User name | ${user name}
	store | id=username | ${user name} # Store whatever is in the username text box into the user name variable
	
Function | say hello
	echo | hello, ${user name}

```

Unlike some other programming languages, there can be multiple values returned from a function.  (The C# equivalent of this is that parameters are passed by reference)

Note that to return a value from a function, the argument passed in must be a variable.  The below code will not work:

```
Test | Generate user name then say hello
	Generate User name | Bob
	Say hello | ${user name}

Function | Generate User name | ${user name}
	store | id=username | ${user name} # Store whatever is in the username text box into the user name variable
	
Function | say hello
	echo | hello, ${user name}

```
Here, the result of the function will be stored into a variable called Bob rather than one called user name.

## Functions with the same names
Functions can have the same name as each other as long as they have different non-optional arguments OR different pre conditions (see below).

```
test | my demo
	Click a button | xyz # not valid code - how do we distinguish between the functions?
	Click a button | username = bob
	Click a button | button to click = login button
	
function | Click a button | username
	echo | ${username} clicked a button!
	
function | Click a button | button to click
	echo | Clicked the ${button to click} button!
```

## Pre and Post Conditions
Sometimes, the function name and arguments need to be the same, but the context you use them in is different.
Adding pre conditions means you aren't allowed to use a function unless a previous function set you up to do so with a post condition.

For example, the contact page should not be visible unless you log in:
```
test | I can contact
	open contact page
	
function | open contact page
	open | contact.htm
```
Here, WigWam will not spot the error that you should have logged in first.  Adding a pre condition makes the function call into an error:

```
test | I can contact
	open contact page
	
function | open contact page
	pre | logged in | yes
	open | contact.htm
```

Now, the open contact page line in the test will be an error because you can't use the function until you've logged in.

So to fix the error, you need to tell WigWam when you log in:
```
test | I can contact
	log in
	open contact page
	
function | log in
	type | id=username | bob
	type | id=password | alligator
	click | id=login
	post | logged in | yes
	
function | open contact page
	pre | logged in | yes
	open | contact.htm	
```

Pre: You can't use the function until this condition has been met
Post: At the end of this function, this condition will be fulfilled.

Note: for style reasons I've put the post at the bottom of the test, but it can be placed anywhere.  However, it will always be run LAST even if put at the top of the function.

Pre and Post conditions are viral in nature - for example:
```
test | I can contact
	open contact page
	
function | open contact page
	open page | page=contact.htm
	
function | open page | page
	pre | logged in | yes
	open | ${page}
```

Above, the open contact page does not have a precondition, but because it uses a function with a precondition, the precondition must be met before the open contact page can be used anyway.
Best practice would be to add the precondition to the open contact page function to make the expected behaviour clearer where possible.

Pre and post conditions can also be used to determine which function to choose when they have the same name.  For example, if we have 2 pages with a submit button but the buttons have different selectors:
```
test | I can log in
	open log in page
	type credentials
	click submit

test | I can contact
	open contact page
	type message
	click submit
	
function | open log in page
	open | login.htm
	post | current url | login.htm
	
function | open contact page
	open | contact.htm
	post | current url | contact.htm 
	
function | click submit
	pre | current url | login.htm
	click | id=login
	
function | click submit
	pre | current url | contact.htm
	click | id=sendmail
```

## Working with multiple Files
At the start of a script, you may use include to reference other files relative to the script you're compiling.

```
include | ASecondFile.tpp
include | /SubDir/AThirdFile.tpp
include | C:\Tests\FourthFile.tpp
```
This will not be supported in the online editor.