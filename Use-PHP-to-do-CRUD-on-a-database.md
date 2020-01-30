This is the assignment A05 for "Section 5: PHP and databases with MySQL/MariaDB".

You should save your work in `work/php`.



Prerequisites
-----------------------

You should [install a web server like XAMPP](Install-XAMPP-with-PHP-and-MariaDB) to be able to retrieve your web pages from the web server.

You have previously attented a course on databases using MySQL so you now your way around the database server and basic SQL.

You attained the lectures on PHP and databases, so you have basic knowledge on how to code PHP and how to connect to a database and run your website through a web server.



Preparations
-----------------------

We are going to build a database driven website using PHP and [PHP PDO](https://www.php.net/manual/en/book.pdo.php).

There are some sample code available in the course repo `example/php` that might be useful.

We are going to build a Create, Read, Update, Delete (CRUD) application. 

Start by creating a copy of your `work/report` to `work/php`.

```
# Go to the course repo
cd work
cp -ri report php
```

Save all your work in the `work/php` directory.



Requirements grade 3
-----------------------

1. Update your pages `[me,about,report].html` and save as `.php`.

1. Create a header `view/header.php` and put the common header elements in it. The other pages should include this file.

1. Do the same with the footer in `view/footer.php`.

1. Apply a common page structure to `[me,about,report].php`. Where is the PHP-code and where is the HTML-code. Prepare to make it easy to build more pages.

1. Create a new page `search.php` (using your common header and footer) that is a basic search engine that uses a HTML form and connects to your database and performs a wildcard search in the `tech` table (or another table of your choice). Ensure that the table contains at least 7 rows and three columns.

1. All pages should be placed to your website navbar.



Requirements grade 4
-----------------------

1. Do all requirements for grade 3.

1. Make your duck a bit more dynamic, either by:
    1. Use a JavaScript timer to hide and show your duck.
    1. Attach some event to parts of your page, that depending on the user interaction hides/shows the duck. 

1. Add another page `flag.html` which has three links showing three different country names. Each country flag should be displayed when the user clicks the country link. The flags should be created using pure HTML/CSS (no images).



Requirements grade 5
-----------------------

1. Do all requirements for grade 4.

1. Add a select/option form element and fill it up with some municipalities (at least three) in Sweden. The municipality data should be `fetch()` from a json file and used to populate the select/option. When the user selects a option, another fetch should be done to retrieve and update the HTML table with all schools in that municipality.

1. When the flag is displayed, hide the flag when the user clicks on it. Use a CSS transition to make a smooth transition from displayed to not displayed.

1. Organise your code for flag and duck, using JavaScript object `{}`, where feasibble, using properties and methods.
