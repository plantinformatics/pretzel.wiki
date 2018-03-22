
## setup alternate build for the non-security version of Pretzel;
based on some build configuration or a simple setup command, the frontend api sources will use either :
... import UnauthenticatedRouteMixin from 'ember-simple-auth/mixins/unauthenticated-route-mixin';n
... import AuthenticatedRouteMixin from 'ember-simple-auth/mixins/authenticated-route-mixin';
One way would be to have alternate files for the the 2 versions, e.g.  https://github.com/minichate/ember-cli-conditional-compile
Another alternative is to define blueprints for the alternatives; https://ember-cli.com/generators-and-blueprints


## themes :

http://www.emberjsthemes.com/themes/view-theme.php?theme_id=1001
https://github.com/puikinsh/gentelella
gentelella looks more refined than the emberjsthemes, but also seems more effort to integrate

colour scheme :
https://www.npmjs.com/package/ember-cli-jquery-ui : Change your jquery-ui theme ...
toggle button styling :
https://www.npmjs.com/package/ember-cli-toggle : theme - One of 'light', 'ios', 'flat', 'flip', 'skewed', 'default'. ...

## split off the  alias and marker layers :
API :
aliases : get all alias groups pertaining to a given list of chrs,
  additional parameter : list of chrs for which aliases have already been received
 (or some other method to avoid getting the same information again, because large overlap between alias groups of chrs)
markers : get the markers of a chr, within a range

## add tags for chrs :-1: 
e.g. CS7A could be tagged CS, 7, 7A, A
could be embedded in the object (chr), but because of size disparity and its use as an informal index, it suits to have a separate document/collection.
API: get list of object IDs, given a list of tags (maybe option for sub-string, but perhaps not regexp?)

## FeatureAdd: Toggle map scale views :
Enable user to toggle view to display maps on unified scale OR (as it is now) on a different scale for each map axis.  Would enable a simple visual comparison of genome size difference.  Would be useful for figures as well.