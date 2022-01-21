# The main Application window and segments

[![1_MainWindow](https://i.vimeocdn.com/video/1353492895-29891c102d9b2a317b07d6dad27e40e22753e53d88fa582810b580806a4a7427-d_800x530)](https://vimeo.com/668432504)

Double click on the .py file with your choice of editor will open the main application window. It is made of two parts: the first part contains the main window with a 2x2 matrix including buttons, image, and data view;  the second part is a video controller underneath the main window. 

# Open a video file. Play, pause, scroll and stop the video

[![2_OpenVideo](https://i.vimeocdn.com/video/1353493029-8c3b8ce8a6c6786a9ac1af0529e7e77dfeb99d86b3ef71430cbbb8789d08b28e-d_800x530)](https://vimeo.com/668432526)

The top-left file panel will let the user select and open a video file on the main application window. The bottom controller winder can be used to play, pause, scroll and stop the video.

# Buttons and widgets

[![3_ButtonsAndWidgets](https://i.vimeocdn.com/video/1354168225-53a068c57629971c9b6c90ebf14d5df977048bd7ab95090bcc1e46fb6ec49b05-d_800x530)](https://vimeo.com/668745258)

A soccer game video is made up of a sequence of events from an analytics perspective. For example, if Player A passed the ball to Player B, and Player B shot and scored, this will be considered as two events. Each event should have the following attributes:
1. Player Start, the player who initiates the event
2. Player End, the player who receives/ends the event
3. Event Type, type of the event conducted
4. Score H, home team score at the time of the event
5. Score A, away team score at the time of the event
6. Result, the result of that event (a.k.a what happened)
7. Video Start, starting timestamp of the event on the video
8. Video End, ending timestamp of the event on the video
9. Game Start, starting timestamp of the event in the game (most likely its different from the video time)
10. Game End, ending timestamp of the event in the game
11. Location From, starting location of the event on the pitch
12. Location To, ending location of the event on the pitch

Attributes 1 to 6 can be either clicked or entered on the main window. For each button frame, there is also a label at the bottom displaying the last clicked content. This would be useful for the user to tag multiple events from the same player without clicking on the same button repetitively.  

# Video and Game time synchronization function

[![4_VideoGameTime](https://i.vimeocdn.com/video/1354169054-5ee3f1ce9072100bd1011b76296c863c5a2eb0238da53f38b7ec7fb89e500683-d_800x530)](https://vimeo.com/668745356)

Video time is captured directly from the media player when adding a new entry to the data table. Video start and end data are automatically calculated from video time by subtracting and adding 2 seconds. Game time, however, can be set with the sync button. By inputting the current game time in the entry box and clicking the sync button, the application will record the time difference between video time and game time. Therefore, game time will be added to the data table automatically.  

# Input location data

[![5_LocationData](https://i.vimeocdn.com/video/1354168815-46f98b81de8faded93a5caf0981faca94f65bb40e247eb9cbcebd76693facec2-d_800x530)](https://vimeo.com/668745411)

Using the grid image on the main screen, the user can click on the image to record the location data from each event. The first click on the image will be recorded as the location from data, and the second click will be recorded as the location to data. Highlighting on the data table will be able to show which location data is recorded. With the clean button, both the location from and to data will reset.
 
# Add/delete event as a data row

[![6_RowAddDelete](https://i.vimeocdn.com/video/1354168937-d92cc3f2dae61927eafffa1652aae1c15b2fb06dbcd65c834665f30f1736d75c-d_800x530)](https://vimeo.com/668745496)

With the click of add button, a data row will be created and presented on the data table. The data table will only present the last five rows entered, and the delete button on each row will help the user to remove that entry. 

# Export data

[![7_Export](https://i.vimeocdn.com/video/1354168730-dea2fab8c1d851d6475481eb73ec1295bed18fab3c6fa1f808171dc5fead8ac3-d_800x530)](https://vimeo.com/668745523)

The export button will generate a Tagging_Export.csv file containing all of the data rows recorded since opening the application. The file will be exported to the same directory as the .py file. 