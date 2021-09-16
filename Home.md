# project-scraping

This is a Scrapy project to scrape different websites(Github repo).
This project is only meant for educational purposes.

# Spiders
This project contains multiple spiders and you can list them using the list command:

## scrapy list 
 * adelanto.py
 * bensonforbeds.py
 * cclonline.py
 * cland.py
 * hype.py
 * jbhifi.py
 * kabum.py
 * learning.py
 * Quote.py
 * raidoshack.py

all the spiders extract the data from different websites.
You can learn more about the spiders by going through the Scrapy Tutorial.

# Running the spiders
You can run a spider using the scrapy crawl command, such as:

 ```scrapy crawl hype.py```

If you want to save the scraped data to a file, you can pass the -o option:

```scrapy crawl hype.py -o quotes.json```
