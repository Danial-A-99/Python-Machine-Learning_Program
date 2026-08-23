# Python-Machine-Learning_Program

# What it is:
This repository contains the machine learning code created by me over the course of 3 years, it took a lot of trial and error to get to this.

# Why Make The Project?
The idea started back in the 9th grade when I wanted to create an AI like J.A.R.V.I.S from iron man. I was incredibly intrigued by the way J.A.R.V.I.S acted and his abilities throughout the movie. At the same time, AI models such as ChatGPT and Gemini were making their mark in the tech industry, inspiring me to discover how the models worked and the technological magic that powered them. These two factors plus the fact that I had activley been programming in python, lead me to begin the project. 
# Beginning Journey & References
Previously I had worked on one AI but its capabilities were incredibly shallow with it only being able to respond to specific hard-coded requests. I then began to learn about file handling and I experimented with a tiny model I made; it simply detected whether a file existed or not, creating one if it didn't exist. After watching a couple of 3Blue1Brown videos to get some of the basics, I attempted to create the algorithm myself.

# Current Model
The model that I currently have was meant to take in any form of user input, follow trained patterns, and output a response to the user, just like any other AI model out there. At first I began to write the core code, trying to get the main logic in there. When I first asked it for an answer it was incredibly repetitive and messy. It got to a point when you would have thousands of the exact same word being spewed out by the model. To fix this, I temporarily added a feature that stops the generated word count at 1000. It worked but I felt defeated. To combat this I tried making it so that the last value in training data would end with a _final_word so that the model would know when to stop. I never got the chance to try it though because as I was searching through the weights in each word file, I discovered that it was my tokenizer that was making words repeat; for example if you had the word "aren't", the tokenizer would split it as ["aren't", "are", "n't", "'", "'t"], meaning that the files would receive the same word iteration multiple times. I felt dominant over my model after fixing this discovery and felt like I had control again.

# Implementing JSON
The newest model that I have made shifts from the use of txt files for storing weights, to instead one big JSON file.

# The program files include; 
- main.py
- neural_connector.py
- front_inputter_section.py 
- 3 unfinished programs; visual data scraper, reinforcement trainer, testing.py (to test small segments of code) 
  
The explanations for each can be found below:
