# [GraalVM](https://www.graalvm.org/latest/getting-started/)

## Config GraalVM with Java
```
$javac -version
javac 25

$java -version 
java version "25" 2025-09-16 LTS
Java(TM) SE Runtime Environment Oracle GraalVM 25+37.1 (build 25+37-LTS-jvmci-b01)
Java HotSpot(TM) 64-Bit Server VM Oracle GraalVM 25+37.1 (build 25+37-LTS-jvmci-b01, mixed mode, sharing)
```

## HelloWorld.java
```
public class HelloWorld {
  public static void main(String[] args) {
    System.out.println("Hello, World!");
  }
}
```

## Compile
```
$javac HelloWorld.java
```

## Build native
```
$native-image HelloWorld -o hello
```

## Run
```
$hello
```