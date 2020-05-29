## StockNote API's

## Login Api - Method - POST

   The Java Bridge allow the user authentication using the Login API. A valid StockNote Trading Account and subscription to StockNote API Services is a pre-requisite for successful authentication.

### Parameters:

    userId, password, yob
    
### Sample code:

    LoginRequest loginRequest = new LoginRequest("userId", "password", "yob");
    LoginResponse loginResponse = httpConnection.getLoginSession(loginRequest);
    
    ObjectMapper objectMapper = new ObjectMapper();
    String prettyJsonString = objectMapper.writerWithDefaultPrettyPrinter().writeValueAsString(loginResponse);
    System.out.println("login session ----->>> " + prettyJsonString);

### Example request:

    https://api.stocknote.com/login
    
### Response:  

### Example output of successful

    {
    "serverTime": "26/05/20 13:50:32",
    "msgId": "c662bbd1-0b24-4e86-a3d9-8c89d7529f2c",
    "sessionToken": "e0875f4aa3660b72ec636b0553acc7a9",
    "accountID": "client_id",
    "accountName": "client_name",
    "exchangeList": [
        "BSE",
        "MCX",
        "CDS",
        "NSE"
    ],
    "orderTypeList": [
        "L",
        "MKT",
        "SL"
    ],
    "productList": [
        "CNC",
        "CO",
        "MIS"
    ]
   }
   
### Example output of error condition

    {
      "serverTime": "26/05/20 13:53:05",
      "msgId": "ffb0be73-4620-491e-9f43-d50c692ea0ec",
      "status": "Failure",
      "statusMessage": "Invalid Password"
    }
  
### Using that session we can call any other api’s 

## Quote api - Method - GET

   Get market depth details for a specific equity scrip including but not limited to values like last trade price, previous close price, change value, change percentage, bids/asks, upper and lower circuit limits etc. This helps user with market picture of an equity scrip using which he will be able to place an order.

   To access quote api we have to pass these input's 1. session 2. exchange 3. symbol and it will return QuoteResponse
        
### Parameters:

    sessionToken, exchange, symbol
    
### Sample code:

    QuoteRequest quoteRequest = new QuoteRequest("a51a7bd8f0e46c304536f4719c872ea7", "NSE", "SBIN");
    QuoteResponse quoteDetails = httpConnection.getQuoteDetails(quoteRequest);
    
    ObjectMapper objectMapper = new ObjectMapper();
    String prettyJsonString = objectMapper.writerWithDefaultPrettyPrinter().writeValueAsString(quoteDetails);
    System.out.println("quote search res --->>>  " + prettyJsonString);
    
### Example request:
    
    https://api.stocknote.com/quote/getQuote?exchange=NSE&symbolName=SBIN
    
### Response:  

### Example output of successful

    {
      "serverTime": "26/05/20 14:09:56",
      "msgId": "70414ca5-230e-467b-81cb-62af0a5f2b95",
      "status": "Success",
      "statusMessage": "Quote details retrieved successfully",
      "symbolName": "SBIN",
      "tradingSymbol": "SBIN-EQ",
      "exchange": "NSE",
      "companyName": "STATE BANK OF INDIA",
      "lastTradedTime": "26/05/2020 14:09:55",
      "lastTradedPrice": "151.00",
      "previousClose": "150.85",
      "changeValue": "0.15",
      "changePercentage": "0.10",
      "lastTradedQuantity": "16",
      "lowerCircuitLimit": "135.80",
      "upperCircuitLimit": "165.90",
      "averagePrice": "151.96",
      "openValue": "152.40",
      "highValue": "153.20",
      "lowValue": "150.55",
      "closeValue": "150.85",
      "totalBuyQuantity": "3140492",
      "totalSellQuantity": "9899407",
      "totalTradedValue": "592.47019 (Crs)",
      "totalTradedVolume": "38988562",
      "yearlyHighPrice": "373.80",
      "yearlyLowPrice": "149.45",
      "bestBids": [
          {
              "number": "1",
              "quantity": "9105",
              "price": "150.95"
          },
          {
              "number": "2",
              "quantity": "16880",
              "price": "150.90"
          },
          {
              "number": "3",
              "quantity": "20776",
              "price": "150.85"
          },
          {
              "number": "4",
              "quantity": "38364",
              "price": "150.80"
          },
          {
              "number": "5",
              "quantity": "23566",
              "price": "150.75"
          }
      ],
      "bestAsks": [
          {
              "number": "1",
              "quantity": "3633",
              "price": "151.00"
          },
          {
              "number": "2",
              "quantity": "2837",
              "price": "151.05"
          },
          {
              "number": "3",
              "quantity": "8477",
              "price": "151.10"
          }, 
          {
              "number": "4",
              "quantity": "6745",
              "price": "151.15"
          },
          {
              "number": "5",
              "quantity": "11179",
              "price": "151.20"
          }
      ],
      "listingId": "3045_NSE"
      }
 
### Example output of error condition

    {
      "serverTime": "26/05/20 14:15:46",
      "validationErrors": [
          "Please enter a valid exchange - BSE/NSE/NFO/CDS/MCX"
       ]
    }

## Quote api - Method - GET

   This API is used to search equity, derivatives and commodity scrips based on user provided search symbol and exchange name.

   To access Equity Search api we have to pass these input's 1. session 2. exchange 3. symbol and it will return EquitySearchResponse

### Parameters:

    sessionToken, exchange, symbol
    
### Sample code:

    EquitySearchRequest equitySearchRequest = new EquitySearchRequest("a51a7bd8f0e46c304536f4719c872ea7", "MCX",
					"GOLD");
    EquitySearchResponse equitySearchDetails = httpConnection.getEquitySearchDetails(equitySearchRequest);
    
    ObjectMapper objectMapper = new ObjectMapper();
    String prettyJsonString = objectMapper.writerWithDefaultPrettyPrinter()
    			.writeValueAsString(equitySearchDetails);
    System.out.println("equity search res --->>>  " + prettyJsonString);
    
### Example request:
    
    https://api.stocknote.com/eqDervSearch/search?exchange=MCX&searchSymbolName=GOLD
    
### Response:  

### Example output of successful

    {
      "msgId" : "7356eb6b-ab17-4b2c-84e7-46c9280e15d4",
      "status" : "Success",
      "statusMessage" : "Request Successful",
      "commodityValues" : [ {
      "tradingSymbol" : "GOLD20FEBFUT",
      "instrumentName" : "FUTCOM",
      "quantityInLots" : "9304",
      "exchange" : "MFO"
     }, {
         "tradingSymbol" : "GOLDM20FEBFUT",
         "instrumentName" : "FUTCOM",
         "quantityInLots" : "15258",
         "exchange" : "MFO"
     }, {
         "tradingSymbol" : "GOLD20APRFUT",
         "instrumentName" : "FUTCOM",
         "quantityInLots" : "1062",
         "exchange" : "MFO"
     }, {
         "tradingSymbol" : "GOLD20JAN39500PE",
         "instrumentName" : "OPTFUT",
         "quantityInLots" : "225",
         "exchange" : "MFO"
     }, {
         "tradingSymbol" : "GOLDM20MARFUT",
         "instrumentName" : "FUTCOM",
         "quantityInLots" : "1650",
         "exchange" : "MFO"
     }, {
         "tradingSymbol" : "GOLDPETAL20APRFUT",
         "instrumentName" : "FUTCOM",
         "quantityInLots" : "0",
         "exchange" : "MFO"
     } ]
    }

 
### Example output of error condition

    {
      "serverTime" : "29/05/20 12:04:58",
      "msgId" : "c6173a9f-b29a-404b-bb9d-a536e9c41f12",
      "status" : "Failure",
      "statusMessage" : "No Records Found please search a valid key with valid exchange"
    }