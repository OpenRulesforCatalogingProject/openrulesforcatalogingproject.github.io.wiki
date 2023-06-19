# Updating Intro Pages in GitHub

From GitHub Desktop:
* In Local repository
* Sync any changes from Main since last update
* View files in Explorer

In Explorer, navigate to:
* GitHub > github.io 
* Open _pages folder
* Content for various pages can be found here as indicated
* Open a .md file with a text editor (like Notepad++) to make changes
* When done, push commits back to main

# Pages Folder Directory & Content Location
File: 
_pages/ORC.md
* This is the Home page
* Contains content to display on the home page when launching https://openrulesforcatalogingproject.github.io/ORC/

Folder: 
_pages/About
* Contains separate files to display as individual links to other pages on the nav bar under the About heading; Content for each page is found in the individual .md files
* Scope.md
* Vision.md

File: 
_pages/about.md
* Contains content to display on the “About” page (which is linked on the navigation bar)
* Also contains links to the Vision and Scope pages
* Text on this page should be added under the (: .no_toc ) line and before the links to the Vision and Scope files

File:
_pages/About/Scope.md
* Contacts only the language for the Scope statement

File:
_pages/About/Vision.md
* Contacts only the language for the Vision statement

# To Add Pages:
Choose the folder for the heading on the nav bar where you want the link to appear
Copy an existing .md file or create a new one in the appropriate folder.
Example:
* Add a new “Core Committee Members” page
(See this file for example of top level info (About/Core_Members.md)
* In the About folder, add a new .md file
> * Content can say “Content coming soon”
> * Identify the permalink path name
> * We want this one to display on the website under ORC/about/Core/
> * Add a link to the new page directly to the parent page (About)
* Open the about.md file
> * Add the new link to this page to generate a new heading
* Add the new page to the Navigation Bar
> * Open the navigation file found at _data/navigation.yml 
> * Add a child entry under the “About” section
> * See the newly added “Core Committee Members” for example

# Navigation
* Folder: _data
* File: _data/navigation.yml
* Edit this file to change the links across the top or on the side navigation bar

# Splash Page
* Folder: _layouts
* Files: _layouts/splash.html
* The splash page displays an image on https://openrulesforcatalogingproject.github.io/
* Edit the html <section class=”page_content” itemprop=”text”>
* Add/edit the path to an image 
* Add/edit the URL for the image to link to a specific page
* Images are stored under /assets/pictures



