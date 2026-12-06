# Python-Machine-Learning-Program

# What it is:
This repository contains some of the code and history regarding my machine learning algorithm that relies solely on built in python libraries and required me to make algorithms to calculate weights, manipulate values, and develop a means of predicting the next word. It is a culmination of three years worth of trial, error, and learning. And this was made to understand the fundamentals of how machines learn and predict.

# Why Make The Project?
The idea started back in the 9th grade when I wanted to create an AI like J.A.R.V.I.S from iron man. I was incredibly intrigued by the way J.A.R.V.I.S acted and the abilities he possesed throughout the movie. At the same time, AI models such as ChatGPT and Gemini were making their mark in the tech industry, inspiring me to discover how the models worked and the technological magic that powered them. These two factors plus the fact that I had activley been programming in python, lead me to begin the project. 

# Beginning Journey & References
Previously I had worked on one "AI" but its capabilities were incredibly shallow with it only being able to respond to specific hard-coded requests. For example:
if input == "hello": 
      print("hello!") 
I then began to learn about file handling and I experimented with a tiny model I made; it simply detected whether a file existed or not, creating one if it didn't exist. After watching a couple of 3Blue1Brown and IBM videos to get some of the basics, I attempted to create the algorithm myself.

# Current Model
The model that I currently have is meant to take in any form of text based user input, follow trained patterns, and output a response to the user. At first I began to write the core code, trying to get the main logic in there such as the tokenizer, neuron creator, weight adjuster, and basic predictor. 

When I first asked it for an answer it was incredibly repetitive and messy. It got to a point when you would have thousands of the exact same word being spewed out by the model. To fix this, I temporarily added a feature that stops the generated word count at 1000. It functioned as a temporary barrier. To combat this I tried making it so that the last value in training data would end with a "_final_word" so that the model would know when to stop. I never got the chance to try it though because as I was searching through the weights in each word file, I discovered that it was my tokenizer that was making words repeat; for example if you had the word "aren't", the tokenizer would split it as ["aren't", "are", "n't", "'", "'t"], meaning that the files would receive the same word iteration multiple times. This lead me to go back and refine my tokenizer, developing an algorithm that could separate the words into its organized tokenized version so "aren't" became ["are", "n't"]. 

Now that I had a reliable tokenizer, I could focus on other aspects of my algorithm such as the weight adjuster and the predictor. There were initialy two main problems. One, The math I had for the weight adjuster changed every value following the algorithm: 
[diff = floater - next value of word | for all weights in the file: if diff... ] This algorithm always changed the weights of values that may have not even been as close. Two, the predictor changed the values of the weights even when it was meant to simply generate. To fix this issue I created my algorithm in a way where there were boolean values that were meant to turn one system on or off, so if training was off then it automaticaly goes to generation, if training is off it will not generate new text. This fixed that issue.

The algorithm seemed to work at some capacity, but I needed more organization, turning a 4 file system into a one file program. I grouped the main functions into three classes; word_formatters, ml_processor_ ml_model. The word formatters are all the small programs that I needed to use frequently to modify lists, strings, and extract tokens and their values. The ml_processor brought together the tokenizer, the training weight adjuster, and the main function that connected all the parts together. The ml_model was more of the user's end, where they had a trainer, auto trainer, and word generator. Formatting the document in this way allowed for more organization within the system and the file, and it made it easier to check where an issue occurred since that method could be accessed right in the file.

# Implementing JSON
The newest model that I have made shifts from the use of txt files for storing weights, to instead one big JSON file. The main reason why I did this was because I mainly wanted to get rid of having 10,000 separate word files, and the program having to open and close every file after reading it. JSON was my way to access items within the file easily through dictionaries and keep all the values and the values within those values in a singular file. The main problem when it came to switching from .txt to JSON was switching all the file reads and opens to the JSON ones. When I did get it to work properly, I trained it on one singular Wikipedia file, leading to an incredible moment where I discovered hardware limits. During the training I noticed that the values were being printed extremely slowly, thus I opened task manager and saw that I was using 93% of my 12Gigs of Ram, and it was only climbing. Before I could shut it down it reached 100% and the computer froze. My dad then came and with his experience he got the PC to work. I made the mistake of starting off with a too large dataset. I later used a much smaller data set of just 5 words, when it ran I opened the JSON and found the problem, the program was splitting each word into letters while also keeping the main word as well, significantly increasing the amount of space it should've taken, and due to the massive increase with the small dataset, I can assume that the larger dataset was being split into many more tokens then it should've thus taking the RAM to its limits. *Note: The txt model updated as it went through each word while this model updates at the end*

I figured out why me data sets were being split into smaller and smaller parts. It was Because I was running the training function in a way where it could read data from a txt file and not like a json one. So a txt file, when I read it using .read() and split it with the algorithms, the info is split into data in the form of ["word","wieght"], this meant that odd indexes were weights and that even indexes were words, fairly simple. Now with the json what happens is that it reads a dictionary, and the dictionary, when split is split into the form of ["word | weight", "word2 | wight"], and this "|" that shows up was just what i put to seperate the terms. But now I understnad how the new model is splitting the words, and how I now need to adjust the program to split it correctly :D.

I tried making a string editor segment that will turn the json.loads() version into the version that the txt files had. I will need to put this segement after the specific word is read i.e "hola" has been read and it's data is ["my | [1.232]","name | [2.12415]"]. So far on a test version it works but i still need to implement it within the actual pathconnector() to ensure that it does the right job at the right place. Essentialy I have to translate the string into a version that the algorithm can process, but at the same time I need to ensure that when the algortihm wants to re-write the data into the json file, it must do so in the format that was there before the text was changed. 

The string editor worked! It successfully stopped the token duplication. Also I made it so that the training reseter was adjusted for a single JSON file and so that {}{ was removed to allow for the file to open correctly at all times. {}{ was removed by a tiny program at the end of each training. But now only one word appears for every key. I think it is because I was either formatting the lists in a way where only one word is left or it might only append one word or overwrite the one word. We Will See! The test code for the reformatter for json is here:
```
data = ogdata["that"] (It's connected to a json file)
data = str(data).replace("|","").replace("[","|").replace("]","|").replace(",","").replace("'","").split("|")
newdata = []
for piece in data:
if len(piece) >= 1:
    newdata.append(piece) #potential fix to the issue of excessive text duplication
data = newdata
print(data)
```
^ I just found out I could do this :D pretty cool! ^

Finally figured out why the values were being split after the above. It turns out I was supposed to append each word instead of the entire string (what I did for txt files). One line of code stopped duplication :), but the above helped narrow it down as without it the JSON would not be split properly. Now I just need to remove word duplicates and it should be good to go! We will see :D

Took out two birds with one stone, both the slowness of the training and text generation and the duplicates. I decided to use dictionaries in dictionaries. So instead of having strings be in a list in a key in the JSON file each key now has its own set of keys and those keys lead to a value. It speeds up the process because now I have to need to split values and manipulate strings, all i need to do is go to the key and get the value, or find the key using the value. A breakthrough in this project is what this is. Before a wikipedia page took 2 minutes and slowed down over time cause it had to close and open files over and over again. Now, 7 wikipedia pages worth of content in 6 seconds. There are still problems though, such as converting some upper methods into the new reading style, and getting it to generate text without repeating it infinitly. I hope to update!

So for text generation I used a temporary manual 1000 word limit, I am to add a _finalpart segment once more to figure where I should stop generating text. Also all methods in the class connect perfectly with the new JSON dict model, time is much faster in terms of training, 10 articles worth of text in 209 seconds! That is an actual value that was given. Cleaned up a lot of code that was not neccessary such as the string formatters (don't need them anymore). Also figured out that I could add a temperature element in the text predictor, using randomnum() and the maximum number a randomnum() could be the temperature was too low so too robotic and repetitive 0-3 and too random 5-10, so 4 is now my goto. Right now I am figuring out the actual math that will meaningfully and accurately predict words rather than just giving each word a random floater value. I also added a way to ensure that repition is slightly more random beyond the temperature, by using a counter to see in the last 15 indexes whether a word has appeared a certain number of times, this gives the model more variety and helps remove some duplication hurdles. Also saved time in training by using pyperclip instead of copy and pasting into the terminal as it is both more accurate, safer, faster, and less prone to error. Though the underlying web scraping is still done by pyautogui, the copy and pasting is done by pyperclip. All processing is still done with zero external libraries though only training is not. I hope to update with a much better predictor! 

# Why Are There No Git Commits For The Python Files Before Today?

I recently found out about Git and its applications, I was afraid that the code I would write would somehow be stolen even though it was on private repo. Furthermore I was unaware that you could use git on a personal PC and then upload to the GitHub repo. These silly reasons are why there are no commits for the python files before the date. The moment I learned about git on computer's is the moment I started using it. 


# Image & Sound Data Handling

As of now I have yet to handle image and sound data. I have some experience with Java Image handling from the CompSci project & I have attempted to use an image RGB value retriever (imported library) in python. but I would need to adjust the entire model to make it handle those values. I will attempt those values after creating an accurate text generation algorithm.
But I do have some ideas on how to handle image RGB values and predict the next ones. First I'll need to ensure the image inputs have a limited size to create at least a one sized image generator. Secondly, I think it's possible to have the pixel values be predicted by the word algorithm but will obviously need to test and verify that.

# Name Of The Program

I should've done it earlier but now I have come up with a name that suits my ml model the best as I see it. I decided to name it NIGEL, which stands for Not Intelligent Great Experiential Learner. This name I think iterates what the model really is, and I found it to be one of those names that both sounds good and is fluid to say. That's why that is it's official name as of now :D

# The program files include; 

Old Model:
  - main.py
  - neural_connector.py
  - front_inputter_section.py 
  - 3 unfinished programs; visual data scraper, reinforcement trainer, testing.py (to test small segments of code)
    
Newer Model:
  - ml_model v1.5
    
JSON Integrated Model:
  - ml_model v1.7 
  
The explanations for each can be found below:
