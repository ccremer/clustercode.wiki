# Welcome to the clustercode wiki!

In this wiki we are going through the different options and how they affect the video encoding process.

# Overview

Let's look at the graphic below. It shows two nodes and how they are working together on automatically pickup new tasks and make sure that they are the only ones processing it.

![nodes](https://user-images.githubusercontent.com/12159026/29485172-d06e2cae-84cd-11e7-9537-6e00bf117df4.png)

## The procedure in detail

1. Start up the node and connect to a cluster. If the node is the first in the cluster, it will become master. Though that doesn't affect media selection or encoding.
0. Scan the `input storage`. In this directory are the media sources located in a special pattern. More on that later.
0. One of:  
    a) Select a media file. If the media is already processed, it won't be picked again.  
    b) Wait a few minutes in case no media has been found and go back to step `2`.
0. Check if any constraints would prevent this media selection.
0. Select a profile that matches the media. A profile contains the information on how to encode the media file. Basically they are `ffmpeg` options.
0. Ask the cluster if the selected media is already being converted. It it is, go back to step `3a)`
0. Encode the selected media using `ffmpeg` in a temporary folder.
0. Perform a cleanup according to the selected cleanup strategy. Move the file to the output storage.
0. Go back to step `2`.

The state machine of a node should help understanding it.

![statemachine](https://user-images.githubusercontent.com/12159026/29485652-b9b9cef2-84d5-11e7-9702-69f3e9576eeb.png)
