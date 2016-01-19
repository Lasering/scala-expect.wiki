# Scala Expect
## Introduction
Scala expect is a Scala implementation of a very small subset of the widely known TCL expect.

It allows you to automate interactions with programs that expose a text terminal interface (CLI). However unlike the [TCL Expect](https://en.wikipedia.org/wiki/Expect) scala expect does NOT use a pseudo terminal to interact with the programs, it simply reads from the standard out and standard error.

## Use cases
You should only use scala expect if you cannot find a library that allows you to use the intended program directly. Or in other words you should use it as your *last resort*.

A good example for using it would be Kerberos. In the Java world there are a lot of ways to obtain a Kerberos ticket, however there is not a single library to let you perform management operations on a realm, such as creating and deleting principals. In theses cases you can either use [JNI](https://en.wikipedia.org/wiki/Java_Native_Interface) and invoke the Kerberos library directly using C (which is extremely error prone) or you can parse the output from the `kadmin` program.

A bad example would be using scala expect for obtaining a webpage source (by expecting wget/curl) or using it to interact with PostgreSQL shell in order to interact with a database. These are bad example since there already exists libraries that can perform these operations directly and much more efficiently.

## Disadvantages
Parsing the output from a program is error prone since the output that is emitted might change in the future. You can still work around this problem by externalizing the expected output however this will make your program much more convoluted.
There is also the problem of dealing with timeouts since you can't know how long the program is going to take to answer your queries.


Explain the various flavors in a resumed way
Explain the concepts

# Anatomy of an Expect
```scala
sealed trait ErrorCase
case object PasswordIncorrect extends ErrorCase
case object InsufficientPermissions extends ErrorCase
case object UnknownError extends ErrorCase

val unknownError: Either[ErrorCase, R] = Left(UnknownError)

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
    new RegexWhen("kadmin(.local)?: ".r)(
      Sendln(s"add_principal -nokey $fullPrincipal")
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

e.run()
```

# How Expect Runs