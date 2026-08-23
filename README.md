# Python-Machine-Learning_Program

# What it is:
This repository contains some of the code and history regarding my machine learning algorithm that relies solely on built in python libraries and required me to make algorithms to calculate weights, control values, and develop a means of predicting the next word. It is a culmination of three years worth of trial, error, and learning. And this was made to understand the fundamentals of how machines learn and predict.

# Why Make The Project?
The idea started back in the 9th grade when I wanted to create an AI like J.A.R.V.I.S from iron man. I was incredibly intrigued by the way J.A.R.V.I.S acted and the abilities he possesed throughout the movie. At the same time, AI models such as ChatGPT and Gemini were making their mark in the tech industry, inspiring me to discover how the models worked and the technological magic that powered them. These two factors plus the fact that I had activley been programming in python, lead me to begin the project. 

# Beginning Journey & References
Previously I had worked on one "AI" but its capabilities were incredibly shallow with it only being able to respond to specific hard-coded requests. I then began to learn about file handling and I experimented with a tiny model I made; it simply detected whether a file existed or not, creating one if it didn't exist. After watching a couple of 3Blue1Brown and IBM videos to get some of the basics, I attempted to create the algorithm myself.

# Current Model
The model that I currently have is meant to take in any form of text based user input, follow trained patterns, and output a response to the user. At first I began to write the core code, trying to get the main logic in there such as the tokenizer, neuron creator, weight adjuster, and basic predictor. 

When I first asked it for an answer it was incredibly repetitive and messy. It got to a point when you would have thousands of the exact same word being spewed out by the model. To fix this, I temporarily added a feature that stops the generated word count at 1000. It functioned as a temporary barrier. To combat this I tried making it so that the last value in training data would end with a "_final_word" so that the model would know when to stop. I never got the chance to try it though because as I was searching through the weights in each word file, I discovered that it was my tokenizer that was making words repeat; for example if you had the word "aren't", the tokenizer would split it as ["aren't", "are", "n't", "'", "'t"], meaning that the files would receive the same word iteration multiple times. This lead me to go back and refine my tokenizer, developing an algorithm that could separate the words into its organized tokenized version so "aren't" became ["are", "n't"]. 

Now that I had a reliable tokenizer, I could focus on other aspects of my algorithm such as the weight adjuster and the predictor. There were initialy two main problems. One, The math I had for the weight adjuster changed every value following the algorithm: 
[diff = floater - next value of word | for all weights in the file: if diff... ] This algorithm always changed the weights of values that may have not even been as close. Two, the predictor changed the values of the weights even when it was meant to simply generate. To fix this issue I created my algorithm in a way where there were boolean values that were meant to turn one system on or off, so if training was off then it automaticaly goes to generation, if training is off it will not generate new text. This fixed that issue.


The algorithm seemed to work at some capacity, but i needed more organization, turning a 4 file system into a one file multi class program.

# Implementing JSON
The newest model that I have made shifts from the use of txt files for storing weights, to instead one big JSON file.

# The program files include; 
- main.py
- neural_connector.py
- front_inputter_section.py 
- 3 unfinished programs; visual data scraper, reinforcement trainer, testing.py (to test small segments of code) 
  
The explanations for each can be found below:
