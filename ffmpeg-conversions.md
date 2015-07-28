# First things first...

Be sure to install FFmpeg. The 32-bit Windows binaries are included in the folder. It's recommended to unzip it to a folder named "`ffmpeg`" on your `C:\` drive and add the relevant values to your `PATH`. If you've unzipped the files to a folder named "`ffmpeg`", the `PATH` should be edited to include `;c:\ffmpeg\bin` at the end. Otherwise, you can copy the .exe to the folder where you are running the batch file from, but certain feathers (like subtitle burning) may not work correctly.

# Video resizing

## Cropping: Widescreen 16:9 to 4:3 aspect ratio

***Usage Notes***:

1. Check the input file format. These batch files are named according to what the batch file will convert.
2. Make sure that you have a directory to store the output. The batch files default to looking for a folder called `"PAL_DVD_Format"`.
3. Logos should be saved in the same directory as the *source* videos.
4. Batch files and file names with spaces do not like each other. Replace spaces in file names with underscores (`_`) or some other character.
5. The simplest approach to adding a logo is to create a transparent full-screen PNG with the required elements in the required positions. This is easily done by editing [the "dvd_full_page_logo_copyright.svg" file](https://github.com/mrdwab/kpec/blob/master/ffmpeg/dvd_full_page_logo_copyright.svg). The image dimensions should be 720x576. Otherwise, you would need to calculate the position in which you want to place the logo.

***Common conversions***

* [Crop 1280x720 16:9 to 720x576 4:3 aspect ratio, convert to PAL DVD, and add the KPEC logo in the top right corner](https://github.com/mrdwab/kpec/blob/master/ffmpeg/1280x720_to_720x576_cropped_LR_logo_avi_to_pal_dvd.bat)
* [Crop 1920x1080 16:9 to 720x576 4:3 aspect ratio, and convert to PAL DVD](https://github.com/mrdwab/kpec/blob/master/ffmpeg/1920x1080_to_720x576_cropped_LR_mov_to_pal_dvd.bat)

(The above two files are almost identical with the exceptions being the input *format* and the lack of a logo in the second batch file.)

* [Crop 1920x1080 16:9 to 720x576 4:3 aspect ratio, convert to PAL DVD, add the KPEC logo to the top left corner, and add a text copyright along the right of the video frame](https://github.com/mrdwab/kpec/blob/master/ffmpeg/1920x1080_to_720x576_cropped_LR_logo_mov_to_pal_dvd.bat)

## Resizing and subtitle burning

***Usage Notes***:

1. Place the `.ass` files and your input video files in the same directory.
2. The `.ass` file should have the same name as the video file with `_outline` appended to it.
3. Neither the video file name nor the subtitle file name should have spaces or quotes in them.
4. Create a folder named `PAL_DVD_Format` in your input directory. Converted files would automatically be moved there.

* [Crop 16:9 input to 720x576 4:3 aspect ratio, convert to PAL DVD, add the KPEC logo to the top left corner, add a text copyright along the right of the video frame, and burn `.ass` subtitles into the video](https://github.com/mrdwab/kpec/blob/master/ffmpeg/1920x1080_to_720x576_cropped_LR_logo_sub_mp4_to_pal_dvd.bat).

## Subtitle burning

This script *only* adds the subtitles to videos that have already been converted to 720x576--it does not resize the video.

***Usage Notes***:

1. Place the `.ass` files and your input video files in the same directory.
2. The `.ass` file should have the same name as the video file with `_outline` appended to it.
3. The input video file is expected to be 720x576.
3. Neither the video file name nor the subtitle file name should have spaces in them.
4. The output will have the same name as the input with `_720p` appended to it.

## Combine image with audio

`ffmpeg -loop 1 -y -i pic.jpg -i sound.amr -shortest video.mp4`