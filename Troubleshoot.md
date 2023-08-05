## ServerSelectionTimeoutError: SSL Handshake issue with Pymongo on Python3
**pip install certifi**<br>

`import certifi`<br>
`ca = certifi.where()`<br>

`client = pymongo.MongoClient(`"mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/xyzdb?retryWrites=true&w=majority", tlsCAFile=ca)`<br>

Reference: https://stackoverflow.com/questions/54484890/ssl-handshake-issue-with-pymongo-on-python3