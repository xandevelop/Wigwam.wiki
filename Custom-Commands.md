Custom commands can be declared, for example:

```
test | I can say hello
	hello
	
command | hello
```

Here, the test will compile ok, and the output from the compiler will be a command named "hello".  The WigWam tool does not then define what "hello" does the way we define functions.
This means that the consuming tool (e.g. the translator to C# or to SIDE) must decide what the command means.

This is used for two things:
1. Custom commands
2. Placeholders

Custom commands might be useful if you have a requirement for an unsupported command, and you can program it in your end tool.  For example, a custom command could be something like
"raise ticket" which will log into your issue tracker and create a new ticket for a test failure (note: you'll need to code this logic yourself!)

Or another example, in SIDE there's a paid for plugin which takes screenshots of pages and uses AI to assess whether they're similar to previous test runs.  We don't support this integration
out of the box, but you could easily add the commands that SIDE requires for this.


For use in placeholders, perhaps you don't know yet how to implement a function.  For example, if you're using WigWam in a BDD like process where you write initial script ideas down before any coding is done,
this can be a good way to discuss requirements, but you wouldn't want WigWam to tell you about errors for functions that do not yet exist:

```
test | As an admin I can log in
	log in
	
command | log in # Not yet defined how we log in - 2FA, PIN, Username and password etc?
```