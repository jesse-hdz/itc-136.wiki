1. _In terminal:_
* cd Desktop
* vim Stats.desktop

2. _Type i for insert_

3. _Type:_
[Desktop Entry]
Version=0.1
Name=Stats
Comment=ITC 136 icon
Exec=/usr/bin/gnome-terminal -e "bash -c '/usr/local/bin/stats; bash'"
Icon=/home/jesseh/Desktop/open_source.png
Terminal=false
Type=Application
Categories=Utility;Application;

[stats.desktop script](https://github.com/jesse-hdz/itc-136/blob/master/stats.desktop)

4. _Type:_
Esc : wq (to save script)

5. Save an image from Ubuntu via Firefox to your desktop
Go back to above script and update the image file to the name you named your photo
Right click on properties on the terminal icon and check the box at the end.

6. _In Terminal:_
* chmod +x stats.desktop

7. Go to your github and clone your git repository and paste it

8. _In Terminal:_
*cd itc-136
*sudo cp stats.sh /usr/local/bin/stats
*sudo chmod +x /usr/local/bin/stats (run this if above command does not work)

9. Add stats.desktop file and Desktop Icon from Ubuntu desktop to your GitHub 





