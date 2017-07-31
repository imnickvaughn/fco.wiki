# The Journey
![](http://pinemeadowcounseling.org/wp-content/uploads/2014/10/Fotolia_73899830_L-e1421886176309.jpg)

## Learning about the Github workflow
We are now able to edit WordPress sites (DreamWeaver) on a local server (WAMP) and still have access to the Wordpress Editor GUI using Github!

###Here are the steps of the Github Workflow (with the ones that confused me/weren't well documented, in more detail)
See below for everythign up until now (ie. Dreaweaver, Wordpress, and WAMP setup...etc.)

-Install Github Desktop and become member on Github.com
-Create repository on Github.com (name it what you want your file/project to be
-Create a local place to store your projects
-Once its created click the green "clone or Download" button and select open in desktop... this will automatically create a connected repository in your local Github
-Now to immediately test it for our needs we will create a text document, "Hello World", in the repository folder that was just made which is in the local place to store projects
-You should see it immediately in the local Github
-Now to get it to show in the remote Github we must create a new branch. For now just make sure you did this in the local Github, but its able to be done on either one just different steps. So, I named my branch "Hello.World".  Then in local Github under the changes tab in the bottom left corner you need to fill out the summary and Description. Click Commit. Then at the top right you will see a button that says Fetch origin, click that. Now if you go to your remote Github main repository splash screen and you go into the repository that you had connected you will see that there is a new branch! There should be a notification that says ;Your recently pushed branches' with a green button beside it that says 'Compare and Pull Request'. Click that button. Now you will see your new content! Click the green 'Create a pull request' button. Then you will see a new green button that says 'Merge pull request'. Click that! Then you will see a new green button that says 'Confirm merge'. Click that! Congrats! Now if you go back to the main repository screen (by clicking on <> Code at top left) you can see that both the master and the other branch are now the same and have your new content within. SOOOOOO NOW YOU CAN DO THIS WITH ALL SORTS OF CONTENT (COUGHCOUGH) A WORD PRESS WEBSITE!





## ...The Rest of the journey

INITIALIZE WEBSITE and WAMP SERVER
We need to…
Decide on and find and purchase a domain and hosting for the company (Godaddy.com ~$30/domain/2 years for domain, inmotion ~100/3 years)
Get email hosting (zoho.com, migadu (if more than one domain), or yandex)
Receive and Send @yourdomain emails using gmail (https://raamdev.com/2009/removing-the-gmail-on-behalf-of-sender-header/)

Installing WordPress on Windows and with WAMP (http://www.wpbeginner.com/wp-tutorials/how-to-install-wordpress-on-your-windows-computer-using-wamp/)
Install WAMP and prerequisite packages (http://forum.wampserver.com/read.php?2,138295)
Open phpmyadmin by typing this into a browser: http://localhost/phpmyadmin
	...the rest of the instructions are self explanatory

Enter the password you just made into Wordpress

CONNECT DREAMWEAVER and WORDPRESS WEBSITE ON WAMP SERVER
https://www.youtube.com/watch?v=TmXOjhYD64s

Remove the tramp stamp (wordpress and Sydney) at the bottom of  the page with dreamweaver and the developer tool in your browser

WEBSITE DESIGN
Trash all the content (Posts, pages, comments…)


This explains how to make a polished Wordpress website (https://youtu.be/OVoXDk8ps10?t=14m50s)
Add, Install, and Activate Theme: Sydney (https://youtu.be/OVoXDk8ps10?t=17m17s)
Add, Install, and Activate Plugins: Sydney Toolbox plugin and Page Builder by SiteOrigin



Change settings (site title, tagline, permalink)
Go to logomakr.com to mock up a logo

Create your services in dashboard

Do this same thing for all your sections.  Fill the content out in the left menu and then add them to your front page.




http://www.websitebuilderexpert.com/what-you-need-to-build-a-website-checklist/#google
 Google Analytics by MonsterInsights plugin







Copying WEBSITES

Install Wordpress on the cPanel – file directory on the server (this is going to give it the proper configuration)
Make sure it asks what you want your home directory to be and just leave it blank so home page is yourwebsitename.com and not yourwebsitename.com/home
For WordPress websites you just copy over three files:
	Wp-admin
	Wp-content
	Wp-includes


