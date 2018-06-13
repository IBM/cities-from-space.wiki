# Short Name

Cities From Space

# Short Description

Use Watson Visual Recognition to identify images of world cities taken from the International Space Station.

# Offering Type

Cognitive

# Introduction

The International Space Station [Windows on Earth](https://www.windowsonearth.org/) project has created images taken by astronauts, including various world cities at night. We will create a custom classifier using IBM Watson Visual Recognition that will identify several cities based on their images at night.

# Author

By Scott D'Angelo

# Code

* https://github.com/IBM/cities-from-space

# Demo

* N/A

# Video

* https://youtu.be/TYF1velPMYQ

# Overview

The International Space Station (ISS), launched in 1998, [serves as a microgravity and space environment research laboratory in which crew members conduct experiments in biology, human biology, physics, astronomy, meteorology, and other fields.](https://en.wikipedia.org/wiki/International_Space_Station). These experiments have produced copious amounts of data ane experimental results, many of which are available to the public. [Windows on Earth](https://www.windowsonearth.org/) showcases images taken from the ISS, and are some of the most popular. We will use images of cities at night in this Code Pattern to build a Visual Recognition custom classifier using IBM Watson [Visual Recognition](https://www.ibm.com/watson/developercloud/visual-recognition.html). There are thousands of images created by the ISS, and using AI we can help to categorize and organize these images.

When the reader has completed this Code Pattern, they will understand how to:

* Utilize images from the International Space Station to train a Visual Recognition custom classifier.
* Create a Node.js server that can utilize the Watson Visual Recognition service for classifying images.
* Have a server initialize a Visual Recognition custom classifier at startup.
* Demonstrate how to classify images of cities from space using Watson Visual Recognition.

# Flow

![](https://github.com/IBM/cities-from-space/blob/master/doc/source/images/architecture.png)

1. User interacts with the web UI and chooses an image of a city at night, as viewed from space.
2. The image is passed to the server application running in the cloud.
3. The server sends the image to Watson Visual Recognition Service for analysis.
4. Visual Recognition service classifies the image and returns the information to the server, indicating the confidence level that the image is of a particular city.

## Included components

* [Watson Visual Recognition](https://www.ibm.com/watson/developercloud/visual-recognition.html): Visual Recognition understands the contents of images - tag images, find human faces, approximate age and gender, and find similar images in a collection.

## Featured Technologies

* [Node.js](https://nodejs.org/): An asynchronous event driven JavaScript runtime, designed to build scalable applications.

# Blog

## Blog Title

Classify Images of Cities From Space

## Blog Author

Scott D'Angelo

## Blog Content

If you've ever seen the icon first edition cover of the Whole Earth Catalog, you've seen the very first image of the Earth from space. From that time onward, images of our planet taken from space have captivated the imaginations of the Earth's citizens. Since it's launch in 1998, the International Space Station has been sending pictures back to earth. Captured during it's continuous orbit of our planet, these images provide information, inspiration, and striking beauty.
The website [WindowsOnEarth](https://www.windowsonearth.org/) allows us to "See the Earth through the Astronauts' Lens". There are striking collections such as "Art Gallery", "Sunrise and Sunset", and "Cities at Night". How are these images categorized? Hardworking people identify the numerous images that are taken and tag them with labels, moving them to the appropriate collection. Surely there is a better way...
This Code Pattern uses IBM Watson Visual Recognition to demonstrate how we can create a custome classifier for various cities using the available images from Cities at Night. With around 40 images per city, we can train the machine learning model to identify the pattern of it's lights. When we present a new image to the Visual Recognition service, we get a confidence score reflecting the classification of that city. Anyone can implement this pattern, modify it with new classifications, and help organize the data available frIf you've ever seen the icon first edition cover of the Whole Earth Catalog, you've seen the very first image of the Earth from space. From that time onward, images of our planet taken from space have captivated the imaginations of the Earth's citizens. Since it's launch in 1998, the International Space Station has been sending pictures back to earth. Captured during it's continuous orbit of our planet, these images provide information, inspiration, and striking beauty.
The website [WindowsOnEarth](https://www.windowsonearth.org/) allows us to "See the Earth through the Astronauts' Lens". There are striking collections such as "Art Gallery", "Sunrise and Sunset", and "Cities at Night". How are these images categorized? Hardworking people identify the numerous images that are taken and tag them with labels, moving them to the appropriate collection. Surely there is a better way...
This Code Pattern uses IBM Watson Visual Recognition to demonstrate how we can create a custome classifier for various cities using the available images from Cities at Night. With around 40 images per city, we can train the machine learning model to identify the pattern of it's lights. When we present a new image to the Visual Recognition service, we get a confidence score reflecting the classification of that city. Anyone can implement this pattern, modify it with new classifications, and help organize the data available from the ISS. And you can't help but be amazed at these pictures along the way.

# Links

* **Artificial Intelligence Code Patterns**: Enjoyed this Code Pattern? Check out our other [AI Code Patterns](https://developer.ibm.com/code/technologies/artificial-intelligence/).
* **AI and Data Code Pattern Playlist**: Bookmark our [playlist](https://www.youtube.com/playlist?list=PLzUbsvIyrNfknNewObx5N7uGZ5FKH0Fde) with all of our Code Pattern videos
* **With Watson**: Want to take your Watson app to the next level? Looking to utilize Watson Brand assets? [Join the With Watson program](https://www.ibm.com/watson/with-watson/) to leverage exclusive brand, marketing, and tech resources to amplify and accelerate your Watson embedded commercial solution.
