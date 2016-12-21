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
Above code itself. Used UI and interactive.

from Tkinter import *
from selenium import webdriver
from selenium.webdriver.common.keys import Keys
import csv
from lxml import html
import time

win = Tk()

pat_num = StringVar()

def epregister():

    patent_num = pat_num.get()

    driver = webdriver.Chrome()

    url="https://register.epo.org/advancedSearch?lng=en"
    driver.get(url)
    driver.find_element_by_xpath('//textarea[@name="pn"]').clear()
    time.sleep(1)

    element=driver.find_element_by_xpath('//textarea[@name="pn"]')
    element.click()
    element.send_keys(patent_num)
    time.sleep(2)

    driver.find_element_by_xpath('//input[@type="submit"]').click()
    time.sleep(2)

    tree=html.fromstring(driver.page_source)

    information=tree.xpath('//table[@class="tableType3 printTable"]/text()')

    print information

# entry label

mainlabel = Label(win, text = "EP_REGISTER")
userlabel = Label(win, text = "PATENT_NUMBERS")

mainlabel.grid(row=0, column=0, columnspan=2)
userlabel.grid(row=2, column=0,sticky=W)

# entry widgets

userwidget = Entry(win, textvariable = pat_num)

userwidget.grid(row=2, column=1)

# entry button

submitbutton = Button(win, text = "GET_LEGAL_STATUS")
submitbutton.grid(row=4, column=0, columnspan=2)
submitbutton.configure(command = epregister)

win.mainloop()

----------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------


* Reading data & processing using NLTK to find relevance stored in PDF, CSV, doc etc & projecting graphs & charts using matplotlib

