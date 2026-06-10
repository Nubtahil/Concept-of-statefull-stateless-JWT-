# Concept-of-statefull-stateless-JWT-

⭐Problem Dscription:
suppose, a user login to the instagram server will check whether the user's login email & password is present in the database.
if the user's data is present in the database
allow the user to to perform its function
if not server will ask for the authentication of the user
--now if user want to perform another task as the server don't remember which user was logdedin it will ask the user to loggin again to perform another task
this create problem beacause everytime when user need to perform task it has to login to 

⭐Statefull concept:
in statefull whenever a user login we create a session ID 
we store this session ID on the server and also send this session ID through cookie to the browser
the browser store this cookie 
now when the user request the browser also send this session ID with the request 
server will match the sessionID from the browser and the session ID at server 
if they match it Allow user to perform its work

NOW PROBLEM IS:
⭐for every user the server have to store the sessionID 
this makes burden on server

⭐⭐SOLUTION IS STATELESS⭐⭐

⭐concept of stateless

WHAT IS TOKEN?
Token is a long string which consists of three parts.
⭐Header---The header contains information about the token type and the algorithm used for signing.
⭐payload---The payload contains the actual data (claims) about the user.
⭐signature---The signature is used to verify that the token has not been modified.

⭐Explanation:
in stateless when user login and got verify we generate a token 
we sign the token with the key
we do not store token in server or database
we just generate the token and send it to browser through cookie🥠 
the token get stored in browser
now when the user request the browser send the token also to with request 
The server uses the key to check whether the token is in its original and safe form.
If the token is valid, the user is allowed to perform its work.

⭐⭐Stateles don't put burden on the server as we don't store any token.⭐⭐

AUTHOR:
NUBTAHIL MUSTAFA
