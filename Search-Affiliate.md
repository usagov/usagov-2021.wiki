## What is the Search Affiliate

The search affiliate is an id/string that is sent with the form submission to search.usa.gov. It helps search.gov know which site the user is coming from when they want to search for something. It exists as a hidden input element in the search form

<img width="705" height="346" alt="image" src="https://github.com/user-attachments/assets/895b3891-3ca6-475b-bdd0-7e8a47f6249f" />

## How do we change it?

### To change it on our local machines

This is as simple as running a `drush` command. To set the value to `your_value_here`, you can run this command in your terminal:

    bin/drush state:set usagov_affiliate "your_value_here"
    bin/drush cr

### To change it on our environments

You can run the same Drush command but will need to SSH into the CMS first, and then run the static site generator

    cf login --sso 
    cf ssh cms

Then when SSHed into the CMS environment

    source /etc/profile
    drush state:set usagov_affiliate "your_value_here"
    drush cr

And after this is done, you must **run the static site generator** in order to have this change seen on the front end.

## Where is this implemented in the source-code?

You can see the templates and the code that handles the value change in the diff seen here: https://github.com/usagov/usagov-2021/pull/2361/files

