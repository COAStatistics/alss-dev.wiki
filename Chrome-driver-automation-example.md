```python
from selenium import webdriver

class WebBrowser:
    """Include test cases on a given url"""

    def __init__(self):
        chrome_options = webdriver.ChromeOptions()
        chrome_options.add_argument('--no-sandbox')
        chrome_options.add_argument('--headless')
        chrome_options.add_argument('--disable-gpu')
        chrome_options.add_argument('--disable-dev-shm-usage')
        chrome_options.add_argument("--window-size=1920,1080")
        self.driver = webdriver.Chrome(options=chrome_options)
        self.driver.implicitly_wait(15)
        
    def __enter__(self, *args, **kwargs):
        return self.driver

    def __exit__(self, *args, **kwargs):
        self.driver.quit()
```

```python
from selenium.webdriver.common.by import By
from time import sleep

result = {}

with WebBrowser() as driver:
    driver.get('http://127.0.0.1:8000')
    username = driver.find_element(By.NAME, 'username')
    username.send_keys('stat.coa@gmail.com')
    password = driver.find_element(By.NAME, 'password')
    password.send_keys('adminzxcv1234-+')
    form = driver.find_element(By.TAG_NAME, 'form')
    form.submit()
    
    for farmer_id in qs:
        driver.get('http://127.0.0.1:8000/110/')
        driver.execute_script('$("#farmerId").typeahead("destroy")')
        input_farmer_id = driver.find_element(By.ID, 'farmerId')
        input_farmer_id.send_keys(farmer_id)
        btn = driver.find_element(By.CSS_SELECTOR, "button[data-readonly='false'][data-url='/110/api/survey']")
        btn.click()
        sleep(5)
        init_error = driver.execute_script('return Helper.LogHandler.CollectError.InitialErrors')
        current_error = driver.execute_script('return Helper.LogHandler.CollectError.GetCurrent()')
        result[farmer_id] = (init_error, current_error)
```