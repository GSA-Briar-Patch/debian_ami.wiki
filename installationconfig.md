# 9.  Installation and Technical Configuration
## Contents
1. <a href="#installreq">Installation Requirements</a>
2. <a href="#config">&ldquo;Configuration Requirements&rdquo;</a>
3. <a href="#post">Post Installation Configuration</a>

<a name="installreq" />

## 9.1 Installation Requirements 

This requires the use of Amazon Web Services (AWS) Cloudformation.  You need to have permissions in an AWS for either the console or command line interface (CLI)
     * Install [AWS CLI] (https://docs.aws.amazon.com/cli/latest/userguide/installing.html)
     * Install [GIT](https://git-scm.com/downloads)
     * [Configured AWS CLI and Git](http://docs.aws.amazon.com/codecommit/latest/userguide/setting-up-https-unixes.html) to connect to AWS CodeCommit repositories

### Install cloudformation script via AWS console.  
### Installation 
    1. Login to the AWS console with enough permisssions to create a cloudformation template
    2. Copy the template from [Cloudformation Template](cloudformation/pipeline.yaml)
    3. Paste in AWS Cloudformation and exec.
    4. TODO: Fix this.  Manual switch codecommit to GITHUB
    5. Git Commit on codebase and AWS pipeline will start

TODO: 
add the CLI upload
### Download this repo via GIT
        * Install [GIT](https://git-scm.com/downloads) if you don't have it

* [Configured AWS CLI and Git](http://docs.aws.amazon.com/codecommit/latest/userguide/setting-up-https-unixes.html) to connect to AWS CodeCommit repositories

<a name="config" />

## Configuration Requirements

The simplest use of Hystrix is as follows:

```java
public class CommandHelloWorld extends HystrixCommand<String> {

    private final String name;

    public CommandHelloWorld(String name) {
        super(HystrixCommandGroupKey.Factory.asKey("ExampleGroup"));
        this.name = name;
    }

    @Override
    protected String run() {
        // a real example would do work like a network call here
        return "Hello " + name + "!";
    }
}
```
[View Source](../blob/master/hystrix-examples/src/main/java/com/netflix/hystrix/examples/basic/CommandHelloWorld.java)

This command could be used like this:

```java
String s = new CommandHelloWorld("Bob").execute();
Future<String> s = new CommandHelloWorld("Bob").queue();
Observable<String> s = new CommandHelloWorld("Bob").observe();
```

More examples and information can be found in the [[How To Use]] section.

Example source code can be found in the [hystrix-examples](../tree/master/hystrix-examples/src/main/java/com/netflix/hystrix/examples) module.

<a name="post" />

## Post Installation Configuration

To checkout the source and build:

```
$ git clone git@github.com:Netflix/Hystrix.git
$ cd Hystrix/
$ ./gradlew build
```

To do a clean build:

```
$ ./gradlew clean build
```

A build should look like this:

```
$ ./gradlew build
:hystrix-core:compileJava
:hystrix-core:processResources UP-TO-DATE
:hystrix-core:classes
:hystrix-core:jar
:hystrix-core:sourcesJar
:hystrix-core:signArchives SKIPPED
:hystrix-core:assemble
:hystrix-core:licenseMain UP-TO-DATE
:hystrix-core:licenseTest UP-TO-DATE
:hystrix-core:compileTestJava
:hystrix-core:processTestResources UP-TO-DATE
:hystrix-core:testClasses
:hystrix-core:test
:hystrix-core:check
:hystrix-core:build
:hystrix-examples:compileJava
:hystrix-examples:processResources UP-TO-DATE
:hystrix-examples:classes
:hystrix-examples:jar
:hystrix-examples:sourcesJar
:hystrix-examples:signArchives SKIPPED
:hystrix-examples:assemble
:hystrix-examples:licenseMain UP-TO-DATE
:hystrix-examples:licenseTest UP-TO-DATE
:hystrix-examples:compileTestJava
:hystrix-examples:processTestResources UP-TO-DATE
:hystrix-examples:testClasses
:hystrix-examples:test
:hystrix-examples:check
:hystrix-examples:build

BUILD SUCCESSFUL

Total time: 30.758 secs
```

On a clean build you will see the unit tests be run and look something like this:

```
> Building > :hystrix-core:test > 147 tests completed
```
