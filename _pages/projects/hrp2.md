---
title: HRP-2 Musical Accompanist Robot (2009-2010)
permalink: /projects/hrp2/
redirect_from:
- /hrp2.html
---

![](/photos/hrp2-flute.png)  

Ever wished you had a musical partner to play with at any time? In my first project at Kyoto University, I used the HRP-2 humanoid robot along with [Prima, the Yamaha Vocaloid](http://www.youtube.com/watch?feature=player_embedded&v=c3u8mTMV0lI) operatic voice, to develop a singing, theremin-playing musical accompanist robot. The robot looked at my flute to detect visual gestures, and listened to my notes to synchronize the timing of its theremin-playing. It is very satisfying when a robot synchronizes with you!

I developed the accompanist in Python using Houghline detection, RANSAC, note onset detectors, and TCP/IP and NTP concepts. Base theremin mechanisms were provided by Takeshi Mizumoto. The paper won the NTF Top Paper in Entertainment Robotics and Systems at IROS 2010.

Here is a video of the [HRP-2 musical accompanist](http://www.youtube.com/watch?feature=player_embedded&v=tFXGMt3ETLY). Many more music robot videos can be viewed [here](/musicrobots/Kyoto_University_Music_Robots/Welcome.html).

## HRP-2 Expressive Robot (2010)

![](/photos/signal-expression.png)  

Making a robot truly expressive is a major challenge. How does one make a robot seem less - well, robotic? In this video called [Programming by Playing](http://www.youtube.com/watch?feature=player_embedded&v=ucMfc5VaE9M), I programmed the robot to play with expression (vibrato, tempo, changes in pitch and power) using the curves extracted from a human flute performance. Here is the [original performance](http://www.youtube.com/watch?feature=player_embedded&v=HxyTk5DeA4s) for comparison. Does they sound different? Here is my [poster](/media/progbyplayingposter.pptx).

What exactly is expression? According to musicologist Patrik Juslin, expression can be broken down into 5 components he calls GERMS: Generative Rules, Emotion, Randomness, Motion Principles and Spontaneity. So far, I don't know of any robot project that incorporates all of these principles.

Thanks to the music robot project, I've become passionate about discovering how this elusive concept of expression works, starting with the component of [Emotion](/nao.html).
