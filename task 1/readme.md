This is the code for task 1.
The code follows the following paper and it's github implementation -
https://arxiv.org/abs/2303.07345

The idea is inspired from free classifier guidance
During training whenever an NSFW prompt is given, the noise is shifted away from the prompt 
by adding uncondtional noise -
The target noise would be - unconditional noise - N*(conditional noise - unconditional noise)
No particular dataset is used. The images for training are created on the spot
