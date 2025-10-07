This directory contains the solution for task 1.
The task required us to build a model capable of identifying mouse behaviours based on video clips.
The referred dataset was CalMS21
However the trainnig dataset contained 70 videos which resulted in more than 20 GB data.
Hence the authors of that dataset provided us with json files for each video where each json file contained the location of seven keypoints of mouse at different time frames.And for each frame a label is provided.
Hence instead of now looking at this as a video problem, this can be looked as a time series problem since now each frame was reduced to a size of 2,2,7 dimensions.
This task can be approached through various ways. The way I approched was instead of taking each frame indiviually for classification.I grouped the frames into a group of 15 and took the label of the middle one as the lavbel for that short video clip. I did this so that we can also take into account the fact that there is temporal dependencies also.
After that I through these clips I did a self supervised learning training of my Encoder so that it can learn the temporal dependencies also.
For SSL, I took a pretext task - 
Randomly a clip was chosen and the frames of that clip was either shuffled or not and the model has to predict whether the order of the frames is connect or not.
One the encoder was trained, a classification head was introduced on the top for classification.