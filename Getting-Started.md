## Contents
1. [Requirements](#requirements)
2. [Setting up the project](#setting-up)
3. [Debugging](#debugging)

## Requirements
You need the following:
- Intellij IDEA
- Java 17 or higher
- [The Minecraft Development Plugin](https://plugins.jetbrains.com/plugin/8327-minecraft-development)


## Setting Up
- Clone the repository `git clone https://github.com/lambda-client/lambda`
- Open the project folder in IntelliJ IDEA
- Set the java runtime version in `File > Project Structure > Project > SDK` to your Java version
- Set the Gradle JVM version in `File > Settings > Build, Execution, Deployment > Build Tools > Gradle > Distribution` to Project SDK
- If you are prompted to load the project gradle file, do so, otherwise restart IntelliJ
- Wait for Gradle to resolve dependencies and set up the project

As long as nothing supernatural happens, you should now be able to run Lambda inside the IDE using the [run configurations](https://www.jetbrains.com/help/idea/run-debug-configuration.html)

## Generating Minecraft sources
Run `gradle genSources` to generate sources for all loaders

This will allow you to better debug the game's code


## Debugging
Let's say, hypotetically, that something supernatural happens, here are some common errors and how to fix them

### Error: Could not find or load main class dev.architectury.transformer.TransformerRuntime
- Check if you have correctly [setup the java environment](#setting-up)
- Delete all the files and folder [shown here](https://github.com/user-attachments/assets/9d8f40fc-c404-43e2-8615-3cf5b59e1691) below in the `.idea` and `.gradle` folder and restart the IDE
- Manually [delete](https://github.com/user-attachments/assets/1ae06355-06e0-4418-ae10-15943cb18d0a) the all the run configurations and run `gradle ideaSyncTask`



