# Tier 1 Automated Order Suite

This repository contains test scripts for automated orders on Tier 1 websites:
- RU 4glaza <img width="16" height="11" alt="RU flag" src="https://levenhuk.ru/upload/uf/fd4/050df7ad13b5gwj4zuqn2n558vhfatkd/Russia.svg">
- CZ LVH <img width="16" height="11" alt="CZ flag" src="https://cz.levenhuk.com/upload/uf/aae/3xkmguzh9wbv2rf1tihnbrwqe2g7opub/CZ.svg">

Testing protocol: test every delivery and payment option at least once

The script generates a test plan pairing deliveries and payment options according to the protocl and the individual website's logic. Then orders are executed: the script picks a random SKU from an item list, types it into a searchbox, puts it in the basket, fills the order form, selects predetermined delivery and payment options and sends an order.

## Prerequisites / Requirements

- **Python 3.7 or higher** – [Download Python](https://www.python.org/downloads/)
- **Google Chrome browser** – latest version recommended
- **ChromeDriver** – matching your Chrome version (see below)

### ChromeDriver Setup

This script requires ChromeDriver to control the Chrome browser.

1. **Check your Chrome version**: Open Chrome, go to `chrome://settings/help`
2. **Download ChromeDriver**: Visit [https://chromedriver.chromium.org/downloads](https://chromedriver.chromium.org/downloads) and download the version matching your Chrome
3. **Place ChromeDriver**: 
   * Either put `chromedriver.exe` in a folder that's in your system PATH
   * Or place it in the same folder as the Python scripts

**Note**: The scripts assume ChromeDriver is accessible via PATH. If you get a "WebDriver not found" error, you may need to specify the path manually.

I also keep a development log ([DEVLOG.md](https://github.com/Alena-Stavrova/dev-log/blob/main/DEVLOG.md)) where I document my progress, problems, and insights across my projects.

