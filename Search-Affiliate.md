## What is the Search Affiliate

The search affiliate is an id/string that is sent with the form submission to search.usa.gov. It helps search.gov know which site the user is coming from when they want to search for something. It exists as a hidden input element in the search form

<img width="705" height="346" alt="image" src="https://github.com/user-attachments/assets/895b3891-3ca6-475b-bdd0-7e8a47f6249f" />

## How do we change it?

### To change it on our local machines

This is as simple as running a `drush` command. To set the value to `your_value_here`, you can run this command in your terminal:

*** 
bin/drush state:set usagov_affiliate "your_value_here"
***

## Where is this implemented in the source-code?