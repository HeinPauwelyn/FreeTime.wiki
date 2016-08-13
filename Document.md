> **Summary:** FreeTime is a community blog site where you can talk about your (extreme) sport (s).

# Content

1. [Content][0]
2. [Introduction][1]
3. [Operation of the site][2]
   1. [Blogs, comments and commentary][3]
      1. [Add a blog or comment][4]
      2. [Summary of manufacturers all blogs][5]
   2. [Points system][6]
      1. [Vote on blogs and comments][7]
      2. [Reputation points for users][8]
   3. [User][9]
      1. [Overview and profile][10]
      2. [User roles][11]
   4. [APIs][12]
      1. [API key applications][13]
      2. [`api/topic/geefTopics`][14]
      3. [`api/Stem/Toevoegen`][15]
   5. [Registration and login][16]
      1. [register][17]
      2. [Log in][18]
      3. [Active users][19]
      4. [Forgot password][20]
   6. [Admin Tools][21]
4. [The database][22]
5. [Timeuse][23]
6. [Users, roles and password hin][24]

[0]: https://github.com/HeinPauwelyn/FreeTime/wiki/Document#inhoud
[1]: https://github.com/HeinPauwelyn/FreeTime/wiki/Document#introductie
[2]: https://github.com/HeinPauwelyn/FreeTime/wiki/Document#werking-van-de-site
[3]: https://github.com/HeinPauwelyn/FreeTime/wiki/Document#blogs-reacties-en-commentaar
[4]: https://github.com/HeinPauwelyn/FreeTime/wiki/Document#toevoegen-van-een-blog-of-reactie
[5]: https://github.com/HeinPauwelyn/FreeTime/wiki/Document#overzicht-van-alle-blogs
[6]: https://github.com/HeinPauwelyn/FreeTime/wiki/Document#punten-systemen
[7]: https://github.com/HeinPauwelyn/FreeTime/wiki/Document#stemmen-op-blogs-en-reacties
[8]: https://github.com/HeinPauwelyn/FreeTime/wiki/Document#reputatie-punten-voor-gebruikers
[9]: https://github.com/HeinPauwelyn/FreeTime/wiki/Document#gebruikers
[10]: https://github.com/HeinPauwelyn/FreeTime/wiki/Document#overzicht-en-profiel-pagina
[11]: https://github.com/HeinPauwelyn/FreeTime/wiki/Document#gebruiker-rollen
[12]: https://github.com/HeinPauwelyn/FreeTime/wiki/Document#apis
[13]: https://github.com/HeinPauwelyn/FreeTime/wiki/Document#api-key-aanvragen
[14]: https://github.com/HeinPauwelyn/FreeTime/wiki/Document#apitopicgeeftopics
[15]: https://github.com/HeinPauwelyn/FreeTime/wiki/Document#apistemtoevoegen
[16]: https://github.com/HeinPauwelyn/FreeTime/wiki/Document#registratie-en-aanmelden
[17]: https://github.com/HeinPauwelyn/FreeTime/wiki/Document#registreren
[18]: https://github.com/HeinPauwelyn/FreeTime/wiki/Document#aanmelden
[19]: https://github.com/HeinPauwelyn/FreeTime/wiki/Document#aanwezige-gebruikers
[20]: https://github.com/HeinPauwelyn/FreeTime/wiki/Document#wachtwoord-vergeten
[21]: https://github.com/HeinPauwelyn/FreeTime/wiki/Document#admin-tools
[22]: https://github.com/HeinPauwelyn/FreeTime/wiki/Document#de-database
[23]: https://github.com/HeinPauwelyn/FreeTime/wiki/Document#tijdbesteding
[24]: https://github.com/HeinPauwelyn/FreeTime/wiki/Document#gebruikers-hun-rollen-en-wachtwoord

# Introduction

My project called Free Time was created for people who love extreme sports. You can create blogs on four topics: long hiking trails, winter sports, off-road sports and motor sports. These are publicly open to all registered users. Only the three best blog category are open to unregistered users.

The document you will find additional ideas and additional additives. The ideas are not elaborated but features that are subsequently added to the site. Extra additions are things that were not asked in the problem but were added to the site. Also found there are links to websites for additional information about a certain thing.
Also I would like to report that there had first coined another name ie. Fast Cycle hence throughout the namespace Fast Cycle.

# Working Site

## Blogs, comments and commentary

On the site you can have three different things stations viz. Blogs, reactions and comments.

- Blogs are the essence of the site and has the most to earn. A blog is basically a test piece in which a situation, experience or experience'm presented. Other blog such as advertising or blogs political views and degrading, humiliating or racist context as spam and removed as rapidly as possible from the site.
- Reactions and comments are allowed on any blog. The difference between them is a comment used for eg. Spelling or typos to notify the owner of the post. This has already been provided in the database but not elaborated. Comments for further explanation or to give an explanation on the blog. This is already fully developed.

### Adding a blog or comment

For a blog to add there is provided a dedicated button to the menu that takes you directly to the page to perform the action.

**Additional idea:** On this page you will find to make a mini text editor for your blog through [markdown] (https://en.wikipedia.org/wiki/Markdown) (see [Markdown Sharp] (https: // blog.stackoverflow.com/2009/12/introducing-markdownsharp/)) or wYSIWYG format. However, this is not further elaborated. Currently this text is plain and coded all html tags so HTML injection is impossible.

At the bottom you can choose one of two categories which is your blog. In aside can you find ideas and tips to make your blog better and better.

Also to add comments you find the same text editor for registered users, a registration form for the rest.

### Overview of all blogs

On the page you will find all the blogs that were created by users. You will find among others the total points, a brief description (usually the first two lines of the full article), the title, the owner and creation date. These are standard sorted by creation date, newest first.

There are also up to 25 items on one page. All other blogs appear on all pages that come after. You can go easily navigate through the pages by pressing the top and bottom using the page.

This logic is mainly carried out by the SQL server. At below you can find the entire query string. Fat numbers are variables that are not calculated by the SQL server but using SQL parameters. Later on the database.

```Sql
declare @pagina int = 1;
declare @items int; 
declare @paginas int;
declare @aantal int = (select count(t.id) 
                       from topic t inner join blog b on t.blogID = b.id 
                       where Verwijderd = 0 and (CategorieID = 6 or Categorieid = 7));

if(@aantal % 25 = 0) 
    set @paginas = @aantal / 25; 

else 
    set @paginas = @aantal / 25 + 1; 

if (@pagina = @paginas) 
    set @items = @aantal % 25; 

else if (@pagina > @paginas) begin 
    set @pagina = @aantal; 
    set @items = @aantal % 25; 
    end;
else if (@pagina <= 0) begin 
    set @pagina = 1; 
    set @items = 25; 
    end;
else 
    set @items = 25;

select topicid, blogID, naam, Verwijderd, Bekeken, creatie, CategorieID, GebruikerID, Tekst, mintwee, mineen,  pluseen, plustwee 
from (
    select top (@items) topicid, blogID, naam, Verwijderd, Bekeken, creatie, CategorieID, GebruikerID, Tekst, mintwee, mineen,  pluseen, plustwee 
    from (
    select top (@pagina * 25) t.id as topicid, b.id as blogid, naam, Verwijderd, creatie, Bekeken, CategorieID, GebruikerID, Tekst, mintwee, mineen, pluseen, plustwee 
    from topic t inner join blog b on t.blogID = b.id 
    where Verwijderd = 0 and (CategorieID = 6 or Categorieid = 7) 
    order by creatie desc
    )T
    order by creatie asc
)T
order by creatie desc;
```

**Extra addition:** On the page you can easily find a blog title. All blogs corresponding thereto will be displayed. Also for this logic is largely responsible for the SQL server.

## Points systems

On the site there are two points systems added viz. One for posts and one for users. They are extended uiteglegd hereinafter.

### Votes and comments on blogs

Both comments and blogs can vote. You can vote by clicking on one of the faces on a blog or comment. By reaction or blog each user can vote only once and is immediately recognized as definitive. You can give a maximum of four points between minus two and plus two except zero. It goes without saying that you can not vote for your own posts. This would be unfair with respect to users who do not.

With every blog and leave a comment below to find faces and numbers. If you go over the faces they are stained with the mouse. This shows how you are going to vote, if you click an Ajax request is sent to the server and the voice is added to the database.

![image](https://cloud.githubusercontent.com/assets/16222780/17643188/53c44c72-6162-11e6-8cf5-95bb19fb7724.png)

letter | meaning | explanation
-----: | : -------: | ---------------------------
A | A happy face | This can give you a pretty good post and corresponds to a plus point for the post.
B | Smiles | This can give you a fairly poor post and is consistent with at least a point for the post.
C | Two happy faces | This can give you a very good post and is consistent with plus two points for the post.
D | Two angry little faces | This can give you a really bad post and is consistent with minus two points for the post.
E | Total number of votes at the post. | Here the sum is given by all previous votes.

The total number of postal votes will be calculated on the number of faces that was given. A total of seven points can be calculated by, eg. This formula _6 * (+2) + 2 * (+1) + 5 * (-1) * 0 * (-2) _.

On the basis of this formula, we know that there are six times two points, one point two times, and five times min were given a point. This was, however, zero times minus two points given. This calculation is performed on the server and only the total is imparting to the browser.

The voices that the user releases or be stored in the database, but this is completely anonymous! All users can not see who has voted for your post does not own their own posts or administered voices.
Also know that you can only vote from 100 reputation points (see explanation below). This was done especially for holding multiple accounts per user to be used only by voting for their own posts and so on rapper reputation to earn points than honest users. This unfair use word [sockpuppets](http://en.wikipedia.org/wiki/Sockpuppet_ (Internet)) or [cloning](https://nl.wikipedia.org/wiki/Kloon_ (Internet)) called.

**Extra addition:** You can see live count the votes or subtract because we use became SignalR. So you can follow the ratings without reloading the page.

### Reputation points for users

Reputation points are a good indicator of how trustworthy the user is on the site. These can be earned by using the site in an active and positive manner.

Reputation points can only be earned by the votes received on blogs and comments from other users. Below is an overview how many points there are to earn on any given vote. Note that there will lose at a poor rating points.

        | Two negative votes (-2) | A negative vote (-1) | A positive vote (+1) | Two positive votes (+2)
------: | : -: | : -: | : -: | : -:
blog | -5 | -3 | +5 | +10
comment | -10 | -5 | +3 | +5

The reason why blogs are different is because blogs have a greater value than the site reactions. Without blogs the site can include not work. Even with a bad review on a blog, is punished less severely than a bad reaction.

**Additional idea:** At the top of the header of the site you will find these two icons everywhere. An additional idea here was to demonstrate the points earned live (via SignalR) located at the left icon and new reactions or commetaren to the right icon by means of a label that was placed there. However, this idea has not yet been worked out.

![image](https://cloud.githubusercontent.com/assets/16222780/17643226/9eafef2e-6163-11e6-9d07-4f72d12ece45.png)

## Users

### Overview and profile page

On the website you can also find a list of all users. You can have the name (link to profile), profile picture, number of points and show favorite categories. On the profile page, you can find more information about this user, and even a small text about him (to be implemented in the site). You can also directly view the best blogs that user.

Note that using user names and email addresses. The latter will not be publicly displayed and is completely private.

### User roles

On the site there are numerous three roles for users:

- Regular users: they have the fewest rights and you point all right from one's reputation.
- Super User: Do you have this role as 100 points. If you have this you can vote and blog comments.
- Administrator: from 500 points you get assigned this role. From then on you can use the admin tools (more on this later).

If you lose points and is among the 100 or 500 points, you lose even these roles.

## APIs

We propose to have only one API to retrieve all topics. Yet there is a second "invisible" API created to be able to vote. To use the API, you need a key.

### API key applications

You can apply on the website one API key per registered user. This is 45 characters long and contains large and small letters, numbers and dashes in each case on the ninth, 18th, 27th, 36th and 45th place. This key is valid for six months and can extend you for another six months starting after the original expiration date from the fifth month of the request. The API-key itself remains the same.

This system is designed for little or no control APIs used and check.

### `Api/topic/geefTopics`

On this site you will find the API that is available to anyone via an API key. If you talk to this API you get all the blogs of the website.

### `Api/Stem/Toevoegen`

This API is protected by all users. However, it is used by itself, the site for adding a voice. In the system there is also added a special common user with an API key. Only this key can access this API. However, this API is an HTTP PUT method.

## Registration and log in

### Registration

Upon registration give you fill various matters such as your e-mail address, twice the password you want to use, your username and your two favorite classes. After completion you will activate an e-mail with a link to your account as you can use the site. You can also register by using Facebook.

**Additional extension:** On the registration page you also see a modern [reCAPTCHA](https://www.google.com/recaptcha/intro/index.html) are where you just need to tick a tick.

### Log in

You can log in to the site with your email address and password or via Facebook.

### Active users

You can sign up with one of the accounts in Excel table in Annex One. You can also find it in the Excel file in the folder.

### Forgot your password

If you have forgotten your coat floor, you can easily change your password. You will receive an email the link where you can change your password after completing a CAPTCHA.

## Admin Tools

As mentioned earlier, you can use the admin tools from 500 points. This is actually a queue size of all the blogs that you can judge. Here there are only two possibilities: good or bad. Everything is tracked and if the difference is greater than three, the decision is made by the server.

- If the blog three times was properly assessed down by three different users, it is removed from the queue and continues to blog on the site.
- If the blog three times more poorly judged by three different users, the blog is removed from the system.

The difference must always be at least three, which is designed to eliminate false reviews.
Administrators also can see all deleted items. These are displayed by a light red background.

# The database

Below is the complete database schema to A3, and the image in the folder. Backing up the database you will find as bin file in the same folder.

[![image](https://cloud.githubusercontent.com/assets/16222780/17643261/e39f2bda-6164-11e6-97b6-aa445c86fca1.png)](https://cloud.githubusercontent.com/assets/16222780/17643261/e39f2bda-6164-11e6-97b6-aa445c86fca1.png)

# Timeuse

In the summer, I was already started a similar project like this but with web forms. Yet I have this can obtain all that time on the other students. Most of the time went into making the list and the detail page of the blog, including SQL queries, tables and migrations. Thereafter, the authentication and authorization system and the creation of database tables and table relationships.

The biggest problems were the migrations of identity framework that not people managed and third party login system from Twitter and Google, which I did drop eventually.

# Users, roles and password

Allows you to log into the site with the email and password.

![image](https://cloud.githubusercontent.com/assets/16222780/17643244/3e44a8d6-6164-11e6-93d7-2b34a22b5ccc.png)