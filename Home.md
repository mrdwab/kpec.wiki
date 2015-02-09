# ffmpeg-related

## Widescreen 16:9 to 4:3 aspect ratio

***Usage Notes***:

1. Check the input file format. These batch files are named according to what the batch file will convert.
2. Make sure that you have a directory to store the output. The batch files default to looking for a folder called `"PAL_DVD_Format"`.
3. Logos should be saved in the same directory as the *source* videos.
4. Batch files and file names with spaces do not like each other. Replace spaces in file names with underscores (`_`) or some other character.

***Common conversions***

* [Crop 1280x720 to 720x576 4:3 aspect ratio, convert to PAL DVD, and add the KPEC logo](https://github.com/mrdwab/kpec/blob/master/ffmpeg/1280x720_to_720x576_cropped_LR_logo_avi_to_pal_dvd.bat)
* [Crop 1920x1080 to 720x576 4:3 aspect ratio, and convert to PAL DVD](https://github.com/mrdwab/kpec/blob/master/ffmpeg/1920x1080_to_720x576_cropped_LR_mov_to_pal_dvd.bat)

(The above two files are almost identical with the exceptions being the input *format* and the lack of a logo in the second batch file.)

# pdftk-related

## Password protection and usage restrictions

The [pdftk folder](https://github.com/mrdwab/kpec/tree/master/pdftk) contains all the files required to create encrypted PDFs. Download all the files to a local folder and open up the batch file in your text editor.

***Usage Notes***:

1. Add your own password. It's presently set to "`somecrazypassword`".
2. Use the "back.svg" file to create the "back.pdf"--Inkscape is a good tool to use to edit the SVG.
3. Convert PDFs by dragging them onto the batch file. 
4. The new encrypted files will have the original file name with "`_new`" added to it.
