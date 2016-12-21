###Imp Points for CV
* Crawler - IP keywords. This should use forms & logins. Store the results in MySQL db or CSV.

from selenium import webdriver
import csv
from lxml import html
from selenium.webdriver.common.keys import Keys
import time

driver = webdriver.Chrome()

url="https://register.epo.org/advancedSearch?lng=en"
driver.get(url)
driver.find_element_by_xpath('//textarea[@name="pn"]').clear()
time.sleep(1)

element=driver.find_element_by_xpath('//textarea[@name="pn"]')
element.click()
element.send_keys('EP2248508')
time.sleep(2)

driver.find_element_by_xpath('//input[@type="submit"]').click()

time.sleep(2)

tree=html.fromstring(driver.page_source)

information=tree.xpath('//table[@class="tableType3 printTable"]/text()')
print information

------------------------------------------------------------------------------------------------------------------

* Reading data & processing using NLTK to find relevance stored in PDF, CSV, doc etc & projecting graphs & charts using matplotlib
