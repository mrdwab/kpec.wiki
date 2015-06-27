    ffmpeg -i JoyfulReadingIntroWide.mp4 -aspect 4:3 -filter_complex "scale=720x404,pad=720:576:0:86:black" JoyfulReadingIntroNewSquare.mp4
    ffmpeg -loop 1 -y -i "Kaka and the Mouse.jpg" -i "Kaka and the Mouse.mp3" -shortest Kaka_and_the_Mouse.mp4
    ffmpeg -loop 1 -y -i "The Foolish Crow.jpg" -i "The Foolish Crow.mp3" -shortest The_Foolish_Crow.mp4
    ffmpeg -loop 1 -y -i "The Lion and the Mouse.jpg" -i "The Lion and the Mouse.mp3" -shortest The_Lion_and_the_Mouse.mp4

--------------

    -vcodec mpeg4 -b:v 600k -aspect 16:9 -acodec ac3 -b:a 160k