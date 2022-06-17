Why WigWam?

WigWam is a test language desinged primarily for browser automation (but can be extended for desktop or device testing with plugins).

The Software Quality Pyramid
Top: "Delight our users"           "is the software as easy and flud to use as possible?"   "the buttons could be aligned better on this page", or "the usability here would be better if..."
Middle: "Does the job"             "does the software solve the user's problem, even if it's a bit difficult to use?"
Bottom: "Bug free"                 "does the software crash or produce wrong results"


The Problem
QA people aren't developers (usually).
The best QA people I know are really good at checking for quality at the top of the quality pyramid, which is not about finding bugs and is hard to automate.
The skill set to assess the high quality outputs is NOT the same skill set as it takes to write software.

Typical QA tools make bad assumptions about the people who are doing QA for an organisation - quite often they seem to be targeted at developers, or at SDET (Software Development Engineer in Test), i.e.
to write automated tests you need to learn a framework like Selenium, and also how to write a programming language like C# or Java.

So in my simplistic world, there are 3 types of people with overlapping but different skill sets:
- QA: Good at finding quality issues, not normally good at programming
- SDET: Good at writing test automation, good at finding quality issues, possibly mythical (I've certainly never met anybody with the perfect blend of skill sets)
- Developers: Good at writing test automation (e.g. unit tests), not normally good at spotting quality issues at the top of the pyramid (at least, not in their own work - "I spent weeks working on this and your criticism is that the pixels don't line up perfectly. Don't you understand how the algorithm will solve world hunger? Who cares that there are 50 overlapping text boxes?") 

(Of course, if you're able to find someone who can do all of these and do them all well, hire them, give them lots of money and treat them well because they're few and far between)

Test automation is desirable because it means (theoretically) more time spent on the top of the pyramid, and less manual time doing the bottom because the automation software should spot all the stupid bugs
before the QA person even looks at the software.

I have found that the best people at finding issues are often tasked with writing code to automatically test software, but that they have little time or inclination to learn C# or Java.
This may be less true in bigger organisations that can afford lots of QA resource, but in small and mid sized organisations the QA person is usually responsible for all levels of the quality pyramid.


Wigwam is a new test automation language to try to simplify things for these people.

Why a new language?
This is easiest to explain by inventing some straw men to destroy, so here's a brief summary of the problems with other test automation tools:

Selenium + C# or Java
Pros:
	- Powerful - you can do a LOT of stuff to test because you have the full power of a mature programming language
	- Scripts are neat and tidy in source control such as Git, with excellent integration - see [How do scripts look in git](How-Scripts-Look-In-Git)
Cons:
	- Hard to learn, could take years to get good.  Once you've learnt them, you might even want to switch to doing development rather than QA, so for your organisation, the automation problem still isn't really solved.
	- Hard to structure tests correctly.  You'll learn about things like PageObject, but my finding is that whenever I've tried to do this you spend ALL your time just writing repetative code without really achieveing much.
	- Web Drivers need to be kept up to date in line with your browser version - Chrome auto updates, so in C# you need to update the Chrome WebDriver nuget package to latest to run your tests.  Sometimes this breaks compatibility,
	sometimes you need to run on different machines with different browser versions, so the extra version matching is problematic.
	

[More about C# and Java with Selenium](CSharp-Java-Selenium)
	
Record/Replay Tools - Selenium IDE / Katalon
Pros:
	- Simple to learn
	- Fast to create new tests
	- Extendible with plugins
Cons:
	- Tests tend to break when developers move stuff
	- Plugins are hard to write if you need something custom
	- Poor reuse - poor support for variables and functions.  For example, you have two tests for the login page, one which types the correct password and one which doesn't.  The scripts will be something like:
	- Scripts are very messy in source control systems such as Git, with frequent merge conflicts and hard to read diffs - see [How do scripts look in git](How-Scripts-Look-In-Git)
`
echo | When I use the correct password, and click log in, I should be on the welcome page
type | id=username | bob
type | id=password | alligator
click | id=login
assert | id=pagetitle | welcome, bob
`

`
echo | When I use the wrong password, and click log in, I should still be on the log in page
type | id=username | bob
type | id=password | crocodile
click | id=login
assert | id=pagetitle | log in
`

One day, there's a policy change so instead of using passwords, we use pin numbers.  Now our tests all fail, so have to be updated to look like this:

`
echo | When I use the correct pin, and click log in, I should be on the welcome page
type | id=username | bob
type | id=pin | 1234
click | id=login
assert | id=pagetitle | welcome, bob
`

`
echo | When I use the wrong pin, and click log in, I should still be on the log in page
type | id=username | bob
type | id=pin | 4321
click | id=login
assert | id=pagetitle | log in
`
	
As you can see, the ID of the field to type into changed, so all the tests have to be updated.  Ideally, what you really want here is to use a variable, i.e. rather than typing in what you want to be clicked on
literally, you say "here's where to look to get the control ID"

`
variable | Login Page Password Box | id=password

echo | When I use the correct credentials, and click log in, I should be on the welcome page
type | id=username | bob
type | ${Login Page Password Box} | 1234
click | id=login
assert | id=pagetitle | welcome, bob


echo | When I use the wrong credentials, and click log in, I should still be on the log in page
type | id=username | bob
type | ${Login Page Password Box} | 4321
click | id=login
assert | id=pagetitle | log in
`

Now, when the password box changes, you still have to work out the new ID, but you only change it in one place.  As far as I'm aware, variables are NOT supported like this in Selenium IDE or Katalon.

[More about Selenium IDE and Katalon](SeleniumIde-Katalon)


Cucumber
Pros:
- Test scripts look like plain English, so they can be reviewed by people who are not programmers

Cons:
- Actually making the script RUN still requires a programmer who will take the English like code, and translate it into something that runs in C# or Java, so this doesn't really solve the problem of QA people having to code.
- You have to repeatedly use their keywords even when it doesn't read right - when a test is more than a few lines long, each line starting with words like "given" "when" "then" "and" starts to read badly
- Poor reuse of functions.  A line can have a parameter, but it's quite sensitive to different ways of phrasing things
- Scripts are neat and tidy in source control such as Git - see [How do scripts look in git](How-Scripts-Look-In-Git)

[More about Cucumber](Cucumber)

So finally, to contrast these with WigWam...
WigWam
Pros:
- Tests read like plain English (mostly).  You can write cucumber-like given/when/then statements if you want to, but it's not mandatory.
- Support for functions and variables
- Tests can be translated to their Selenium IDE or C# equivalents
- Tests can be written entirely in WigWam code, so there's no obligation to learn C# or Java to get a running test
- Scripts are neat and tidy in source control such as Git - see [How do scripts look in git](How-Scripts-Look-In-Git)

Cons:
- This is still a programming language, however there's a lot less to learn than when writing C#
- Less powerful than C# or Java unless writing plugins - does not have the capability of doing EVERYTHING they can do out of the box.
- Currently no support for table driven tests
- Tests do not run without export - ultimately you still RUN your tests with one of the above tools (for now)

So to rewrite our login tests from above to show WigWam code:

`
# Anything written after a hash is a comment that is ignored by WigWam, so we can use this to annotate what we're doing.

# First, we define our test cases in English.

test | Check that Bob can log in with correct credentials
	Type Bob into the username field
	Type the correct password for Bob into the password field
	Click the login button
	Check we are on the welcome page for Bob

test | Check that Bob cannot log in with incorrect credentials
	Type Bob into the username field
	Type the wrong password for Bob into the password field
	Click the login button
	Check we are on the login page

# Next, we tell WigWam more specifically what our plain english instructions actually meant.  This is not C# or Java code, it's WigWam code.
 
function | Type Bob into the username field
	type | ${Login Page Username Box} | Bob
	
function | Type the correct password for Bob into the password field
	type | ${Login Page Password Box} | Alligator

function | Type the wrong password for Bob into the password field
	type | ${Login Page Password Box} | Crocodile	
	
function | Click the login button
	click | ${Login Page Login Button}
	
function | Check we are on the welcome page for Bob
	Check the current page title | is: welcome, bob
	
function | Check we are on the login page
	Check the current page title | is: log in

function | Check the current page title | is: ${expected title}
	assert | ${pagetitle} | is: ${expected title}
	
# Finally, we'll define all the selectors for controls we rely on so that if they ever change we can update our tests from one place
control | Login Page Username Box | id=username	
control | Login Page Password Box | id=password
control | Login Page Login Button | id=login
control | Page Title | id=pagetitle
	
`

[Basic Usage](Basic-Usage)