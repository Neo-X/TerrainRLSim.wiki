# Intro

We can evaluate policies to examine the progress of the learning algorithms.

## Method

1. to evaluate them automatically, use scripts/poli_eval/poli_val.py  
1. ​you will have to point it to the directory containing the intermediate files using poli_files_dir  
1. and you'll have to provide it with an arg file that specifies the argumenets  
1. ​the default is args/opt_int_poli_eval.txt  
1. but you should probably use a separate one for the hopper  
1. ​you'll also specify the output file in the arg file  
1. the output of the script will be a text file where each line contains the distance traveled for each individual expisode for a given policy  
1. ​the default uses 100 episodes, so there should be 100 numbers per line  
1. ​to generate the plots  
1. ​use scripts/poli_eval/plot_eval.m  
1. ​you just have to add the path to the eval output  
1. ​and it should generate the training curve automatically  
