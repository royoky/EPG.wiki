# Thumbnail

## # Thumbnails = section
* On Focus : change the display (background color, border or animation) -> to be defined
* RC_OK : action/function -> open DETAIL_PROGRAM_VIEW
* RC_PLAY: action not available if the program is in the futur else open read program and quit EPG
* RC_BACK : quit focus and go to corresponding menu

## # In section

### Title
header of the thumbnail
### image
* image of the program
* size of the img is fixed for a 1280x720 screen
* default image if image of the program not available
* contain a small image of channel logo in the right bottom corner
* Can show an incrustation of a "play image"
### Time zone
Time zone -> action to catch current time
Switched mode base on the return of the function
Display  
* Hour (or day) if program is not started yet
* progress bar  if program is still on live -> calcul remaining time for the program
* time left for replay if program is finished -> calcul time (7 days - end of programm)
