* '
* 1==1: True
* --: SQL comment symbol, used to comment out the rest of the query

So 
```SELECT * FROM users WHERE username='' OR 1==1--' AND password = 'doesn’t matter';```
becomes
```SELECT * FROM users WHERE username='' OR 1==1```