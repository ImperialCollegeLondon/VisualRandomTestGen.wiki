This project uses an F# Domain Specific language (DSL) in which randomised and exhaustive simulator tests can be written.

The nominal target is the VisUAL2 assembly language simulator: but the DSL could be adapted for use with other languages.

## Concepts

### Domain Specific Language

DSL's are now the preferred way to *parametrise* production code. The advantage of a DSL is that it allows changes to be made to the released program by chnaging a text file that contains the DSL without the burden of rewriting the code.

There are two types of DSL: 

1. Standalone DSLs written in a text file and parsed by the application
2. *Embedded DSLs* written as a set of functions in the application language

The second sort require access to the application compiler and so are not as suitable for released code, but can greatly simplify writing and maintaining code: in this case, writing and maintaining tests.

A good example of an embedded DSL is the [FAKE](https://fake.build/) F# build language: useful for people who do not ever program in F#!

#### Higher-Order Functions

Functional languages are a great vehicle for writing embedded DSLs because a strong static type system makes writing correct code much easier - important for a language in which by definition no-one is expert! Also the use of *higher-order functions* can make powerful abstractions. The DSL used here is pretty simple and largely avoids use of HOFs however some use is made; for example a `TestCode` is an F# value that embeds functions encapsulating random elements of the test.

### Testing

The language allows you to write specifications for *exhaustive* and *random* tests of assembly language fragments. the distinction is important:

* Exhaustive: every option is guaranteed to be tested at least once - combining multiple exhaustive specs can lead to very long tests
* Randomised; for each test options are randomly chosen. A good coverage will happen given multiple tests, however when multiple random parts of a test are combined it will not in general be likely that every option is tested with every other option.

For example:

["ADD"; "ADC" ; "SUB" ; "SBC"] is a list of 4 opcode options. If these are combined with a list of two suffix options ["";"S"] there are 8 possibilities. Exhaustive testing will generate 8 tests and cover every possibility. Random testing will be *likely* to do the same if the number of tests is >> 8.

* Ad-hoc testing. This is commonly what unit tests do. A specific test is constructed manually (perhaps to test a known issue).

All three types of testing can be combined: e.g a test can have exhaustive and randomised parts, and ad hoc tests can have elements that are exhaustive or randomised.

The DSL here can be used for all three types of test.

### Test construction

The key idea is that a `TestCode` *set of tests* is constructed using elements that specify exhaustive and randomised elements. This is then *evaluated* to generate a list of concrete tests. Evaluating the `TestCode` will result in randomised elements in the resulting test list: therefore in order to make longer random tests a `TestCode` can be evaluated multiple times: each evaluation will generate distinct randomised values.

A test is defined by a string (the assembly language to be executed) and an initial set of register and flag values. This is given to a model simulator (e.g. Salman Arif's VisUAL) and when the program terminates the output registers and flag values are recorded. To run the test these model output values can be compared with the same from the tested code.



## DSL Constructors

| Constructor | Type | Comments|
|-------------|--------------|----------------|
|`FORALL` | `TestCode list -> TestCode` | Combine tests exhaustively with the options in the para,meter list |
|`ALLSTRINGS` | `string list -> TestCode` | Use strings as exhaustive elements of a test |
|`RANDSTRINGS` | `string list -> TestCode` | Make a random choice between strings in list for each test |
|`++` | `TestCode -> TestCode -> TestCode` | Combine two tests concatenating the assembly code fragments generated and intersecting the input register constraints |
|`EVAL` |`TestCode -> (string * uint32 list) list` | Generate a list of concrete tests from a TestCode value |

TODO: more documentation