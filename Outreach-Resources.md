Below are some collected resources that may prove useful for outreach/SciComm activities etc in the future.

1. Information regarding student masterclasses, CPD training and resources for SciComm activities from the National Space Academy:  [National Space Academy](http://nationalspaceacademy.org/programmes-for-teachers/masterclasses-for-students)

2. IOP resources that are helpful for outreach activities with primary schools: [PIPS](http://www.iop.org/activity/outreach/resources/pips/).  Targeting to the right level can be difficult, this will help with that.

3. Ever Just wanted to make a Comet? [Make a Comet instructions](https://www.noao.edu/education/crecipe.html)
It is good to check up tutorials on youtube as well if time to practice is limited.

4. A great source for planetarium materials is [ESO](http://www.eso.org/public/unitedkingdom/announcements/ann14051/), with full dome images and movies up to 8K in quality.  A little site navigation will get you to free to use material (with others simply needing credits adding).  Be aware, the videos are usually only downloadable in folders of PNGs, at times with rather larger filesizes so you may want to use an external drive.  To combine into a video I'd recommend ffmpeg (Linux and Mac) which can be run with the following example command to produce a good quality video: 

ffmpeg -r 25 -s 2048x2048 -i JCMW-v3%05d.jpg -vcodec libx264 -crf 15 -pix_fmt yuv420p JCMW.mp4

Any queries about the above you can ask me (Connor).  Note: when using full dome videos Quicktime is very good as it allows fisheye setting.

5. New resource for planetarium shows which is apparently free and provided by ESO: https://www.eso.org/public/announcements/ann17019/?lang  &  http://www.data2dome.org/ .  Could prove useful when the current show becomes stale.



