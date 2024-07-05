Bazel prefered Java 11. You can find more details [here](https://bazel.build/start/java). 

To install Java 11, follow these steps:

```sh
$ sudo apt update
$ sudo apt install openjdk-11-jdk
$ sudo update-alternatives --config java
$ export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
$ export PATH=$JAVA_HOME/bin:$PATH
$ java -version
openjdk version "11.0.23" 2024-04-16
OpenJDK Runtime Environment (build 11.0.23+9-post-Ubuntu-1ubuntu120.04.2)
OpenJDK 64-Bit Server VM (build 11.0.23+9-post-Ubuntu-1ubuntu120.04.2, mixed mode, sharing)
```



