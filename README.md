# Simple Auth
22664681 - Nguyễn Vũ Thị Quế Trân

npm install
npm init -y
npm install express
npm install cookie-parser
npm install express-session
npm install mongoose

# Run project
node basic_auth.js
node cookie_auth.js
## Test bằng Postman
### Simple Auth

1.simple_auth source code
a. node basic_auth.js.
Method: GET
URL: http://localhost:3000/secret
![alt text](../simple_auth/public/results/1.png)
![alt text](../simple_auth/public/results/2.png)
![alt text](../simple_auth/public/results/3.png)

## Login
## Hint to show cookie
Method: POST
URL: http://localhost:3001/login
![alt text](../simple_auth/public/results/login.png)

## Show cookie in mongoDB
![alt text](../simple_auth/public/results/mongoDB.png)


## profile
Method: GET
URL: http://localhost:3001/profile
![alt text](../simple_auth/public/results/profile.png)

## logout
Method: POST
URL: http://localhost:3001/logout
![alt text](../simple_auth/public/results/logout.png)

