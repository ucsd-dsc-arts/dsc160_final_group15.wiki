# GRP15 wiki!

We wanted to add a wiki to our project since not everybody (outside our class) knows exactly what all these packages and libraries do, and we thought it would be nice to give more info about how and why we did this project + share a bit about what we learned in this class. This project consists of taking thousands of images from the internet which have been organized by attributes of those paintings (in our case the attribute was the artist) to train a model which would "inject" the style of one artist to another' painting. 

In order to download these images, we use a software library called [Beautiful Soup](https://www.crummy.com/software/BeautifulSoup/bs4/doc/). Different people in our group use different package managers and virtual environments to run their code. The best solution for our team was using Datahub and the University's computer's to download and run the Python NB. In this scenario, we [VPN](https://blink.ucsd.edu/technology/network/connections/off-campus/VPN/) into the computer and run our scrapping library and additional code using a more powerful computer than what we own. This is fairly common, other package managers include Anaconda and virtual environments are also found within python natively. Virtual environments are just a way to denominate an instance of a 'collection of packages', these collection of packages are called virtual environments (I think?). 

This is rather important because the libraries are updated routinely, thus, one needs to routinely update and modify their own code, and be conscious of the versions and dependencies of each release. 

[What makes ML special?](https://www.quora.com/Why-is-machine-learning-so-popular#:~:text=They%20are%20features%20that%20resemble,the%20people%20commenting%20on%20it.)

In case you are not so familiar with the 'inner workings' on ML/DS/AI (or whatever two letters you want to use) it boils down to learning models (developed by psychologists/cog.sci ppl), combined with data manipulation, statistics, and computer science. In essence, these models attempt to simulate the way humans think and provide us with predictions from sets of data too large for us to understand/parse. 

In our specific case, the model was asked to learn from a bunch of Picasso paintings, what makes Picasso, well, Picasso. The model looks at patterns of pixel data across the body of work to identify key techniques and palettes. We can then combine our Picasso techniques with other images, to create a morphed image. 

Ok, can you elaborate? 

In the TF model there is a generator that is responsible for generating outputs, and a discriminator that tries to determine which paintings are "real", and which ones were self-generated.
The distribution of pixel data over a matrix is nothing more than a statistical function. Our desired result has some distribution of red, green, and blue pixels, what we want is for the computer to analyze each image and apply filters to those images based on the distribution of an artist's works. The interesting bit about this particular model is that it performs 'unsupervised learning' from labeled data. This means that the generator applies better and better filters to our image until the discriminator is fooled. 

[This](https://en.wikipedia.org/wiki/Cross_entropy) is the measure that the researchers from the [original project](https://towardsdatascience.com/gangogh-creating-art-with-gans-8d087d8f74a1) used to create their stylized paintings. [Cross-entropy](https://machinelearningmastery.com/cross-entropy-for-machine-learning/) is a commonly used measure in this problem. It basically calculates the similarity between the generator output and the image from the desired painter and attempts to reduce the difference as much as possible. 

https://arxiv.org/abs/1704.00028


Link to video (some incongruencies due to COVID situation = miscommunication)

More...
