# 1. Tutorials
## 1.1. Installation
- Go to github, and copy/paste (or download) [EzWebScraping.py](https://github.com/N3ROO/EzAPI/blob/master/EzWebScraping/EzWebScraping.py). Then, do the same thing for [requirements.txt](https://github.com/N3ROO/EzAPI/blob/master/EzWebScraping/requirements.txt).
- Open a terminal in the folder where is located requirements.txt, and type:
```shell
pip install -r requirements.txt
```
- Now that you have the required libraries, you can put EzWebScraping.py in your project, by writing:
```python
from EzWebScraping import EzWebScraping
```

## 1.2. Scrape website without authentification

- Create an instance of EzWebScraping:
```python
ez_scraper = EzWebScraping()
```

- Now, you can connect to a website of your choice (it returns false if it failed):
```python
ez_scraper.connect('https://github.com/)
```

- You can scrape the content of the website with your favorite library (mine is [BeautifulSoup](https://www.crummy.com/software/BeautifulSoup/bs4/doc/))
```
bs_scraper = BeautifulSoup(web.get_html_page(), "html.parser")
```

## 1.3. Scrape website with authentification

Before doing anything, you will need to find specific information in your website. For this tutorial, we will use the https://github.com/. My browser display language is French, I'm sorry for that (not really important though).

- First of all, find the login page. For github, we have https://github.com/login.

![illustration](https://github.com/N3ROO/EzAPI/raw/master/EzWebScraping/images/login-screen.PNG)

- Now, right click on the username field, and click on "inspect". It should open the developer window.

![illustration](https://github.com/N3ROO/EzAPI/raw/master/EzWebScraping/images/inspect.PNG)

- Few things interest us in the `<form>` tag:
    - (1) The `action` attribute of `<form>`,
    - (2) The `method` attribute of `<form>`,
    - (3) The `name` attribute of something like "authenticity_token" or "csrfmiddlewaretoken" (**it could be different**, it depends on the website's implementation). Its value is a random set of letters and numbers. However, some websites do not require it, so you can try to authenticate without `auth_token_name` keyword)
    - (4) The `name` attribute of the username input,
    - (5) The `name` attribute of the password input.

![illustration](https://github.com/N3ROO/EzAPI/raw/master/EzWebScraping/images/interesting-things.PNG)

- With (4) and (5), we can create a `payload` variable (which is a dictionary):
```python
payload = {
    "login": "my_login",      # <username-input-name>: <your-username>,
    "password": "my_password" # <password-input-name>: <your-password>
}
```

- With (1), we can update the login URL to the URL where the login is performed. In this case, it will be `https://github.com/session` instead of `https://github.com/login` because action="**/session**"

- With (2) and (3), we can finally call the connect() function with the right values (it will return false if it failed):
```python
ez_scraper.connect('http://github.com/session',
                   payload=payload,
                   auth_token_name="authenticity_token")
```

- You can scrape the content of the website with your favorite library (mine is [BeautifulSoup](https://www.crummy.com/software/BeautifulSoup/bs4/doc/))
```
bs_scraper = BeautifulSoup(web.get_html_page(), "html.parser")
```

## 1.4. Things to know

- After logging in, it is possible that you have been redirected. To know the current URL, you can use `ez_scraper.get_url()`,
- If for some reason, it does not work, make sure to use a logger to troubleshoot your issue. Here is an example:
```python
import time
import logging

def main():
    # Your code...

if __name__ == '__main__':
    logger = logging.getLogger()
    logger.setLevel(logging.DEBUG)
    formatter = logging.Formatter('%(asctime)s ' +
                                  '-- %(levelname)s ' +
                                  '-- [%(filename)s:%(lineno)s ' +
                                  '-- %(funcName)s() ] ' +
                                  '-- %(message)s')
    stream_handler = logging.StreamHandler()
    stream_handler.setLevel(logging.DEBUG)
    stream_handler.setFormatter(formatter)
    logger.addHandler(stream_handler)

    main()
```
- If you are experienced, you can access to the session object or even the response object from the last connect() call. To do so, you can use respectively `ez_scraper.get_session()` and `ez_scraper.get_response()`


There are some other advanced functionalities that are not described here because it is only useful for specific cases. Take a look at the EzWebScraping class section above for details.

# 2. EzWebScraping class

- Public functions:
    - [Constructor](#211-constructor)
    - [connect](#212-connect)
    - [reset_session](#213-reset_session)
    - [get_response](#214-get_response)
    - [get_html_page](#215-get_html_page)
    - [get_session](#216-get_session)
    - [get_url](#217-get_url)
- Private functions:
    - [__verify_website_session__](#221-verify_website_session)
    - [__get_url_base__](#222-get_url_base)
    - [__is_url_valid__](#223-is_url_valid)

## 2.1. Public functions

### 2.1.1. Constructor
```python
    def __init__(self):
```
**Description:**

The constructor does not expect any argument.
- It gets the logger. It will log only if the user has created one. Here is an example:
```python
    logger = logging.getLogger()
    logger.setLevel(logging.DEBUG)
    formatter = logging.Formatter('%(asctime)s ' +
                                  '-- %(levelname)s ' +
                                  '-- [%(filename)s:%(lineno)s ' +
                                  '-- %(funcName)s() ] ' +
                                  '-- %(message)s')
    stream_handler = logging.StreamHandler()
    stream_handler.setLevel(logging.DEBUG)
    stream_handler.setFormatter(formatter)
    logger.addHandler(stream_handler)
```
- It creates the session object,
- And it initializes attributes.

***

### 2.1.2. connect

```python
    def connect(self, url, payload=None, auth_token_name=None,
                use_post_request=True, session_reset=False):
```

**Description:**

It connects to the specified URL. If you want to perform a login (that requires login information), you need to specify `payload` and probably `auth_token_name` (some websites do not want this information). Each website login implementation is different, so you will have to find the right values for your website. Here is an explanation.
Inspect the `<form>` content in the specified website. Look for the username input, and write the content of its name somewhere. Then, do the same thing for the password field. Once it is done, the payload variable should look like this:
```python
    payload = {
        <username-input-name>: <your-username>,
        <password-input-name>: <your-password>
    }
```
(friendly remember: do not push to git your personal info).
Now, we will take a look to the "authentification token name". Some websites require it. Look for an input which name is something like "csrfmiddlewaretoken" or "csrf_token", or "authenticity_token" or ... . Once you found it, copy its name attribute, and pass it in this function: `auth_token_name = <authentification-token-name-that-you-found>`.

Okay, just few things left. Now, take a look at the `<form>` tag, and if "method" attribute value is "get", change use_post_requestto false. Otherwise use_post_requestis already true, so it's fine!

You are almost done! The last thing to check is the url. Sometimes, you write your personal information on a page, and the login is performed on a different page. To know that, take a look to the `<form>` tag. There should be an "action" attribute. It indicates where the login will be performed. If the website is https://github.com/, and the action is "/session", you need to put https://github.com/session, for the url (instead of https://github.com/login in this case).

**Arguments:**
- url {str} -- The url where the login is performed (take alook at the "action" attribute of the <form> tag)

**Keyword Arguments:**
- `payload {dict}`: It contains your personal information if you want to perform a login `(default: {None})`,
- `auth_token_name {[type]}`: It contains the name of the authentification token input `(default: {None})`,
- `session_reset {bool}`: Change it to true if you want to reset your browsing session (it will forget everything) `(default: {False})`.

**Returns:**
- `boolean`: True whether or not the connection was a success.

***

### 2.1.3. reset_session
```python
    def reset_session(self):
```
**Description:**

It resets the current session. The API will disconnect from the website. However, you are still able to use `get_html_page` or `get_url`.

***

### 2.1.4. get_response
```python
    def get_response(self, ignore_connect_status=False):
```
**Description:**

It gets the response of the current page. The object returned is the response from the last connect() call. You can use this object to do advanced stuff that this API does not support. Here are some details: [requests documentation](docs.python-requests.org/en/master/user/advanced/#session-objects).

**Keyword Arguments:**
- ignore_connect_status `{bool}` -- If set to true, exceptions will not be raised. In some cases, even if the connection failed, the response object is not empty. In this case, you have to check if the returned value is None. **Warning**: If you ignore the connect status, the result can be the one of a page that you connected before (it gives the illusion that the result is the right one, but it is the one of a previous connection). (default: {False})

**Raises:**
- `Exception`: If connect was not called, or the first one failed, then it is impossible to find the page response.
- `Exception`: If the last connect failed, then it is impossible to find the page response.

**Returns:**
- `session`: The current page response.

***

### 2.1.5. get_html_page
```python
    def get_html_page(self, ignore_connect_status=False):
```
**Description:**

It gets the HTML content of the page in bytes. Obviously, you need to connect to a website before. It can be used by [BeautifulSoup](https://www.crummy.com/software/BeautifulSoup/bs4/doc/) to scrape the content of the website page.
```python
bs = BeautifulSoup(web.get_html_page(), "html.parser")
```

**Keyword Arguments:**
- ignore_connect_status {bool} -- If set to true, exceptions will not be raised. In some cases, even if the connection failed, the page content is not empty. In this case, you have to check if the returned value is None. *Warning*: If you ignore the connect status, the result can be the one of a page that you connected before (it gives the illusion that the result is the right one, but it is the one of a previous connection). (default: {False})

**Raises:**
- `Exception`: If connect was not called, then it is impossible to find the page content.
- `Exception`: If the last connect failed, then it is impossible to find the page content.

**Returns:**
- `bytes`: HTML code of the current page.

***

### 2.1.6. get_session
```python
    def get_response(self, ignore_connect_status=False):
```
**Description:**

It gets the current session. You can use this object to do advanced stuff that this API does not support. Here are some details: [requests documentation](docs.python-requests.org/en/master/user/advanced/#session-objects).

**Returns:**
- `session`: The session object (from the "requests" lib).

***

### 2.1.7. get_url
```python
    def get_url(self):
```
**Description:**

It gets the url of the current page. It is possible that you have been redirected after an authentification, or a connect.

**Returns:**
- `str`: The current page URL.

## 2.2. Private functions

### 2.2.1. __verify_website_session__
```python
    def __verify_website_session__(self, url):
```
**Description:**

It resets the session if the url given has a different base from the last accessed url. It means that it resets the session if the user has changed website.

**Arguments:**
- `url {str}`: Website to access

***

### 2.2.2. __get_url_base__
```python
    def __get_url_base__(self, url):
```
**Description:**

It retrieves the url base. For example, with https://google.com/something/ it will return google.com.

**Arguments:**
- `url {str}`: The url which you want the base.

**Returns:**
- `str`: The url base.

***

### 2.2.3. __is_url_valid__
```python
    def __is_url_valid__(self, url, qualifying=('scheme', 'netloc')):
```
**Description:**

It validates the url.

**Arguments:**
- `url {str}`: The url to validate.

**Keyword Arguments:**
- qualifying {tuple of str} -- Min attributes to define the url as a valid one (default: ('scheme', 'netloc')).

**Returns:**
- `boolean` -- True if the url is valid, false otherwise.