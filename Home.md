# Scala Expect
## Introduction
Scala expect is a Scala implementation of a very small subset of the widely known TCL expect.

It allows you to automate interactions with programs that expose a text terminal interface (CLI). However unlike the [TCL Expect](https://en.wikipedia.org/wiki/Expect) scala expect does NOT use a pseudo terminal to interact with the programs, it simply reads from the standard out and standard error.

## Use cases
You should only use scala expect if you cannot find a library that allows you to use the intended program directly. Or in other words you should use it as your **last resort**.

A good example for using it would be Kerberos. In the Java world there are a lot of ways to obtain a Kerberos ticket, however there is not a single library to let you perform management operations on a realm, such as creating and deleting principals. In theses cases you can either use [JNI](https://en.wikipedia.org/wiki/Java_Native_Interface) and invoke the Kerberos library directly using C (which is extremely error prone) or you can parse the output from the `kadmin` program.

A bad example would be using scala expect for obtaining a webpage source (by expecting `wget` or `curl`) or using it to interact with PostgreSQL shell in order to populate a database. These are bad examples since there are libraries that can perform these operations directly and much more efficiently.

## Disadvantages
Parsing the output from a program is error prone since the output that is emitted might change in the future. You can still work around this problem by externalizing the expected output however this will make your program much harder to read.

There is also the problem of dealing with timeouts since you can't know how long the program is going to take to answer your queries.

## Anatomy of an Expect
We will use this real word example to explain the basic concepts. This example uses the `core` flavor.
```scala
import work.martins.simon.expect.core._

sealed trait ErrorCase
case object PasswordIncorrect extends ErrorCase
case object InsufficientPermissions extends ErrorCase
case object UnknownError extends ErrorCase

val unknownError: Either[ErrorCase, Boolean] = Left(UnknownError)

val fullPrincipal = "kadmin/admin@EXAMPLE.COM"
val password = "<PASSWORD>"

val e = new Expect(s"kadmin -p $fullPrincipal", defaultValue = unknownError)(
  new ExpectBlock(
    new StringWhen(s"Password for $fullPrincipal: ")(
      Sendln(password)
    )
  ),
  new ExpectBlock(
    new StringWhen("Incorrect password")(
      Returning(() => Left(PasswordIncorrect)),
      Exit
    ),
    new StringWhen("kadmin: ")(
      Sendln(s"add_principal -nokey somePrincipal")
    )
  ),
  new ExpectBlock(
    new StringWhen(s"""Principal "$fullPrincipal" added.""")(
      Returning(() => Right(true))
    ),
    new StringWhen(s"""Operation requires ``add'' privilege""")(
      Returning(() => Left(InsufficientPermissions))
    )
  )
)
```
### Expect
The `Expect` is the starting point. To create one you need to specify at least three things:
  - `command` - the command to execute, in this case: `s"kadmin -p $fullPrincipal"`.
  - `defaultValue` - this is the value that is returned by your expect if you don't have any returning action. This should be an error value because by default you have to assume the command is going to fail.
  - `expectBlocks` - these are defined in the second argument list. If you don't define any, the default value will be returned when you run the expect.

```scala
val e = new Expect(s"kadmin -p $fullPrincipal", defaultValue = unknownError)(
  new ExpectBlock(
    //Whens
  )
)
```

### ExpectBlock
An `ExpectBlock` represents the possible outcomes of executing a command. In this example after you send the principal password to kadmin you may either get an "Incorrect password" or the kadmin shell prompt.

In order to create an expect block you need to specify at least one `When`.

```scala
  new ExpectBlock(
    new StringWhen("Incorrect password")(
      //Actions
    ),
    new StringWhen("kadmin: ")(
      //Actions
    )
  )
```

### When
A `When` represents the list of actions that will be executed if the condition is met. In this case: if output contains "Incorrect password".

To construct a `When` you need to specify a list of actions which may be empty. If the list is empty then expect will simply move on to the next expect block.
```scala
    new StringWhen("Incorrect password")(
      Returning(() => Left(PasswordIncorrect)),
      Exit
    )
```

## How expect runs