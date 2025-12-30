An "affiliate" code identifies our queries to SearchGov. We use two, one on English pages and the other on Spanish pages. These values are stored as Drupal state, so we can change them on the fly (sort of). A cache clear and re-building of the static site is necessary, of course.

To update the code(s): 

1. `cf ssh cms` (in the space where you want to do the update)
2. Run these commands: 
```
# source /etc/profile
% drush state:set usagov_affiliate "your_ENGLISH_value_here"
% drush state:set usagov_affiliate_es "your_SPANISH_value_here"
% drush cr
```
3. Run a search from the cms site and verify that Search has changed as desired.
4. Log in to the cms and re-save a page (no changes required) to trigger static site generation.