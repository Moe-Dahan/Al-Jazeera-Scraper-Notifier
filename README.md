# Al-Jazeera-Scraper-Notifier
An automated Python web scraper that extracts daily headlines from Al Jazeera using headless Selenium and sends scheduled email alerts via SMTP.

# Requirements 
** Step 1: Turn on 2-Step Verification **
Google requires 2-Step Verification to be enabled before it allows you to generate app passcodes. If you already have it on, skip to Step 2.  

 * Go to your Google Account Dashboard.

 * On the left navigation menu, click on Security.

 * Scroll down to the "How you sign in to Google" section.  

 * Click on 2-Step Verification and follow the prompts to turn it on using your phone.

** Step 2: Generate the App Password **
Once 2-Step Verification is active, you can create the passcode for your script.  

 * Open a new tab and go directly to: https://myaccount.google.com/apppasswords.

 * You will see an "App name" text box. Type in a name so you remember what it's for, like Al Jazeera News Scraper Python Script.  

 * Click the blue Create button.

** Step 3: Create or Use a Second Email as the Receiver **
 * You will need to create or use a Second email this doesn't need a Password Just the Email Address

# Install Requirements
 1. Clone or Download the Repo

 2. Change into the Directory 

 3. ``` bash pip install -r requirements.txt ```

 4. ``` bash python scrape.py ```

 5. Follow the Prompts for details and time to scrape.

 6. Details will be saved into the settings.json file in lib Directory.