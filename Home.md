# Getting started
Launch **Program.java**. Set the boolean _updateList := true_ if database should be created using the crawler, set to _false_ if the serialized database (from a previous run) should be used.

![User Interface]( http://i.imgur.com/BeaFStQ.jpg)

# Troubleshooting
If the error message
> Exception in thread "main" java.io.FileNotFoundException

appears, make sure the ressources are located above the buildpath. In general this is _/Wrawler/_.