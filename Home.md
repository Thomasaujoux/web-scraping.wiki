# Table of Contents 

1. [What Is Food Scraping?](#Topic-Title)
2. [What Is Food Scraping For?](#Topic-Title)
3. [How To Use Food Scraping?](#Topic-Title)

# What Is Food Scraping?

The subject is the automation and enrichment with web-crawling and web-scraping tools of a database that is maintained and fed by hand by a team of 7 people. This is the first time INRAE has used these algorithms.

WARNING: Web scraping is illegal and what was done in this project must not be reproduced. However, in the context of my internship at a research institute, Web Scraping is legal. I am therefore sharing the content of my code to help other research institutes and not to encourage illegal Web scraping.

# What Is Food Scraping For?

The Observatoire de l'Alimentation (Oqali), was created by the 2010-874 law on the modernization of agriculture and fisheries, and confirmed by the so-called "EGalim" law of October 30, 2018, and is tasked with globally monitoring the food supply of processed products on the French market by measuring changes in nutritional quality, in particular by studying the information found on product labels.
In order to monitor quality trends in the French food market, Oqali collects all the information found on the packaging of products processed in this market.

The aim of this repository is to design a Web Crawling and Web Scraping algorithm to automate the production of this database. Indeed, in the context of the current modernization of data collection, INRAE wishes to automate certain elements of database production, and also to enrich it with new elements such as price.

# How To Use Food Scraping?

## Getting to know the Scrapy package

The first thing to do is find out about the Scrapy python library, on which most of the project is based. You should familiarise yourself with small projects and read the documentation carefully.

## How to change the .env file?

PAGE = Will probably stay the same for all food stores

PRODUCTS = It is a particular pattern you can find in the URL of a food product

ALLOWEDDOMAINS = It is the domain of the site you want to scrape

STARTURLS = BASEURL = The URL where you want to start the scraping

RAYONS = It is a pattern you can find on all the categories you want to scrape

TAGS = It is the most complicated part to change of this file, you must find the tags of all the URLs of the website (URL for food product and URL for food page categories). You can take the biggest tag you can find because the rest of the algorithm will sort himself the different types of URLs.


## How to use this project locally?

1. Download this repository
2. Change the .env file by passing into commentary the food store you don't want to scrape
3. Go to the folder of the project called "web-scraping"
4. Run the image construction with "docker build --file web_crawler/DockerFile -t web_crawler ."
5. Create the container with "docker run --name [name_of_the_food_store] -v [path_local]:/crawler/log  web_crawler ./start_.sh"
6. End the run of the container
7. Look in the "log" and ".jl" file to see the result.