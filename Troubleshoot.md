## ServerSelectionTimeoutError: SSL Handshake issue with Pymongo on Python3
**pip install certifi**

`import certifi`
`ca = certifi.where()`

`client = pymongo.MongoClient(`
`"mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/xyzdb?retryWrites=true&w=majority", tlsCAFile=ca)`

Reference: https://stackoverflow.com/questions/54484890/ssl-handshake-issue-with-pymongo-on-python3