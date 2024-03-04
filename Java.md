## History

[Versions](https://en.wikipedia.org/wiki/Java_version_history)

  Version   Date   Content                                                              
  --------- ------ --------------------------------------------------------------------
            1991   start of project in Sun
            1992   named Oak, Gosling has joined - target is mobile (PDA)
            1994   move to Web - alpha v1, renamed Java because of patent infrigement
            1995   netscape announce Java support (applet)
  1         1996   first stable                                                         
  2         1998   collection                                                           
  5         2004   annotation, generic, for on collection, streams, interface methods   
  8         2014   lambda                                                               
                                                                                        

## web sandbox 
https://www.compilejava.net/)

## JDK

### alternate

Linux-tools to handle java versions
```shell
sudo update-alternatives --config java
```

### SDKMAN !

[here](https://github.com/GradedJestRisk/linux-training/wiki/Package-management#sdkman)

## Setup

Check environment variables
```shell
echo $JAVA_HOME
grep java $PATH
which java
which javac
```

Check compiler
```shell
javac --version
```

Check runner
```
java --version
```

## Execute code

Specify where to look for your code (not the dependencies)
```shell
java --class-path <CLASSPATH_VALUE>
```

Pass values 
```shell
java -D<PARAMETER_NAME>=<PARAMETER_VALUE>
java -Dfile.encoding=UTF-8`
```
