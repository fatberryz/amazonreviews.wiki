This module is part of my team's Final Year Project consisting of 3 main use cases. <br>
--- **Project Wiki Page** [(link here)](https://wiki.smu.edu.sg/ISProjectExperience/IS483_Team_wiki:_2020/21_T2_Janellah) <br>
--- **Use Case 1:** Web Scraping of products listed on Amazon.com using a Graphical User Interface (GUI) [(link here)](https://github.com/MasqueCrow/webscrap-website) <br>
--- **Use Case 2:** Identifying unnatural reviews [(link here)](https://github.com/delinhquent/unnatural-reviews-detector) <br>
--- **Use Case 3:** Identifying product defects from reviews [(link here)](https://github.com/junronglau/product-defects-identification) <br>

This web scraping module scrapes data from Amazon (product information, product reviews and reviewer profiles) and uploads the scraped data into Google Bigquery. It is currently integrated into the GUI in use case 1 whereby the scraped data is subsequently processed and utilized by the other use cases but can be used as a standalone web scraper as well (view the README for how to use). <br>

It utilizes the **Scrapy** web scraping framework and multiple packages to emulate human behavior so as to bypass the strict restrictions imposed by Amazon