There have been a number of questions that have been raised during the development of the Tuxsters project - this wiki will store information about questions raised and decisions made during the process, along with any other relevant information.

### Submissions###
A member of the site can upload a video to you tube.  The video should be tagged with Creative Commons http://www.youtube.com/yt/copyright/creative-commons.html.  The user should select a portion of their film to show for the nominations.  Verification checks confirm that this is indeed licensed correctly, and hasn't already been submitted by someone else.  This will be further enforced by a hash to confirm that a video hasn't been submitted under a different url.

### Judging###
A member of the site can review any video they haven't uploaded.  Each video is marked for different categories. and the film is categories describe the film content.

### Results###
For the award ceremony a page will be generated that displays the results.  These results pages will display 4 nominees, and allow the presenter to click on all 4 video screenshots to play the nominee clips.  After all clips are played there will be a button that appears that will allow the presenter to display the winner.  If a film maker is not going to attend the can make an "In absentia" video clip, and in that situation the in absentia clip (20 seconds) will be played in full.

If the film maker (or representative) has attended they will get 20 seconds from when they get to the stage before the music starts to get them off the stage.  These timings are configurable, and therefore will need some planning.

The interesting thing about this whole operation is that it is run almost entirely on line, using a web front end for everything.

* Submitting
* Judging
* People's Choice Awards
* Results presenting
* Next day results.
* This should mean that it is possible to present from any laptop at oggcamp.



###Categories / Films###
When submitting a film, the film maker will describe the film using a set taxonomy.  They can also petition to add film types to the available list of film types - however there needs to be other films that comply with that film type - otherwise there would be no competition, and they would win by default.

* Tuxster Nominated = film reached the final 4
* Tuxster winner = film received a tuxster
* Tuxster entrant = Film has been entered into the tuxsters



###Authentication###
Authentication will be provided by OpenID - in the same manner that CampFire Manager does.  This will allow a user to be tracked within the site, and to record the rating for a film for a user.  this will prevent a user from voting for the same film twice, but will allow a user to alter their existing vote.



###Technical Notes###
I have decided to develop this using CodeIgniter, PHP MVC framework.  The following points need to be taken into account :

1. The site uses modrewrite to remove the reference to index.php - for example www.tuxsters.com/index.pxp/about becomes www.tuxsters.com/about - this makes the site more accessible for search engines.

To accomplish this the following apache configuration file had to be configured to allow the .htaccess files to operate - /etc/apache2/sites-available/default



***

* Time limit for videos - Maximum time limit?
  * If we have films that are going to be judged - then if they re all over an hour long, then we could be looking at the best part of 4 hours just watching films.  That could be  big ask for a judge.  Suggest that a maximum time limit of 20 minutes?
* Time limit to be handed in - before OggCamp
* How long should someone have to produce a film?  
* How will the event be advertised  on podcasts / in linux format
  * Arrange for Tuxsters to be advertised on Linux Outlaws
  * Arrange for Tuxsters to be advertised on UUPC 
  * Arrange for Tuxsters to be advertised in Lunx Format (Community page - Les Pounder) 
* Where will the event be advertised
  * See above
* How long to judge
  * How long will the community have to judge
* Who will judge
  * Judging will be performed by the community - however you cannot judge your own film.
* How to present results
  * Show all films?
* Categories / Themes
  * Should there be theme for the films
* Rules
  * Cannot judge your own film
* How can a user submit a film?  Should they upload it somewhere?  Perhaps Youtube
* Standard format for submission
  * All AVI
  * Suitable for all players eg Macintosh / Windows
* Is there a theme or can a film be about anything
* Rules for Judges
* People's choice awards
  * All attendees can vote on their favourite film - the film will receive the people's choice award
* If you win
  * A resin tuxsters  - suggest a tux ?
  * A png sticker "Winner of the 2013 Tuxter"