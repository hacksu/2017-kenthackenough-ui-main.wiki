# Dev Guidelines

Hey! Thanks for helping us develop our project! Excited to be working with you!!

## Getting Started

This is for people who aren't sure how to set up the project.  If you already know that, skip down to Workflow.

Get the code up and running by cloning the repo, checking out the branch you want, and following the instructions in the Readme file.  If you aren't sure how to do that, that's okay!  Feel free to ask anyone on our dev team. 

Basic commands:

`git clone https://github.com/hacksu/2017-kenthackenough-ui-main.git`

`cd 2017-kenthackenough-ui-main`

`git checkout [whatever branch]`

`yarn`

`yarn start`

(Make sure you have yarn installed globally!) 

## Workflow

Once you're [familiar with what we're trying to do with the site](https://github.com/hacksu/2017-kenthackenough-ui-main/wiki/Website-Outline), and you have the code up and running, you're ready to start contributing. You have two options:

1.) You can look at the "Issues" section, and find something that needs done, or

2.) If you want to add/change a feature, you can add an Issue to the page. 

### ADDING ISSUES:

Issues can be anything from bugs to new features.  Please detail what exactly the issue is going to address/add as thoroughly as possible, even if you plan on tackling it yourself -- I know it's tempting to surprise us with your awesome ideas, but we want our whole team to be in the loop! 

If you think your issue will take more than two or three hours, try to break it into smaller, sub issues.

If you're adding an issue, please assign it a Milestone.

* Milestone 1 is already passed, but you can add things that are urgent/necessary to this milestone still.
* Milestone 2 is anything that should be done by August 1, including the application, login, and mailing list.
* Milestone 3 is the complete website, along with fancy non-essentials, such as the library page.

If your issue is urgent/important, you can also assign it a priority label, such as "Urgent!" "High Priority", "Medium Priority" or "Low Priority".

Issues should also be added to the 'to-do' section of the "Projects" panel to track their progress under the appropriate milestone.

### TAKING ON ISSUES:

If you decide to tackle a given issue, please put your github name as the "Assignee" for the issue, and move the issue to the "In Progress" section of the projects panel. 

If an issue already has an assignee, or already is in the "In Progress" section, reach out to the dev team on slack before you start to work on it. 

Feel free to start your own branch to work on your issue!  "Develop" is the branch we use to push updates as we get closer to the next milestone, while "Master" is where we store changes made to the current milestone.  Don't work on either of these branches unless you know exactly what you're doing.  If you have questions about this, or which branch to use, feel free to reach out to us.

Add and commit your changes as often as you'd like.

### CLOSING ISSUES:

You've closed an issue! Congrats, and thanks!

Add and commit your changes, and push them to the appropriate branch.  You can actually close your issue on github in the commit message!  For example, if you're working on issue number 12, you could commit like this:

`git add *`

`git commit -m "Adds x feature, closes #12"`

`git push`

And because you mentioned a number after a hashtag, github will automatically close that issues.

Once you have an issue closed, please remember to move it to the "Finished" column in the projects folder, and check to make sure it's closed.

### Merging & pushing to production

Before you merge onto any branch, check to make sure that it's okay with Ben, Nick, Sami, Isaac or McKenzie.  

We're psyched to get your code up on the website, but don't worry about pushing it to the public url (http://khe.io) -- if you want it up, please ask Ben or Nick to push it to production for you.

Thanks so much for being part of our team!  We love you dearly.