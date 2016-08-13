> ** Summary: ** An interactive web application for areas of common interest.

# Content

1. [Content][0]
   1. [A user][4]
   2. [The administrator][5]
2. [Project task][1]
3. [Technical team elaboration][2]
4. [Practical points][3]

[0]: #content
[1]: #project-task
[2]: #technical-team-elaboration
[3]: #practical-points
[4]: #a-user
[5]: #the-administrator

# Project task

Each person has their own interests. One loves jazz, another would rather work out. Others just want to enjoy at home a better bottle of wine. And some plans already their holiday trip for next year. For each area of ​​interest is to find something on the worldwide web. "Search" on the www is the right word. Maybe you can with your project in ASP.NET MVC simplify this search. Think therefore for the development of this project to your own area of ​​interest or hobby.

## A user

On the web application homepage is attracted to you as a user by a clear and startling display of **up to four areas of interest**. After selecting a domain, you will see the start page of this domain, for example, a brief summary of its contents, with some triggers or inviting tips to go on the site, etc ...

A user who wants to go further, only access after registration **will**. With registration, he will have access to two of the four areas of interest. Log can also password and user ID of a social networking site. After logging in you will see the latest comments from the selected region of interest. Each of the comments is limited in length and is provided with a credit rating. The course rating is not assigned by the person who posted the comment but by those who have read the comments.

To explore the comments can **filter** can be used. Choose how to build this filter. For example, this may be a search box, to sort a sequence, a tag, an extra sub-division into sub-categories ...

Did not find any appropriate comments, you as a user can start a new thread. But this can only you as the superuser. And the status of super-user must earn! Choose your own method to be super-user but thinking, for example: you must first assign a rating to at least two comments, or you must belong to a list of sponsors who place advertising on the site, or you are already a pack good ratings received on earlier comments, or a combination of these things ...

## The administrator

Who has the status of an administrator, contributes to the maintenance and clearly love the site. Unwanted messages can be placed invisibly. Suspect users can be denied further access. People who had no active contribution to the site for a long time, must register again. The administrator can generate some statistics about the activity on the site per area of ​​interest.

# Technical development

- ASP.NET MVC.
- Database: MS SQL, with repositories such as in the lessons.
- Authorization and Authentication for three levels: user, super-user, administrator. Note: Provide an administrator: "Teacher@MCT" with password "Teacher@1"
- You can log in via a social networking site.
- The front can be used both on desktop and mobile devices. In order to be as universal as possible allows the use of a mobile communication API. So Provide a basic API that allows mobile devices to retrieve content from the database. We need to send anything to the mobile API.
- You are not using the default layout in Visual Studio, but will look for a different layout (bootstrap) or own layout. Provide an acceptable GUI / XUI (NMCT worthy). Embed this (at least) one technique taught in the module Advanced Web. Think of an animation, a nice javascript ...
- Validation and error checking are not lacking.
- Using figures (optimized!) Is required.
- Respect the DRY principle as much as possible. (Example: Consider partial views.)
- Protection against XSS vulnerability, Cross Site Forgery, Cookie Stealing and About Posting.

# Practical points

- During the examination period, you get ten minutes to present your results from your own laptop. Provide a brief but fascinating idea which toont- the best of your application either to view or code. You do not need to ppt. It can directly from your web application. (2 earn points as DES skill)
- Submitting happens on the dropbox Leho of the module at the latest following name: "SSA-NMCTgroup-NameFirstName". Respect these names. Example: "SSA-NMCT4-VerbruggeJoe.zip" or "SSA-NMCT4 VerbruggeJoe.rar"
- The contents of the rar / zip:
  - Fully executable project including database, figures,
  - Quick MS Word or PDF document name: SSA NaamVoornaam.docx / pdf
- (Earn 2 points as DES skill) The document:
  - Contains need passwords to log in as a user, superuser, administrator.
  - Database schema.
  - Planning Overview:
    - Brief description where the most time to Toeging (= the main difficulty during development).
    - Total development time (tip: on the basis of data from a source control system of choice).
  - To be proud of:
    - Summary of the most successful in your opinion element in the web application. It is a capital gain if you implement something that was not covered in the lessons. (= Also briefly mention in the document)
    - Additional comments if desired.