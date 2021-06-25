Understanding WALA:
The docker image compiled by Julian includes a number of directories:
-ML
-IDE
-AnalysisGraphGenerator

The AnalysisGraphGenerator is the wala/WALA repo after compilation. With these three, there are adequate resources to actually run tests.

For compiling wala/WALA, there are numerous requirements. The most notable is jdk8. There is a jdk11 branch, but it is not up-to-date and actually still runs jdk11. You'll also need to open the project with eclipse in order to have a number of the imports needed to compile. 

After doing this, it can be compiled using ```./gradlew compileJava```. Should this fail, you should check your java version. 

TODO:
Fix deprecation issues