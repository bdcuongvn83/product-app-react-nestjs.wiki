Welcome to the product-app-react-nestjs wiki!
## Demo shopping cart & ChatbotAI (updated 12/02/2025)

[![Demo project ChatbotAI_ShoppingCart on youtube](https://github.com/user-attachments/assets/c6087a15-8745-4128-bf42-fe75e1f5105f)](https://youtu.be/JSRGRXHy_Ag)


# Features :
1- Website 
1. Layout for ChatbotAI


# Key modules in this project:

## 6. Chatbot AI (DialogFlow) Search:
Provide a search feature with Chatbot, our AI-powered chatbot provides a smart and interactive shopping experience with the following capabilities:
Search products by category. 
Search products by name.
Search products by price.
and It helps search using a context chain: category -> productname -> price.

# Layout of features:
![image](https://github.com/user-attachments/assets/9d4fdfea-7ee4-4f9e-afa7-51a200b93c2a)

# Key modules in this project:

##  1. Flow layout search: category->productName->price
### 1.1 Input your Name then enter:
![image](https://github.com/user-attachments/assets/f0098ccb-b0d2-4d05-af2b-84826c5b7aa3)

### 1.2 Input category then enter:
**Input category: laptop**
![image](https://github.com/user-attachments/assets/cef30321-d61e-43cd-9f91-8bbf599c494b)

**Chatbot : Show results:**
![image](https://github.com/user-attachments/assets/57a3f7c3-2801-4e5d-8341-00bdbca29281)

User can select product on card from result of Chatbot, to add to cart
![image](https://github.com/user-attachments/assets/9cf44b5e-6995-446a-bcad-8f14f3e2c074)
![image](https://github.com/user-attachments/assets/ceef4cde-5672-4712-8d7e-9143d8fae932)
![image](https://github.com/user-attachments/assets/a84d09ac-0657-4cb4-b729-d90942aab39f)
![image](https://github.com/user-attachments/assets/69ad0ac7-b23d-4ce4-ba6f-f1762d219bc5)
Similar, you can search by productName, price...

# How to do it and source code of this project
Installation Guide
![image](https://github.com/user-attachments/assets/912db3d3-fb90-42aa-a791-e0b3d55e722a)

## Install node.js
1. https://nodejs.org/en/download
Node v22.11.0 (LTS)

## BackEnd:

1. clone this repository, move to folder backend
2. Open cmd in backend
3. npm install (install node.js firstly)

## FrondEnd:
1. clone this repository, move to folder frondend 
2. Open cmd in backend
3. npm install (install node.js firstly)

## install ngrok:

`npm install -g ngrok`

Login https://dashboard.ngrok.com/get-started/your-authtoken, to get AuthToken

![image](https://github.com/user-attachments/assets/36014041-8bb2-4c18-86a3-80fdd85751ca)

Open a port for external access to API backend(backend contains Webhook)
`ngrok http 3001`

## setup Agent AI for chatbotAI using DialogFlow:

1. Created an AI agent using Dialogflow on Google Console.
https://dialogflow.cloud.google.com/
![image](https://github.com/user-attachments/assets/fdd85cbc-c637-44dd-a463-67cf0b6e354f)

2. Defined intents related to the context, following this flow:  

`
(2.1) I_prodive_Category  
		(2.2)	|_ I_prodive_category_ProductName   
		(2.3)	    |_ I_prodive_category_Input Price  
		(2.4)	 		  |_I_prodive_category_Input Price_No  
		(2.5)	 		  |_I_prodive_category_Input Price_No  

`
Create Intents:
![image](https://github.com/user-attachments/assets/62ee120a-0afb-4e4c-9f41-0a83312ea535)
Ex:
![image](https://github.com/user-attachments/assets/91211040-b41b-4b55-9a40-ced6d851abdf)
![image](https://github.com/user-attachments/assets/d5509128-b179-4344-86ec-175dfa9b4cf1)


Create Entity
![image](https://github.com/user-attachments/assets/23913aa9-f0d1-46da-9472-23cf5477a16e)

![image](https://github.com/user-attachments/assets/e525984d-38e3-4784-b946-5bd1e887e1ef)

And some intents depending your context.

3. Created a webhook to handle intents that receive information on product name, price, and category for search execution.
![image](https://github.com/user-attachments/assets/befbc4f5-9c1e-4a90-ac9e-3f71913728fd)

in intents (2.1), 2.2, 2.3 : need to setup webhook, (2.4, 2.5: dont need to setup webhook)

4. Excluded webhooks for other intents that do not require search functionality.


## set up database.
Install MySQL
### Link download: mySQL
https://dev.mysql.com/downloads/installer/

1. clone this repository, move to database folder.
2. Import structure sql in this database folder to My SQL database
![image](https://github.com/user-attachments/assets/5aa3c806-f8b9-4839-b12e-673adb394b4a)

## How to run
1. Firstly, run backend.
From cmd, move to folder backend
`npm run start:dev`

(run option start:dev, help us when change source code, source code will aumatically be builded.
(run with port 3001)
2. Run ngrok
`ngrok port 3001`
![image](https://github.com/user-attachments/assets/ea251ff5-d3c3-4644-8bed-89947aba1c83)

Copy Forwarding URL to fulfillment of your  chatbotAI .
![image](https://github.com/user-attachments/assets/e000613f-1e73-4c36-aa18-99b00459855a)

3. Run frondend
`npm start`
(run with port 3000)
3. Open browser, run url:
`http://localhost:3000`


![image](https://github.com/user-attachments/assets/1b91fbd5-12e8-48d4-af13-f31beb55df97)
4. Try to test ChatbotAI

![image](https://github.com/user-attachments/assets/6d01cd56-7344-4664-8642-89c7691dd076)

Maybe, need to move link Product on Header, and register some your products, after that comeback link Home.

## structure source code:
### Backend structure:
Create Webhook
![image](https://github.com/user-attachments/assets/1ceb9d0c-0868-49e2-950e-c67d2b48aa78)


### Frondend structure:
Create chatbot component
![image](https://github.com/user-attachments/assets/1fd73ad7-564e-4aa4-8c93-1943accf0342)

![image](https://github.com/user-attachments/assets/3dc7d238-d7f5-43cd-8986-3e1c08c3bbbc)

