###Imp Points for CV
* Crawler - IP keywords. This should use forms & logins. Store the results in MySQL db or CSV.

##Project 1
* A Web crawler uses results of google for various combination of patent keywords. 
* For all top 5 pages, the application stores the link & the relevant text corresponding to it in the database.
* Database used in this case is MySQL. 
* This query keywords will be stored & the above 3 steps will be done every week for the same keywords.
* If there is any differential data, a mail will be shot to the intended recipient.  

* Not your job - Show the differentials & main data from database to web page

###Key Skills
* BeautifulSoup, OOP, python access to database, need to know HTML CSS
 

##Project 2
* Project 1 created a lot of data in database.
* And, you receive data from other sources ( Thomson Innovation etc.) in pdf, exel, csv etc.
* From above two sources, you need to search some information for keywords using NLTK.

###Skillset 
* NLTK
* OOPS
* RegEx
* Reading data from different sources & doing data cleanup 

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




