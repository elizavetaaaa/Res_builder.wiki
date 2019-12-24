Welcome to the Res_builder wiki!

RESUME BUILDER WITH JAVA

Introduction.

 In every self-respecting company, the hired person is forced to write a resume.That
needs some efforts and time to create a good resume, find the best requirement
features to combine all personal information. At the same time some unnecessary
data can be added, that is not interesting for accepting company. So , in order to
find a solution to this problem , RESUME BUILDER application was created. That
simplifies life for both sides - the company and the job candidate.
Data fields that are needed for company only are added, so the company staff will
get exactly that information that they need. And for job candidate, there is no need
to be stuck with creating a resume.

EXPLANATIONS.

 This application was created based on three main foundations:
1. Java 11 (IntelliJ IDEA) - ​ as a core
2. JavaFX (Scene builder) - a ​ set of graphics and media packages that enables
developers to design, create, test, debug, and deploy rich client applications
that operate consistently across diverse platforms.
3. MySQL database - ​ for saving data

Most important libraries:

1.Mysql-connector.java - ​ lets us have a connection between java and mySql
2.Javafx library
3.Apache poi (for docx) - ​ lets us work with docx format, create a docx file ,
manipulate with file’s inner data inside java program
All necessary libraries that were added for project:


There are 5 classes in Resume project:
1. Main​ - to run the stage
2. SqlCon - establish connection between java and mySql, has methods like
makeJDBConnection() ​ and ​ addDataToDB()
3. CreatDOCX ​ - has a ​ createDocx() ​ method to generate a CV
4. sampleFXML​ - defines how the user interface will look like
5. Controller​ - to define the functions of user interface elements


 The application has the following interface, where each field is
specified with data that should be added there.First three entries
were created with validation constraints - can not be empty(
because these data is the most necessary) and also non letter
symbols can not be added for name and surname fields.

![](https://imgur.com/ttnR0ej.png) ![](https://imgur.com/VShZK2S.png)

“Choose file” function

 This function let user choose an image file for adding a personal photo. After clicking the
button new​ FileChooser object​ is creating that lets choose a photo from device’s files.
Also ​ getExtensionFilter() ​ method lets immediately get only files in jpg, png and jpeg
formats, that makes our job faster and easier. The chosen image will be added to imageView
container and its path will be shown in imagePath textField. In case file is valid an alert window
will be generated.
When all data is added we have two options to deal - generate a CV or clean all out fields.

“Clean” function

This function simply lets us clean all our fields including imageView window.

“Generate CV” function

 Executing this function let us get all data from textFields, call ​ makeJDBConnection()
and ​ addDataToDB() (​ saving an image data in database was done by saving image path like a
simple string​ ) ​ methods to set all information to mySql database . After that a ​ “creatDocx()”
method ​ is called :
1.
A file path at desktop which will be in ​ “nameSurname.docx”​ is being created
2. All input data is added to created file
3. In case of successful / unsuccessful execution the alert message with special
information will appear

![](https://i.imgur.com/D1l7WBY.png)

![](https://i.imgur.com/guoIc7E.png)

“Search” function

 The search field let the user enter information to make a search.After clicking the search
button the data from textField is being separated into name and surname by the space and
comparing with names/ surnames in database. In case of equality all data about searching person
will fill the fields, otherwise (in case of no equality) fields will stay empty.

Link to the project

The project can be seen via the link below:
https://github.com/elizavetaaaa/Res_builder10

ACKNOWLEDGEMENT

 I would like to thank the computer science department staff of our
university for providing us information to make a search and develop our
knowledge in this field!

CONCLUSION

 The “Resume builder” application was created in educational purpose,
however ,in my opinion, this idea can be used in much more bigger format and
used in real life. For this moment, this project is very simple and has some
limitations and disadvantages. But, as I hope my future studying efforts will let me
compensate these disadvantages and come to the better level of programming.

REFERENCES

How to Create a JavaFX Project in IntelliJ IDEA Using Scene Builder
https://www.youtube.com/watch?v=T3NlWMzPyXM
MySQL and Java JDBC - Tutorial, Java and mySql connection:
https://www.vogella.com/tutorials/MySQLJava/article.html
https://www.javatpoint.com/example-to-connect-to-the-mysql-database
Java and Word -tutorial
https://www.youtube.com/playlist?list=PLqL5CPDt7hJOzCcq6trynkBXumKEejpEA
