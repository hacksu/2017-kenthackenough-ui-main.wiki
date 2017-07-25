# Kent Hack Enough 2017 UI Overview
## Website Functionality

KHE's theme this year is 8-bit retro gaming party.  Pages are either 'playable', meaning the user has a player they can control who navigates an 18x13 grid of solid and non solid blocks with simple, 2d physics, or non playable, which are pages that function normally.  

This guide outlines the ULTIMATE GOAL website, which won't be achieved until milestone 3. 

### An Intro to our VUE Environment

If you're familiar with Vue and Vue projects, you can skip this section!

If you're completely new to Vue, you should check out [the Vue 2.0 docs](https://vuejs.org/v2/guide/) in addition to this guide.

Vue works like a tree, where each branch is a 'component'.  Khe.io will really always just point to index.html, which loads main.js.  In index.html, there's a tag called \<router-view\>, which will load a component according to the routing guide in routes.js.  For example, if you go to khe.io/ , it will load the "Home" component from that folder.  

The "home" component then has it's own components, which you can see are loaded through home.js, and inserted into the html as tags such as \<person\> in home.html

### Site Navigation

The main page should always load from khe.io, unless possibly a user is logged in and has cookies pointing them somewhere else. 

From the main page, desktop users can scroll down to open a menu displaying all the different site paths. 

Mobile users have the navigation bar taking up the majority of the page on the landing page, with relevant links, player controls, and forms also appearing in the 'navigation pane' as necessary. 

##  - - - - - Main page - - - - - 

The landing page should have links to all social media, a clear, appealing way to apply, and clear links to sponsor info and information about the hackathon. Below are images of the current landing page, as well as the concept mockup for the landing page's full functionality. 

![Landing page](https://s3-us-west-2.amazonaws.com/s.cdpn.io/795933/Screen%20Shot%202017-07-21%20at%202.02.04%20AM.png)
![Landing page mockup](https://s3-us-west-2.amazonaws.com/s.cdpn.io/795933/20158142_1767573906605377_1390492704_n.jpg)

### Main page Links: 
* Sponsors (links to ./sponsors)
* Contact Us ('mailto: staff@khe.io' link)
* Social media
    * Facebook
    * Twitter
    * Instagram
* Last year's site (2016.khe.io)
* Event info (./about)
* **If not logged in:**
    * Apply (./apply) 
    * Log In (./Login, or maybe just a login popup?)
* **If logged in:**
    * Log out  
    * To the Library (./Library)

## - - - - -  ./Apply - - - - - 

The apply page allows you to customize your character, and then, as the user types their responses, shows an animation of their character attacking and defeating various 8 bit monsters.

### Application Info: 
* Name
* Email ( THIS SHOULD ALREADY BE COLLECTED WHEN THEY SIGN IN WITH PASSWORD )
* School
* Age
* Class (Freshmen, Junior, Sophomore, Senior)
* Gender
* Phone Number 
* T-shirt size (S-XXXL)
* \# of Hackathons Attended
* Travel reimbursement
* Dietary Restrictions
* Github/LinkedIn
* Resume Upload
* Checkbox MLH Code of Conduct (REQUIRED TO CONTINUE)
* Checkbox MLH Datasharing policy (REQUIRED TO CONTINUE)

## - - - - -  ./Sponsors - - - - - 

By September, the Sponsor page should have the logos of all the sponsors we have, as well as a blurb directed towards potential sponsors, and possibly a thank you to our sponsors. PayPal Payment on the site for sponsors. (I highly recommend making this section scrollable somehow!)

## - - - - -  ./About - - - - - 

Pretty similar to the information on <http://2016.khe.io>

## - - - - -  ./Library - - - - - 

This will be implemented last, because it's very superflous to the functionality of the site. 

Users can use their 8 bit character to explore an 8 bit castle version of the library, seeing eachothers' avatars, visiting virtual sponsor tables, and getting virtual swag.

The library has yet to be fully mapped out, so add to this section as needed. 

## - - - - -  OTHER FEATURES TO CONSIDER- - - - - 

### ./Contact

An actual form to contact us, "Contact Us" Link should be a link to the contact form, and also the contact form should include our email at the top. Last year we just had our email that linked to our contact us form.

### ./Schedule

The event's tentative schedule.

### ./Live

A page with live updates on what's happening during the event.