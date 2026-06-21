# Vivek OS Project

A custom POSIX-style **shell implementation written in Java**.

It supports an interactive command loop with features such as built-in
commands, external program execution, job control, and tab completion.

## Build

```bash
mvn -B package
```

## Run

```bash
java -cp target/classes Main
```

Then type commands at the prompt as you would in a normal shell.

## Project layout

```
src/main/java/Main.java   # shell entry point and implementation
pom.xml                   # Maven build configuration
```
