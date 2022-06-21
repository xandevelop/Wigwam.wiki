Design Notes

The WigWam compiler is a multi-pass recursive descent compiler.

Stage 1: Read script files and build an abstract syntax tree, but since functions and controls may be declared AFTER they're used we don't know yet if they're valid.

Stage 2: Work out if calls are valid by inspecting what functions and controls have been declared and by patching up the items we couldn't fully work out earlier - 
 e.g. stage 1 can work out "this is probably a function call", but stage 2 says "the function call is supplying the correct arguments for this function definition"
 
Stage 3: Print out any compile errors from stages 1 and 2, or if there are none, use a visitor to convert the AST to another language.


Further notes on stage design

Stage 1 has poor differentiation between tokeniser, scanner and parser.  The fundamental language is simple - one instruction per line, split into a command and n arguments.
The context of a command and an argument is hard to work out here because they're not LL(1) - for example, in C# you know Foo is a variable and Foo() is a method call because you 
read Foo and look ahead 1 character to see the open parenthesis - thus this may be LL(1) - but the Selenium test language WigWam is based on is context sensitive in a way that 
can't be worked out by reading to the right of a line.

Also of note in Stage 1 is that the code is hand coded - I tried a few times to use a compiler compiler, but the white space rules I wanted were tricky to get right -
typically to configure a tool you specify what white space to ignore, but we use white space like a string.  So our white space parsing rules are:
- Ignore blank / enpty lines
- Ignore multiple spaces at the start and end of blocks (i.e. commands, declarations, args, parameters etc)
- Respect white space everywhere else

For example:
`test         |        hello    world                   `
is read by the compiler as
`"test"|"hello    world"`

This is quite easy to code in standard C#, but quite hard to express in BNF.

Stage 2 has tricky logic for matching arguments because of the precondition system.
Why preconditions rather than namespaces?
Namespaces and preconditions can achieve similar results, for example if I have a contact page, I can say the namespace is the page name, so calls 
to that page will be in the namespace for the page.  Preconditions acheive the same thing.

```
Test | When I am on the contact page I can email people
Click Send Email

Func Click Send Email
	Pre | Current Page | Contact
	echo | sent
```

Could have been 
```
Namespace | Contact Page
	Func | Send Email
		echo | sent
End Namespace
		
Test | When I am on the contact page I can email people
Contact Page.Send Email
```

You could argue the complexity of these either way - the latter probably makes more sense to a programmer, but I think the former may be simpler for a non-programmer...

Problems approach 2 has are that the namespace has to be ended, somehow, so we have to remember like a close bracket, but also doesn't allow for multiple conditions as easily.

For example, Pre conditions support things like edit buttons on pages or access rights:

```
Test | When I am on the contact page I can email people
	Log In as Admin
	Open Email Page
	Click Edit Button
	Click Send Email

Func | Log In As Admin
	Post | Current User Access Level | Admin

Func | Click Edit Button
	Pre | Current Page | Contact
	Post | Page Mode Edit
	
Func Click Send Email
	Pre | Current Page | Contact
	Pre | Current User Access Level | Admin
	Pre | Page Mode | Edit
	echo | sent
```



Stage 3: 
The visitor has 2 modes - depth and breadth first.  These are to support two possible output styles.
1. Depth first will visit the implementation of functions as soon as they're called, so typically you generate more code that is simpler because it won't have function calls
2. Breadth first does not visit functions immediately, so you will generate more complicated code that is shorter.

For example:
```
Test | As a user I can say hello
	echo | Starting the test
	Say Hello
	echo | Ending the test
	
Func | Say Hello
	echo | Hello, world
```

If we were to execute this you get two different orders of echos:
1. Depth first: "Starting the test" "Hello, world" "Ending the test"
2. Breadth first "Starting the test" "Ending the test", "Hello, world"

Implicitly, breadth first looks wrong when viewed this way, but makes more sense as C# code:

```csharp
[Test]
public void As_A_User_I_Can_Say_Hello() {
	Console.WriteLine("Starting the test");
	Say_Hello();
	Console.WriteLine("Ending the test");
}

private void Say_Hello() {
	Console.WriteLine("Hello, world");
}
```

As shown, the order of the printed result is that hello world is later, but executing the C# code it will be in the correct place.

If C# was used depth first you'd instead get:
```csharp
[Test]
public void As_A_User_I_Can_Say_Hello() {
	Console.WriteLine("Starting the test");
	Console.WriteLine("Hello, world");
	Console.WriteLine("Ending the test");
}
```

This makes for less reusable, poorer quality code.