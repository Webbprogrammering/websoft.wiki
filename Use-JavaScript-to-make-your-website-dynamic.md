This is the assignment A03 for "Section 03: Section 3: Client side JavaScript with AJAX".

You should save your work in `work/s03/a03`.

**PRELIMINARY WORK, YET TO BE RELEASED**



Prerequisites
-----------------------

You attained the lectures on HTML, CSS and JavaScript so you have basic knowledge on how to code JavaScript in the browser.



Information
-----------------------

You should program JavaScript together with HTML, CSS and the Fetch API to show how your page can be updated dynamically, without page reload.



### About the REST API

AS a sample REST API we will be using "Skolenhetsregister publikt API" which is about schools in Sweden. You should only use the API to download the data to json-files, there is no need to retrieve the data directly from the REST API, using JavaScript (due to CORS).

The link to the API is:
*  http://api.scb.se/UF0109/v2/

You should fetch all schools in a swedish municipality (kommun) of you liking. Such a sample fetching is available in `example/javascript/fetch/data`.

You may choose another API if you feel like it, but read the assignment first to see if the API can solve the requirements.



Requirements grade 3
-----------------------

1. To your `work/report`, add a page `schools.html` which does `fetch()` on all schools in a municipality of your liking, when you click a link or button on that page. The result should be displayed in the web page in a HTML table.

1. Style the HTML table so that it looks nice.

1. Add another page `flag.html` which has three links showing three different country names. Each country flag should be displayed when the user clicks the country link.

1. All pages should be added to your website navbar.



Requirements grade 4
-----------------------

1. Do all requirements for grade 3.

1. Add a select/option form element and fill it up with some municipalities (at least three) in Sweden. The municipality data should be `fetch()` from a json file and used to populate the select/option. When the user selects a option, another fetch should be done to retrieve and update the HTML table with all schools in that municipality.

1. When the flag is displayed, hide the flag when the user clicks on it.



Requirements grade 5
-----------------------

1. Do all requirements for grade 4.

1. When the user clicks on the flag, (1) make it change its visible form and (2) start a JavaScript timer that will hide the flag after one second. The user can then click the link again to see the flag again.
