HTML:
    HTML--Hyper Text Markup Language 
1.HTML is a web development programming used to create/build  static websites.
  Ex: Youtube ,KLERP, any other websites.
2.Structure of HTML Program:
 a)HTML programing is a collection of tags.
 b)Every tag must have a open and closed tags.
   Ex:
    <html>....open tag
    </html>....this represents a closed tag
--------------------------------------------------------
heading tag:
      <head<

      </head>

-----------------------------------------------------

Q)What is the structure of HTML Program??

A)
 <!Doctype>
   <html>
   <head
     <title>
      </title>
    </head>  
    <body>

-----------------
----------------------
------------------------
   </body>
  </html>

3.Various tags are used for web development or Web Design :
 Heading tags:
   <h1> </h1>
  <h2> </h2>
   <h3> </h3>
   <h4> </h4>
   <h5> </h5>
   <h6> </h6>

<h1> Full stack development</h1>

<h3>Sub heading </h3>

------------------------------

my name is Manaswi in CSE 1 department.
 here below "p" is "PARAGRAPH TAG " .
<p> my name is Manaswi  i am from CSE 1 department </p>

< br> stands for "BREAK TAG".

<hr> stands for "HORIZONTAL TAG".

<tr> stands for  "TABLE ROW TAG ".

<th> stands for "TABLE HEAD TAG ".

<td> stands for "TABLE DATA".


Q)Write a HTML Program to display an employee table with following details
emp id
emp name
emp salary
emp image
edit
delete
Sol)
    <table>..........</table>
    <tr>....<tr/>.......Table Row
    <th>....</th>......Table Head
    <td>....</td>.......Table Data

Image Tag:
      After creating the folder ,place an image into the folder. Kindly check the name of the image and place that image in s15 folder.


Q)How to display an image on webpage?

A)<img src= "name of the image along with the extension" alt="not found", width= 50px ,height=50px>
 <img src="images.webp" alt="not found", width=50px,height=50px and height=50px>

---------------------------------------------------------------------------------------------------------------------------------------

https://cdnjs.cloudflare.com/ajax/libs/font-awesome/7.3.1/css/all.cs

-----------------------------------------------------------------------------------------------------------------------------------------------------------

CSS:

Q)What is CSS?
A) CSS-Cascading Style Sheet
  It is used to design the HTML Pages .

Q)How many ways we can apply CSS to a HTML Document?
A) 1.Inline CSS
  2.Internal CSS
  3.External CSS and for every type allow us to apply various ways to arrange element in the web page.

a)CSS to a Tag
b)CSS to a ID
c)CSS to a Class

own: Inline CSS- inside the HTML tag using the style attribute
    Internal CSS-inside the <style> tag in the <head>
    External CSS-in a separate .CSS  file linked with <link>

Dot "." is for the Class
# Hash is for ID


Example for Inline CSS:{style tag is written inside the tag}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=<device-width>, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <div style="padding: 20px; border-radius: 15px; background-color: green ;
            width: 250px;
            font-size: 22px;
            font-weight: bold;">
        Payment Succesful  
        <p> This is an example for Inline CSS</p>
    </div>
</body>
</html>

Example for External CSS: (external css means writing the css style tag by creating separate file named style.css and link it to head tag of original file)
<!DOCTYPE html> 
<html> 
<head> 
<title>Hospital Contact</title> 
<link rel="stylesheet" href="style.css"> 
</head> 
<body> 
<aside> 
Emergency Contact: 108 
</aside> 
</body> 
</html>


style.css
aside { 
position: fixed; 
right: 40px; 
top: 120px; 
width: 280px; 
height: 160px; 
background-color: lightpink; 
border: 3px solid red; 
text-align: center; 
}
--------------------------------------------------------------------------------------------------------------------------------------------

$. In HTML three types of tags are there
          1.Ordered List
          2.Unordered List
          3.Description List

Q)What is the description list?

A)To add a Description List in your HTML page,  we use:
         <dl> → Description List
         <dt> → Description Term (title)
         <dd> → Description Definition (description)


Q)What is the Purpose of "abbr" tag in HTML?
A)abbr-Abbreviation Tag .

EX:
SYNTAX:
     <h5 style ="background-color: azure ;text-align: center;">Example for Abbreviation Tag</h5>
           <p> <abbr title="Hyper Text Markup Language">HTML</ abbr ></p>
           <abbr title="Cascading Style Sheet">CSS</abbr><br><br>
          <abbr title="JavaScript">JS</abbr>


Q)What kinds of tags used to display the control in webpage?

A)   <h5 style ="background-color: azure ;text-align: center;">Example for Abbreviation Tag</h5>
           <p> <abbr title="Hyper Text Markup Language">HTML</abbr></p>          
           <abbr title="Cascading Style Sheet">CSS</abbr><br><br>
           <abbr title="JavaScript">JS</abbr>
           <h6 style="background-color: blanchedalmond ; text-align: center;">

Example for Striked Tag</h6>
           <p><s>This is a Striked Text</s></p>
           <strike>This is a Striked Text</strike><br> 
           <u>This is an Underlined Text</u><br>
           <strong>This is a Strong Text</strong><br>
         
 This is a bold text<br>
           <p>I want to write a chemical formula for water: H<sub>2</sub>o</p>
           <p>What is the value of 5<sup>2</sup>?</p>

------------------------------------------------------
Forms in HTML:

Forms are used to create login and registration pages etc.

<label>Enter your name</label>

<input type ="text">

<label>Enter your password</label>

<input type="password">

<button>Click me</button>

--------------------------------------------

*CSS :hover Pseudo-Class
Definition:
:hover is a CSS pseudo-class.

It applies styles to an element when the mouse pointer is placed over it.

Commonly used for buttons, links, images, and menus

   Example:
button: hover {
   background-color: blue;
   color: white;
}


To create a border for the login page or some border like field to the content we use "Field set" Tag.

Flex and Grid in CSS:

Flex is a CSS layout used to place the HTML elements in Flexible positions in web page.

EX:
 Place HTML elements in left and right
or place HTML elements on top of the web page or the bottom of the web page.

Properties :
display :flex;
flex-direction: left, right, reverse-right and reverse left
Justify-content: space around, space between, center.
flex-wrap: np wrap, wrap. reverse wrap



EX:<!DOCTYPE html>

<html lang="en">

<head>
   <meta charset="UTF-8">
   <meta name="viewport" content="width=<device-width>, initial-scale=1.0">
   <title>Document</title>
   <style>
   .container{
       display: flex;
       gap:10px;
       flex-direction: row-reverse;
   }
   .container div{
       width: 100px;
      height: 100px;
       background-color: rgb(161, 181, 198);
       display: flex;
   }
   </style>

</head>

<body>
  <h1 style="text-align: center; background-color: rgb(244, 172, 172);">This is an Example for Flex Property</h1>

   <div class="container">
       <div>Box1</div>
       <div>Box2</div>
       <div>Box3</div>
  </div>
</body>
</html>
-----------------------------------------------------------

Grid in CSS:

Grid is a layout used to arrange HTML element in a proper position by using the flex.

Grid Properties:

1.Grid-Template-Rows

2.Grid-Template-Columns

3.Grid-Row

4.Grid-Coloumn



Ex:

<!DOCTYPE html>

<html lang="en">

<head>
   <meta charset="UTF-8">
   <meta name="viewport" content="width=device-width, initial-scale=1.0">
   <title>Document</title>
   <style>
       .parent{
           display:grid;
           grid-template-rows: 10% 80% 10%;
           grid-template-columns: 15% 70% 15%;
           height:100vh;
       }
       .header{
           grid-row:1/2;
           grid-column: 1/4;
           background-color: rgb(76, 126, 126);
           text-align: center;
       }
       .leftmenu{
           grid-row:2/3;
           grid-column: 1/2;
           background-color: rgb(170, 208, 185);
           text-align: center;
       }
       .body{
           grid-row:2/3;
          grid-column: 2/3;
           background-color: rgb(219, 184, 177);
           text-align: center;
       }
       .rightmenu{
           grid-row:2/3;
           grid-column: 3/4;
           background-color: rgb(178, 218, 226);
           text-align: center;
       }
       .footer{
           grid-row:3/4;
           grid-column: 1/4;
           background-color: rgb(229, 221, 147);
           text-align: center;
       }
       
   </style>

</head>

<body>
   <div class="parent">
   <div class="header">Header</div>
   <div class="leftmenu">LeftMenu</div>
   <div class="body">Body</div>
   <div class="rightmenu">Right Menu</div>
   <div class="footer">Footer</div>
     </div>   
</body>
</html>

=====================================================================

23-11-2026

GIT: 

* Global Information Tracker .
* GIT is a Distributed version control system.
* GITHUB is an application oriented software
* GITHUB is  a software used to store, retrieve, process, and exchange information.
* GITHUB VS GITLAB
* GITHUB---->
* GITLAB---->  
* IPV--->internet protocol 



STEP-1: Download and install GIT into your system.

STEP-2: Check the git version after successful installation.
    To check the version: First open Command Prompt (windows + R) 
    In command prompt , use the command git --version, to check git is installed or not. 

STEP-3: Create a folder with the name data. 
    Open that folder with vs code.
    Make sure your terminal is in the CMD mode or not.


List of commands used to transfer the data from local system to remote system.
local system-- desktop
remote system -- that can be hacked .

Create a Repo.
 Repo means a folder, we have 2 kinds of repo are there
  1.Local Repo --- data or folder  created in your system.
  2. Remote Repo---- data created in GitLab or GitHub.


List of Commands used in Terminal:
1. git init  (init--- initialise)
       { after using this command a , md file is created in localrepo, some times this file may be in hidden mode, kindly unlock that hidden mode to visible the .Md file}

2. git config --global user.name "username"
     what you have given at the time of GitLab account creation).
3. git config --global user.email "github email"{email address givena at the time of creating GitHub account}
4. git remote add origin {repo address(URL)} https: 
5. git add . (is used to add all files at a time)
6.
---------------------------------------------------------------------
24-11-26

CSS Selector
Types of selector
example for types of selector: (id card for  students [every student has different id's sooo we use  diff tag,  soo for that we will style every tag with diff color])
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=<device-width>, initial-scale=1.0">
    <title>Document</title>
    <style>
        p{
            color: aquamarine;
        }
        h1{
            color: mediumaquamarine;
        }
        
    </style>
</head>
<body>
    <h1>Example for Type Selector </h1>
    <p>This is another line for type selector</p>
    <p>This is also for Selector</p>
</body>
</html>



Example for Universal selector:(* is used to style the body components)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=<device-width>, initial-scale=1.0">
    <title>Document</title>
    <style>
         *{
            color: magenta;
         }

    </style>
</head>
<body>
    <h1>Example for Universal Selector</h1>
    <p>This is Gopi</p>
    <p>This is Laasya</p>
    <p>i am from warangal </p>
</body>
</html>
(when u want to apply the same properties for the tags then universal  selector is used) 

Example for id selector:
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=<device-width>, initial-scale=1.0">
    <title>Document</title>
    <style>
        #manvi{
            color: yellowgreen ;
        }
        #manu{
            color: skyblue;
        }
    </style>
</head>
<body>
    <h1 id="manvi">Example for id Selector:</h1>
    <p id="manu">Another example for id selector </p>
    
</body>
</html>
(for id we need to use # to style) 


Example for Class Selector:
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <style>
        #Aditi{
            color:aquamarine;
        }
        #Siri{
            color:rgb(86, 197, 197);
        }
    </style>
</head>
<body
<h1 class="Aditi">Example for id selector </h1>
<h2 class="Siri"> Another example for id selector</h2>
    
</body>
</html>

Example for Psuedo Selector:
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=<device-width>, initial-scale=1.0">
    <title>Document</title>
    <style>
        button:hover{
            background-color: lightcoral;
        }
        h2::first-letter{
            color:rebeccapurple;
            font-size: 2rem;
        }
    </style>
</head>
<body>
    <h2>Example for Psuedo Selector: </h2>
    <button>Click me</button>
</body>
</html>

Example for descendant selector:[div p, and  div<p, and div>p]
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=<device-width>, initial-scale=1.0">
    <title>Document</title>
    <style>
         div p {
            color:cornflowerblue;
        }
    </style>
</head>
<body>
    <h2>Example for descendant Selector: </h2>
    <div>
        <p>This is a paragraph inside a div.</p>
        <p>This is another paragraph inside the same div.</p>
    </div>
    <p>This is a paragraph outside the div.</p>
</body>
</html>

=============================================
28-11-2026

Git Notes:
 in the new terminal:
 
 (1) git init
 (2) git config --global user.name"manugorantala07-design"
 (3) git config --global user.email"manugorantala07@gmail.com"
 (4) git remote add origin https://github.com/manugorantala07-design/firstyear.git
  if any error like already exist then
   I. git remote remove origin (delete the repo , after executing this command again execute the 4th command)
 (5) git add .  (is used to add all files at a time)
 (6) git commit -m"first commit(user friendly msg"
 (7) git push -u origin master or main 
 (8) git 
=====================================================================
30-11-2026

What is a Branch in git?
   Branch is a building block.

How to create a branch?
 COMMAND:-git branch nameofthebranch 
      ex: git branch manu

How to switch from one branch to the other branch?
 COMMAND:- git checkout branchname

How to merge two or more branches?
 COMMAND:- git merge nameofthebranch

 
 
































