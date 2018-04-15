# Introduction

ELVIS Database is a website developed by Distributed Digital Music Archives and Libraries Lab [DDMAL](http://ddmal.music.mcgill.ca/) to search for symbolic music. 

As a Django application, the website contains thousands of media files (symbolic music data, such as [MEI](http://music-encoding.org/), [MIDI](https://en.wikipedia.org/wiki/MIDI), [MusicXML](https://www.musicxml.com/) and [Kern](https://musiccog.ohio-state.edu/Humdrum/representations/kern.html)), which are linked with the corresponding piece and/or movement. Additionally, each piece/movement has a series of metadata, such as composer, date of composition, genres, collection, place of origin, etc.  

ELVIS Database has a series of key functions, such as:
* Registration
* Login/logout
* Search (General search with the name of composer/piece/movement, or advanced search)
* Download and upload symbolic music
* Personalised cart for downloading symbolic music in batch
* ...

To understand how ELVIS Database implemented these functions and modified them can be overwhelming, especially for someone who is relatively new to the Web development. Therefore, this page is written as a detailed tutorial to understand ELVIS Database's infrastructure for future maintenance and development. 

# Tutorial
This tutorial contains two parts: The first part introduces the basic mechanism of a website, and a simple [blog website](http://132.206.14.123:8000/) will be introduced as an example, where each component and the interaction among the components will be explained in detail. After understanding the basics, the second part will introduce ELVIS Database as a whole, and explain how the advanced functions (e.g., serving a huge number of media files, search and personalized cart, etc) work.

## Part I: Basics
Since Part I will use the blog website as the example, the complete documentation of understanding the blog website as the basics of ELVIS Database is [here](https://github.com/juyaolongpaul/blog_website_to_understand_Django/wiki).

## Part II: Advanced


