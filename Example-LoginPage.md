A worked example of how to write a script, with some common problems.

Login Page
We have a login page with a username box and a password box.  There's a log in button too, but it is invisible until the user types a username and password.
Sometimes the button takes a little while to show.

The page code looks something like this:
```
<html> 
  <body>
    <label for="5cf29_username_a27">Username</label>
    <input type="text" id="5cf29_username_a27" />

    <label for="2f54_password_7cd">Password</label>
    <input type="password" id="2f54_password_7cd" />
  
    <a id="4786_login" href='#' style="visibility: hidden;">Log in</a>
  
  <script>
  setInterval(ShowLoginBox, 2000);
  
  function ShowLoginBox() {
	  var usernamebox = document.getElementById('5cf29_username_a27');
	  var passwordbox = document.getElementById('2f54_password_7cd');
	  var loginbutton = document.getElementById('4786_login')
	  if(usernamebox.value === '' || passwordbox.value === '') {
	    loginbutton.style.visibility = 'hidden';
	  }
	  else {
		loginbutton.style.visibility = 'visible';
	  }
  }
  
  </script>
  
  </body>
</html>
```

Note: If you're not reasonably happy with reading HTML, you should learn it to help with writing tests - the stuff you need to understand is immediately under "body" but you probably don't 
need a good understanding of the stuff from `<script>` onwards.

Using Chrome DevTools, we can find a couple of selectors for the controls, but they're not very good:
| Element          | ID                 | XPath                           | Full XPath            |
| ---------------- | ------------------ | ------------------------------- | --------------------- |
| Username textbox | 5cf29_username_a27 | `//*[@id="5cf29_username_a27"]` | `/html/body/input[1]` |
| Password textbox | 2f54_password_7cd  | `//*[@id="2f54_password_7cd"]`  | `/html/body/input[2]` |
| Login link       | 4786_login         | `//*[@id="4786_login"]`         | `/html/body/a`        |

The ID field looks automatically generated, so we have no idea if it'll change between software versions, and we don't want to spend all our time just changing IDs for every release.
The Chrome generated XPath has the same problem.
The Full XPath is not ideal because of its reliance on relative positioning - for example, if a new version of the software added a "Forgot password" field:
```
<a href='ForgotPassword'>Forgot password</a>
```

Now the XPath for the login link would change to:
`/html/body/a[1]`

And the old selector without the index number would match both the login link and the forgot password link.

So it may be better to build XPath queries to get to these elements by working out better queries - this is somewhat of a judgement call however.  For example, I might reasonably think
we're never going to have two fields on the page named "username" so I might choose to do something like:
`//label[text()='Username']/following-sibling::input`
I.e. "Find a label with text Username and find the next input field at the same level"

This will not break if the ID changes, and will not change if the element moves up or down (as long as the label for it is still adjacent), does not break if you add additional labels or textboxes,
and does not break if you moved the box and label inside a new div for better layout.  However, it DOES break if your app is localised so that the label can show in another language, so 
the decision to use a selector like this should always be carefully considered.

One more requirement to consider for our demo is that an admin user once logged in will be directed to an admin page, but any other user will go to a welcome screen.

# Designing our tests
There are two ways round that tests can be designed - top down, or bottom up.  Top down means design the tests you want to build first, then work out what the functions are to support it,
bottom up means design the functions you think you'll need first then work your way up to the test design.  As you gain experience in writing tests you'll probably not stick exclusively to
one or the other, but initially I'd suggest you do top down so that you avoid writing functions you might not even need.

## Tests for the login page
The first step is to define the scenarios ("tests") you want to run:
```
test | As a user, I can log in and get to the welcome page
  todo
  
test | As an administrator, I can log in and get to the admin page
  todo

test | As a user, if I type the wrong password I see an access denied message
  todo  
  
test | When I type a username and password, the log in button should show
  todo
  
test | When I clear the username and password box, the log in button should hide
  todo
```

Next, start to fill in the details.  At this level, I try to write tests to NOT use parameters so that they read more easily and can be reviewed by stakeholders such as clients or business analysts
who may not understand parameters and arguments.

```
test | As a user, I can log in and get to the welcome page
  given I open the login page
  when I type in valid credentials for bob
  and I click log in
  then I should be on the welcome page
  
test | As an administrator, I can log in and get to the admin page
  given I open the login page
  when I type in valid credentials for admin
  and I click log in
  then I should be on the admin page

test | As a user, if I type the wrong password I see an access denied message
  given I open the login page
  when I type in invalid credentials
  and I click log in
  then I should be on the login page
  and an access denied message should show
  
test | When I type a username and password, the log in button should show
  given I open the login page
  when I type in any credentials
  then the log in button should be visible
  
test | When I clear the username and password box, the log in button should hide
  given I open the login page
  when I type in any credentials
  then the log in button should be visible
  when I delete my credentials
  then the log in button should not be visible
```

Now we effectively have a list of functions to start writing so that these tests become executable.  There may or may not be common things behind these statements - my advice is to avoid
the temptation to "optimise" them by writing the exact same sentences unless it makes sense - i.e. write the tests so that they make sense in plain English and can be reviewed by a client
or similar, do not (yet) write anything more complicated.

Next, we start defining the functions.  These could be in a separate file, something like "login page functions.stpp".  If you follow this approach, remember to add an include to the test file:
```
include | login page functions.stpp
```

Functions:

_Design Note: It'd be good to have a compiler mode that reads some tests only and generates appropriate function definitions / controls / urls..._

```
function | given I open the login page
	open | ${login page url}

function | when I type in valid credentials for bob
	input credentials | username=bob | password=alligator
	
function | and I click log in
	wait for login button to show
	click | ${login page login button}
	
function | then I should be on the welcome page
	assert url | ${welcome url}
	
function | when I type in valid credentials for admin
	input credentials | username=admin | password=secretpassword
	
function | then I should be on the admin page
	assert url | ${admin url}
	
function | when I type in invalid credentials
	input credentials | username=nobody | password=wrongpassword
	
function | then I should be on the login page
    assert url | ${login page url}
	
function | and an access denied message should show
	verify element visible | ${login page access denied message}

function | when I type in any credentials
	input credentials | username=nobody | password=wrongpassword
	
function | then the log in button should be visible
    wait for login button to show
	verify element visible | ${login page login button} 

function | when I delete my credentials
	input credentials | username= | password=
	
function | then the log in button should not be visible
    wait for login button to hide
    verify element not visible | ${login page login button} 

```

You can see that some functions used in the tests had the exact same names, so don't need to be written twice.  Some of these functions in turn rely on other functions - whether to define functions using other
functions or not is a judgement call where the right answer is "do whatever makes it easiest to understand" and to a lesser extent "do whatever results in the least code to write"

So defining the next set of functions and the variables/controls we're using above:
```

url | Base Url | www.example.com # Define a base url separately to other things so you can easily switch environment e.g. MyQASite.com or MyTestSite.com or ClientName.com for particular clients.
url | login page url | ${Base Url}/Login
url | welcome url | ${Base Url}/Welcome
url | admin url | ${Base Url}/Admin

control | login page login button | xpath=//a[text()='Log in']
control | login page username textbox | xpath=//label[text()='Username']/following-sibling::input
control | login page password textbox | xpath=//label[text()='Password']/following-sibling::input
control | login page access denied message | id=access denied message

function | input credentials | username | password
	type | ${login page username textbox} | ${username}
	type | ${login page password textbox} | ${password}
 	
function | wait for login button to show | max wait = 5000 | expected wait = 1000
	start stopwatch | login button timer
	wait for element visible | ${login page login button} | timeout=${max wait}
	stop stopwatch | login button timer
	# Report a non-breaking error if the login link took longer than 1s to show.  Doesn't affect further execution of test if this fails though.
	verify stopwatch | ${expected wait} 
	
function | wait for login button to hide | max wait = 5000 | expected wait = 1000
	start stopwatch | login button timer
	wait for element not visible | ${login page login button} | timeout=${max wait}
	stop stopwatch | login button timer
	verify stopwatch | ${expected wait} 
	
```

Now the tests should basically work, but the scripts can still be improved.  For example, if I add this test, it should not be valid:
```
test | Do something I can't do
  when I type in valid credentials for bob
  and I click log in
  then I should be on the welcome page
  when I type in valid credentials for admin
```

We know that the last line here can't possibly be right - the "should be on the welcome page" will break the test if not true, so the typing of credentials again makes no sense.
The test can run, but will definitely not work because the username and password boxes will not exist on the welcome page, so we'll get some sort of element not found exception
(exact error will depend on the export format - C# would give different errors to SeleniumIDE for example)
We have two options here:
1. Let the test fail anyway - it could still be valid to break here if you wanted to do something like "check the username box is no longer shown on the page"
2. Add pre and post conditions so WigWam will detect the logic error in the code and tell you before execution of the code.

We'll do number 2 as an example here.  So ignoring the tests above, all our functions will look like:
```
function | given I open the login page
	open | ${login page url}
	post | Page | Login # After running, this function will always guarantee to leave you on the Login page.
	post | Login Page Login Button | Hidden

function | when I type in valid credentials for bob
    # This function ONLY makes sense if you're on the login page.
	pre | Page | Login 
	input credentials | username=bob | password=alligator
	
function | and I click log in
	pre | Page | Login
	wait for login button to show
	click | ${login page login button}
	
function | then I should be on the welcome page
	assert url | ${welcome url}
	post | Page | Welcome 
	# There's a chance login failed, but the assert above here means the test would fail if we weren't on the welcome page, therefore we make the guarantee
	# that if this function executed without error you'd be on the welcome page.
	
function | when I type in valid credentials for admin
	pre | Page | Login
	input credentials | username=admin | password=secretpassword
	
function | then I should be on the admin page
	assert url | ${admin url}
	post | Page | Admin
	
function | when I type in invalid credentials
    pre | Page | Login
	input credentials | username=nobody | password=wrongpassword
	
function | then I should be on the login page
	pre | Page | Login
    assert url | ${login page url}
	post | Page | Login
	
function | and an access denied message should show
	pre | Page | Login
	verify element visible | ${login page access denied message}

function | when I type in any credentials
	pre | Page | Login
	input credentials | username=nobody | password=wrongpassword
	
function | then the log in button should be visible
	pre | Page | Login
    wait for login button to show
	verify element visible | ${login page login button} 
	post | Login Page Login Button | Visible
	
function | when I delete my credentials
	pre | Page | Login
	input credentials | username= | password=
	
function | then the log in button should not be visible
	pre | Page | Login
    wait for login button to hide
    verify element not visible | ${login page login button} 
	post | Login Page Login Button | Hidden

function | input credentials | username | password
	# Of interest here - by specifying that all functions that use "input credentials" must already be on the login page,
	# we don't actually need to add the pre to all the users of this function - WigWam will work this out implicitly
	# However, it's good practice to specify it anyway to ensure the tests are easy to read.
	pre | Page | Login
	type | ${login page username textbox} | ${username}
	type | ${login page password textbox} | ${password}
 	
function | wait for login button to show | max wait = 5000 | expected wait = 1000
	pre | Login Page Login Button | Hidden
	start stopwatch | login button timer
	wait for element visible | ${login page login button} | timeout=${max wait}
	stop stopwatch | login button timer
	# Report a non-breaking error if the login link took longer than 1s to show.  Doesn't affect further execution of test if this fails though.
	verify stopwatch | ${expected wait}
	post | Login Page Login Button | Visible
	
function | wait for login button to hide | max wait = 5000 | expected wait = 1000
	pre | Login Page Login Button | Visible
	start stopwatch | login button timer
	wait for element not visible | ${login page login button} | timeout=${max wait}
	stop stopwatch | login button timer
	verify stopwatch | ${expected wait} 
	post | Login Page Login Button | Hidden

```

Pre and Post conditions become more important to specify in larger test suites so that functions can have more similar names and still be distinguished easily, but on smaller test suites
they aren't always needed.  Consider keeping your test files small if possible, but you may also consider splitting into multiple files - for example, if I have 20 functions for helping
to work with the login page, and 20 functions for the welcome page, and 20 functions for the admin page, I'd expect to split them into 3 or more files.  The tests that then deal with login
will only import the login page helper functions, not all the functions you've written, thus will be easier to manage.
