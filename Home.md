# Yoin Demo Installation

# Previous requirements

A computer with:

* NetBeans IDE 8.2
* MySQL Server ([Use Legacy Authentication Method](https://docs.openkm.com/kcenter/view/okm-6.3-com/mysql-8-throubleshooting.html)) and Workbench
* Apache Tomcat 9.0.10

***

# Create Data Base 
Open MySQL Workbench

``CREATE SCHEMA `yoin` ;``

Create User table

``CREATE TABLE yoindb.`user`  iduser VARCHAR(45) NOT NULL, name VARCHAR(45) NULL, lastname VARCHAR(45) NULL, email VARCHAR(45) NULL, pass VARCHAR(45) NULL, gender VARCHAR(45) NULL, country VARCHAR(45) NULL, area VARCHAR(45) NULL, skills VARCHAR(45) NULL, description VARCHAR(45) NULL, birth VARCHAR(45) NULL, PRIMARY KEY (iduser));``
***
#  Open yoin project in netbeans
<a href="https://gyazo.com/d55698f57f9058afa76f1ef10611fd1b"><img src="https://i.gyazo.com/d55698f57f9058afa76f1ef10611fd1b.png" alt="Image from Gyazo" width="1147"/></a>

<a href="https://gyazo.com/8ead04f083f8d94b5664c0190b9d1b5f"><img src="https://i.gyazo.com/8ead04f083f8d94b5664c0190b9d1b5f.png" alt="Image from Gyazo" width="1648"/></a>

<a href="https://gyazo.com/88009c83c2ce824021619d69653cb82b"><img src="https://i.gyazo.com/88009c83c2ce824021619d69653cb82b.png" alt="Image from Gyazo" width="1646"/></a>

The bootstrap issues are normal just ignore
<a href="https://gyazo.com/c815a38ad3163a8a84db57eae126db56"><img src="https://i.gyazo.com/c815a38ad3163a8a84db57eae126db56.png" alt="Image from Gyazo" width="1143"/></a>

#  Connect project with database

Clic on Services tab

<a href="https://gyazo.com/70aab17544193345438d93980b1c88b5"><img src="https://i.gyazo.com/70aab17544193345438d93980b1c88b5.png" alt="Image from Gyazo" width="321"/></a>

Right clic on database and then new connection 

<a href="https://gyazo.com/994a955d1f15ec4b5c7e3d582e9fe245"><img src="https://i.gyazo.com/994a955d1f15ec4b5c7e3d582e9fe245.png" alt="Image from Gyazo" width="314"/></a>

Select MySQL Driver


<a href="https://gyazo.com/e877c31976c6fdddea387b55d41e507b"><img src="https://i.gyazo.com/e877c31976c6fdddea387b55d41e507b.png" alt="Image from Gyazo" width="721"/></a>

Complete form with your MySQL Server user pass

Finally use the next JDBC URL `jdbc:mysql://localhost:3306/yoindb?zeroDateTimeBehavior=convertToNull`


<a href="https://gyazo.com/6a90baeee390cb75ef58225b16b17c0e"><img src="https://i.gyazo.com/6a90baeee390cb75ef58225b16b17c0e.png" alt="Image from Gyazo" width="633"/></a>


Press finish and you can watch the conection like this


<a href="https://gyazo.com/5d97f4c09c7c5cdaa49eb723e777a331"><img src="https://i.gyazo.com/5d97f4c09c7c5cdaa49eb723e777a331.png" alt="Image from Gyazo" width="912"/></a>


Finally select project tab and set the JDBC Connection in the persistence.xml 

<a href="https://gyazo.com/530aa9d2d99d1aaadd7987b28da51f62"><img src="https://i.gyazo.com/530aa9d2d99d1aaadd7987b28da51f62.png" alt="Image from Gyazo" width="1918"/></a>


***

#  Run Project
Now you can run the project, just right clic on the project and select run

<a href="https://gyazo.com/f3f7a6cb94d1ee6ed74555bd3c3a2482"><img src="https://i.gyazo.com/f3f7a6cb94d1ee6ed74555bd3c3a2482.png" alt="Image from Gyazo" width="300"/></a>


<a href="https://gyazo.com/1b8d2e23f2d84e83a92bc1817781eee6"><img src="https://i.gyazo.com/1b8d2e23f2d84e83a92bc1817781eee6.png" alt="Image from Gyazo" width="1788"/></a>