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
      "listingId": "3045_NSE"
      }
 
### Example output of error condition

    {
      "serverTime": "26/05/20 14:15:46",
      "validationErrors": [
          "Please enter a valid exchange - BSE/NSE/NFO/CDS/MCX"
       ]
    }

## Equity Search api - Method - GET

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

## Place Order - Method - POST

   This API allows you to place an equity/derivative order to the exchange i.e the place order request typically registers the order with OMS and when it happens successfully, a success response is returned. Successful placement of an order via the API does not imply its successful execution. To be precise, under normal scenarios, the whole flow of order execution starting with order placement, routing to OMS and transfer to the exchange, order execution, and confirmation from exchange happen real time. But due to various reasons like market hours, exchange related checks etc. This may not happen instantly. So when an order is successfully placed the placeOrder API returns an orderNumber in response, and in scenarios as above the actual order status can be checked separately using the orderStatus API call.This is for Placing CNC, MIS and NRML Orders.

        
### Parameters:

    sessionToken, exchange, symbol, transactionType, orderType, quantity, disclosedQuantity, orderValidity, productType, afterMarketOrderFlag
    
### Sample code:

    OrderRequest orderRequest = new OrderRequest();
    orderRequest.setSessionToken("a51a7bd8f0e46c304536f4719c872ea7");
    orderRequest.setSymbolName("RELIANCE");
    orderRequest.setExchange("BSE");
    orderRequest.setTransactionType("BUY");
    orderRequest.setOrderType("MKT");
    orderRequest.setQuantity("2");
    orderRequest.setDisclosedQuantity("");
    orderRequest.setOrderValidity("DAY");
    orderRequest.setProductType("MIS");
    orderRequest.setAfterMarketOrderFlag("NO");
    OrderResponse placeOrder = httpConnection.placeOrder(orderRequest);

    ObjectMapper objectMapper = new ObjectMapper();
    String prettyJsonString = objectMapper.writerWithDefaultPrettyPrinter().writeValueAsString(placeOrder);
    System.out.println("place order res --->>>  " + prettyJsonString);

    
### Example request:
    
    https://api.stocknote.com/order/placeOrder
    
### Response:  

### Example output of successful

    {
      "serverTime" : "29/05/20 12:43:06",
      "msgId" : "f1330206-cb2f-42eb-9925-b7d825c07bdd",
      "orderNumber" : "200529000000059",
      "status" : "Success",
      "statusMessage" : "MIS Order request placed successfully",
      "exchangeOrderStatus" : "PENDING",
      "orderDetails" : {
        "pendingQuantity" : "2",
        "avgExecutionPrice" : "0.00",
        "orderPlacedBy" : "--",
        "tradingSymbol" : "RELIANCE",
        "triggerPrice" : "0.00",
        "exchange" : "BSE",
        "totalQuantity" : "2",
        "transactionType" : "BUY",
        "productType" : "MIS",
        "orderType" : "L",
        "quantity" : "2",
        "filledQuantity" : "0",
        "orderPrice" : "1600.0",
        "filledPrice" : "0.00",
        "exchangeOrderNo" : "1590728958294000024",
        "orderValidity" : "DAY",
        "orderTime" : "29/05/2020 12:43:04"
      }
    }

 
### Example output of error condition

    {
      "serverTime": "29/05/20 12:47:14",
      "validationErrors": [
          "Enter a Valid TranasctionType SELL/BUY"
      ]
    }

## Order Status - Method - GET

   Get status of an order placed previously. This API returns all states of the orders,but not limited to open, pending, and partially filled ones.

        
### Parameters:

    sessionToken, orderNumber
    
### Sample code:

    OrderStatusRequest orderStatusRequest = new OrderStatusRequest("eea56055feffe1880e3f09fedf539daa",
					"200529000000091");
    OrderStatusResponse orderStatusResponse = httpConnection.getOrderStatus(orderStatusRequest);

    ObjectMapper objectMapper = new ObjectMapper();
    String prettyJsonString = objectMapper.writerWithDefaultPrettyPrinter()
 			.writeValueAsString(orderStatusResponse);
    System.out.println("order status res --->>>  " + prettyJsonString);

    
### Example request:
    
    https://api.stocknote.com/order/getOrderStatus?orderNumber=200424000000179
    
### Response:  

### Example output of successful

    {
      "serverTime" : "29/05/20 13:31:37",
      "msgId" : "a92ce76f-5970-44c5-a1b8-1038537b28c6",
      "orderNumber" : "200529000000059",
      "orderStatus" : "PENDING",
      "orderDetails" : {
        "pendingQuantity" : "2",
        "avgExecutionPrice" : "0.00",
        "orderPlacedBy" : "--",
        "tradingSymbol" : "RELIANCE",
        "triggerPrice" : "0.00",
        "exchange" : "BSE",
        "totalQuantity" : "2",
        "transactionType" : "BUY",
        "productType" : "MIS",
        "orderType" : "L",
        "quantity" : "2",
        "filledQuantity" : "0",
        "orderPrice" : "1600.0",
        "filledPrice" : "0.00",
        "exchangeOrderNo" : "1590728958294000024",
        "orderValidity" : "DAY",
        "orderTime" : "29/05/2020 12:43:04"
      }
    }
 
### Example output of error condition

    {
      "serverTime" : "29/05/20 13:57:14",
      "msgId" : "c7f828b6-6050-4f2d-b4d9-04372990d654",
      "orderNumber" : "20052900000005",
      "orderStatus" : "Failure",
      "statusMessage" : "Not able to retrieve status of order 20052900000005-No Data"
    }


## Modify Order - Method - PUT

   User would be able to modify some attributes of an order as long as it is with open/pending status in system. For modification order identifier is mandatory. With order identifier you need to send the optional parameter(s) which needs to be modified. In case the optional parameters aren't sent, the default will be considered from the original order. Modifiable attributes include quantity, Order Type (L,MKT, SL,SL-M). This API cannot be used for modifying attributes of an executed/rejected/cancelled order. Only the attribute that needs to be modified should be sent in the request alongwith the Order Identifier.

        
### Parameters:

    sessionToken, orderNumber, quantity, orderType etc...
    
### Sample code:

    ModifyOrderRequest modifyOrderRequest = new ModifyOrderRequest();
    modifyOrderRequest.setSessionToken("7d7f4df6f88a42a75eef5db5009e2d51");
    modifyOrderRequest.setOrderNumber("200529000000059");
    modifyOrderRequest.setQuantity("20");
    OrderResponse modifyOrder = httpConnection.modifyOrder(modifyOrderRequest);

    ObjectMapper objectMapper = new ObjectMapper();
    String prettyJsonString = objectMapper.writerWithDefaultPrettyPrinter().writeValueAsString(modifyOrder);
    System.out.println("modify order res --->>>  " + prettyJsonString);

    
### Example request:
    
    https://api.stocknote.com/order/modifyOrder/200529000000059
    
### Response:  

### Example output of successful

    {
      "serverTime" : "29/05/20 14:12:42",
      "msgId" : "773d0380-6f07-4269-93e5-a6d4b2b8c5d3",
      "orderNumber" : "200529000000059",
      "status" : "Success",
      "statusMessage" : "Order 200529000000059 modified successfully",
      "exchangeOrderStatus" : "PENDING",
      "orderDetails" : {
        "pendingQuantity" : "20",
        "avgExecutionPrice" : "0.00",
        "orderPlacedBy" : "DA35672",
        "tradingSymbol" : "RELIANCE",
        "triggerPrice" : "0.00",
        "exchange" : "BSE",
        "totalQuantity" : "20",
        "transactionType" : "BUY",
        "productType" : "MIS",
        "orderType" : "L",
        "quantity" : "20",
        "filledQuantity" : "0",
        "orderPrice" : "1600.0",
        "filledPrice" : "0.00",
        "exchangeOrderNo" : "1590728958294000024",
        "orderValidity" : "DAY",
        "orderTime" : "29/05/2020 14:12:39"
       }
    }
 
### Example output of error condition

    {
      "serverTime" : "29/05/20 14:14:43",
      "msgId" : "7248b48c-827b-4f58-8c42-8142fbc386a9",
      "orderNumber" : "20052900000005",
      "status" : "Failure",
      "statusMessage" : "Not able to retrieve details of order 20052900000005"
    }


## Cancel Order - Method - DELETE

   An order which is open or pending in system can be cancelled. In other words, cancellation cannot be initiated for already Executed, Rejected orders.This is for CNC, MIS and NRML Orders.

        
### Parameters:

    sessionToken, orderNumber
    
### Sample code:

    CancelOrderRequest cancelOrderRequest = new CancelOrderRequest();
    cancelOrderRequest.setSessionToken("7d7f4df6f88a42a75eef5db5009e2d51");
    cancelOrderRequest.setOrderNumber("200529000000059");
    CancelOrderResponse cancelOrder = httpConnection.cancelOrder(cancelOrderRequest);

    ObjectMapper objectMapper = new ObjectMapper();
    String prettyJsonString = objectMapper.writerWithDefaultPrettyPrinter().writeValueAsString(cancelOrder);
    System.out.println("cancel order res --->>>  " + prettyJsonString);

    
### Example request:
    
    https://api.stocknote.com/order/cancelOrder?orderNumber=200529000000059
    
### Response:  

### Example output of successful

    {
      "serverTime" : "29/05/20 14:50:36",
      "msgId" : "25d6d99b-3224-4a77-b129-a5d0bd38349b",
      "status" : "Success",
      "orderNumber" : "200529000000059",
      "statusMessage" : "Order cancelled successfully"
    }

 
### Example output of error condition

    {
      "serverTime" : "29/05/20 14:52:17",
      "status" : "Failure",
      "statusMessage" : "Please Enter a Valid OrderNUmber"
    }


##  Place CO Order - Method - POST

    This API allows you to place an equity/derivative order to the exchange i.e the place order request typically registers the order with OMS and when it happens successfully, a success response is returned. Successful placement of an order via the API does not imply its successful execution. To be precise, under normal scenarios, the whole flow of order execution starting with order placement, routing to OMS and transfer to the exchange, order execution, and confirmation from exchange happen real time. But due to various reasons like market hours, exchange related checks etc. This may not happen instantly. So when an order is successfully placed the placeOrder API returns an orderNumber in response, and in scenarios as above the actual order status can be checked separately using the orderStatus API call. This is for Placing CO Orders.

        
### Parameters:

    sessionToken, exchange, symbolName, transactionType, orderType, quantity, disclosedQuantity, orderValidity, productType, afterMarketOrderFlag, triggerPrice
    
### Sample code:

    OrderRequestCO orderRequest = new OrderRequestCO();
    orderRequest.setSessionToken("f13cf6b862191d4e7b99c49bc775a78e");
    orderRequest.setSymbolName("RELIANCE");
    orderRequest.setExchange("BSE");
    orderRequest.setTransactionType("BUY");
    orderRequest.setOrderType("MK");
    orderRequest.setQuantity("15");
    orderRequest.setDisclosedQuantity("");
    orderRequest.setOrderValidity("DAY");
    orderRequest.setProductType("CO");
    orderRequest.setAfterMarketOrderFlag("YES");
    orderRequest.setTriggerPrice("600");
    OrderResponse placeOrder = httpConnection.placeOrder(orderRequest);

    ObjectMapper objectMapper = new ObjectMapper();
    String prettyJsonString = objectMapper.writerWithDefaultPrettyPrinter().writeValueAsString(placeOrder);
    System.out.println("place orderCO res --->>>  " + prettyJsonString);
    
### Example request:
    
    https://api.stocknote.com/order/placeOrderCO
    
### Response:  

### Example output of successful

    {
      "serverTime" : "01/06/20 14:36:34",
      "msgId" : "b0d3192d-824f-4493-90cf-4657e827742e",
      "orderNumber" : "200601000000129",
      "status" : "Success",
      "statusMessage" : "CO Order request placed successfully",
      "exchangeOrderStatus" : "EXECUTED",
      "orderDetails" : {
        "pendingQuantity" : "0",
        "avgExecutionPrice" : "669.00",
        "orderPlacedBy" : "--",
        "tradingSymbol" : "INFY-EQ",
        "triggerPrice" : "650.00",
        "exchange" : "NSE",
        "totalQuantity" : "15",
        "transactionType" : "BUY",
        "productType" : "CO",
        "orderType" : "L",
        "quantity" : "15",
        "filledQuantity" : "15",
        "orderPrice" : "689.05",
        "filledPrice" : "669.00",
        "exchangeOrderNo" : "1100000000030191",
        "orderValidity" : "DAY",
        "orderTime" : "01/06/2020 14:36:32"
      }
    }

### Example output of error condition

    {
      "serverTime" : "01/06/20 10:13:59",
      "status" : "Failure",
      "statusMessage" : "Price value not within Trigger price range"
    }


##  Place BO Order - Method - POST

    This API allows you to place an equity/derivative order to the exchange i.e the place order request typically registers the order with OMS and when it happens successfully, a success response is returned. Successful placement of an order via the API does not imply its successful execution. To be precise, under normal scenarios, the whole flow of order execution starting with order placement, routing to OMS and transfer to the exchange, order execution, and confirmation from exchange happen real time. But due to various reasons like market hours, exchange related checks etc. This may not happen instantly. So when an order is successfully placed the placeOrder API returns an orderNumber in response, and in scenarios as above the actual order status can be checked separately using the orderStatus API call. This is for Placing BO Orders.

        
### Parameters:

    sessionToken, exchange, symbolName, transactionType, orderType, quantity, disclosedQuantity, price, priceType, valueType, orderValidity, productType, squareOffValue, stopLossValue, trailingStopLoss
    
### Sample code:

    OrderRequestBO orderRequest = new OrderRequestBO();
    orderRequest.setSessionToken("d6fb7c12e9f0be7e5aa16252681f728c");
    orderRequest.setSymbolName("TCS");
    orderRequest.setExchange("BSE");
    orderRequest.setTransactionType("BUY");
    orderRequest.setOrderType("L");
    orderRequest.setQuantity("10");
    orderRequest.setDisclosedQuantity("1");
    orderRequest.setPrice("2000");
    orderRequest.setPriceType("LTP");
    orderRequest.setValueType("Absolute");
    orderRequest.setOrderValidity("DAY");
    orderRequest.setProductType("BO");
    orderRequest.setSquareOffValue("100");
    orderRequest.setStopLossValue("50");
    orderRequest.setTrailingStopLoss("30");
    OrderResponse placeOrder = httpConnection.placeOrder(orderRequest);

    ObjectMapper objectMapper = new ObjectMapper();
    String prettyJsonString = objectMapper.writerWithDefaultPrettyPrinter().writeValueAsString(placeOrder);
    System.out.println("place orderBO res --->>>  " + prettyJsonString);
    
### Example request:
    
    https://api.stocknote.com/order/placeOrderBO
    
### Response:  

### Example output of successful

    {
      "serverTime" : "01/06/20 14:58:38",
      "msgId" : "de2d8caf-b76d-4a24-bb6c-fa654ed355bb",
      "orderNumber" : "200601000000133",
      "status" : "Success",
      "statusMessage" : "Bracket Order request placed successfully",
      "exchangeOrderStatus" : "EXECUTED",
      "orderDetails" : {
        "pendingQuantity" : "0",
        "avgExecutionPrice" : "669.00",
        "orderPlacedBy" : "--",
        "tradingSymbol" : "INFY-EQ",
        "triggerPrice" : "0.00",
        "exchange" : "NSE",
        "totalQuantity" : "10",
        "transactionType" : "BUY",
        "productType" : "BO",
        "orderType" : "L",
        "quantity" : "10",
        "filledQuantity" : "10",
        "orderPrice" : "669.0",
        "filledPrice" : "669.00",
        "exchangeOrderNo" : "1100000000030886",
        "orderValidity" : "DAY",
        "orderTime" : "01/06/2020 14:58:36"
      }
    }


### Example output of error condition

    {
      "serverTime" : "01/06/20 10:13:59",
      "status" : "Failure",
      "statusMessage" : "Price value not within Trigger price range"
    }


##  Cancel CO Order - Method - DELETE

    An order which is open or pending in system can be cancelled. In other words, cancellation cannot be initiated for already Executed, Rejected orders. This is for cancelling CO Orders.

        
### Parameters:

    sessionToken, orderNumber
    
### Sample code:

    CancelOrderRequest cancelOrderRequest = new CancelOrderRequest("0dfbe105e978b7ff2daf123338c62da1",
					"200515000000004");
    CancelOrderResponse cancelOrderCO = httpConnection.cancelOrderCO(cancelOrderRequest);

    ObjectMapper objectMapper = new ObjectMapper();
    String prettyJsonString = objectMapper.writerWithDefaultPrettyPrinter().writeValueAsString(cancelOrderCO);
    System.out.println("Cancel orderCO res --->>>  " + prettyJsonString);
    
### Example request:
    
    https://api.stocknote.com/order/exitCO?orderNumber=200529000000059
    
### Response:  

### Example output of successful

    {
      "serverTime" : "01/06/20 16:06:25",
      "msgId" : "3b7ed673-9a5b-4014-afdf-158c8490beba",
      "status" : "Success",
      "orderNumber" : "200601000000129",
      "statusMessage" : "Cover Order 200601000000129exited successfully"
    }


### Example output of error condition

    {
      "serverTime" : "01/06/20 16:07:55",
      "msgId" : "483f9022-9a3a-4841-98bf-6d516c32b4d5",
      "status" : "Failure",
      "statusMessage" : "please enter a Main OrderNumber"
    }


##  Cancel BO Order - Method - DELETE

    An order which is open or pending in system can be cancelled. In other words, cancellation cannot be initiated for already Executed, Rejected orders. This is for cancelling BO Orders.

        
### Parameters:

    sessionToken, orderNumber
    
### Sample code:

    ExitBORequest cancelOrderRequest = new ExitBORequest("4bbca6d35ad113f98b2a3c93d5ed9543", "200514000000049");
    ExitBOResponse cancelOrderBO = httpConnection.cancelOrderBO(cancelOrderRequest);

    ObjectMapper objectMapper = new ObjectMapper();
    String prettyJsonString = objectMapper.writerWithDefaultPrettyPrinter().writeValueAsString(cancelOrderBO);
    System.out.println("Cancel orderBO res --->>>  " + prettyJsonString);
    
### Example request:
    
    https://api.stocknote.com/order/exitBO?orderNumber=200514000000049
    
### Response:  

### Example output of successful

    {
      "serverTime" : "01/06/20 16:11:24",
      "msgId" : "c02e4a34-cb58-4822-8988-3736b22831e5",
      "status" : "Success",
      "orderNumber" : "200601000000134",
      "statusMessage" : "Bracket Order exited successfully"
    }


### Example output of error condition

    {
      "serverTime" : "01/06/20 16:10:06",
      "msgId" : "1b5217d1-cf5c-4f16-97eb-d1e3205ba04b",
      "status" : "Failure",
      "orderNumber" : "200514000000049",
      "statusMessage" : "Please enter a Main OrderNumber"
    }


##  TriggerOrders - Method - GET

    This API allows you to get the trigger order numbers in case of BO and CO orders so that their attribute values can be modified for BO orders, it will give the order identifiers. For Stop loss leg and target leg. Similarly for CO orders, it will return order identifier of stop loss leg only. Using the order identifier, the user would be able to modify the order attributes using the modifyOrder API. Refer modifyOrder API documentation for the parameters details.

        
### Parameters:

    sessionToken, orderNumber
    
### Sample code:

    TriggerOrderRequest triggerOrderRequest = new TriggerOrderRequest("4bbca6d35ad113f98b2a3c93d5ed9543",
					"200514000000041");
    TriggerOrdersResponse triggerOrdersResponse = httpConnection.getTriggerOrderNumbers(triggerOrderRequest);

    ObjectMapper objectMapper = new ObjectMapper();
    String prettyJsonString = objectMapper.writerWithDefaultPrettyPrinter()
			.writeValueAsString(triggerOrdersResponse);
    System.out.println("trigger order res --->>>  " + prettyJsonString);
    
### Example request:
    
    https://api.stocknote.com/order/getTriggerOrders?orderNumber=200514000000041
    
### Response:  

### Example output of successful

    {
      "serverTime" : "01/06/20 14:06:46",
      "msgId" : "2172fc5c-a72b-4c79-bb43-398bebf85af4",
      "status" : "Success",
      "statusMessage" : "SubOrder details retrieved successfully.",
      "triggerOrders" : [ {
        "targetOrderNo" : "200601000000027",
        "orderStatus" : "Open",
        "orderPrice" : "760.10",
        "triggerPrice" : "0.00",
        "mainOrderNo" : "200601000000026"
      }, {
        "stopLossOrderNo" : "200601000000028",
        "orderStatus" : "Cancelled",
        "orderPrice" : "650.00",
        "triggerPrice" : "650.00",
        "mainOrderNo" : "200601000000026"
      } ]
    }


### Example output of error condition

    {
      "serverTime" : "01/06/20 15:20:33",
      "msgId" : "db7cc81b-6c49-4d05-8651-2848ec645fcd",
      "status" : "Failure",
      "statusMessage" : "No Trigger Orders Available. Main Order is in Open/Pending status."
    }


##  OptionChain - Method - GET

#   Neet to write 

        
### Parameters:

    sessionToken, exchange, symbol, expiryDate, strikePrice, optionType
    option fields - expiryDate, strikePrice, optionType
    
### Sample code:

    OptionChainRequest optionChainRequest = new OptionChainRequest("6f91254de530b404620697794c91c1f9", "NSE",
					"INFY", "2020-06-25", "950", "CE");
    OptionChainResponse optionChainDetails = httpConnection.getOptionChainDetails(optionChainRequest);

    ObjectMapper objectMapper = new ObjectMapper();
    String prettyJsonString = objectMapper.writerWithDefaultPrettyPrinter()
			.writeValueAsString(optionChainDetails);
    System.out.println("option chain res  ----->>>  :  " + prettyJsonString);
    
### Example request:
    
    https://api.stocknote.com/option/optionChain?exchange=NSE&searchSymbolName=INFY&expiryDate=2020-06-25&strikePrice=950&optionType=CE
    
### Response:  

### Example output of successful

    {
      "serverTime" : "01/06/20 18:49:55",
      "msgId" : "5e1e2e47-6565-457e-9d10-4e2b7d09d15b",
      "status" : "Success",
      "statusMessage" : "OptionChain details retrived successfully. ",
      "optionChainDetails" : [ {
        "tradingSymbol" : "INFY20JUN950CE",
        "exchange" : "NFO",
        "symbol" : "74352_NFO",
        "strikePrice" : "950.00",
        "expiryDate" : "2020-06-25",
        "instrument" : "OPTSTK",
        "optionType" : "CE",
        "underLyingSymbol" : "INFY",
        "spotPrice" : "699.55",
        "lastTradedPrice" : "0.00",
        "openInterest" : "0",
        "openInterestChange" : "0",
        "volume" : "0"
      } ]
    }


### Example output of error condition

    {
      "serverTime" : "01/06/20 18:50:22",
      "msgId" : "eb3b4501-02c0-454d-89d9-07c9666a2759",
      "status" : "Failure",
      "statusMessage" : "Please provide a valid Strike Price."
    }


## User Limits - Method - GET

   Gets the user cash balances, available margin for trading in equity and commodity segments.

        
### Parameters:

    sessionToken
    
### Sample code:

    UserRequest userLimitRequest = new UserRequest("772632af5f32564329718608bc8b507");
    UserLimitResponse userLimitResponse = httpConnection.getUserLimits(userLimitRequest);

    ObjectMapper objectMapper = new ObjectMapper();
    String prettyJsonString = objectMapper.writerWithDefaultPrettyPrinter()
			.writeValueAsString(userLimitResponse);
    System.out.println("user limit res --->>>  " + prettyJsonString);

    
### Example request:
    
    https://api.stocknote.com/limit/getLimits
    
### Response:  

### Example output of successful

    {
      "serverTime" : "29/05/20 15:34:05",
      "msgId" : "7792c01b-618d-46b5-86d2-1a1c647c72d0",
      "equityLimit" : {
        "grossAvailableMargin" : "50000000000",
        "payInToday" : "0",
        "notionalCash" : "0",
        "marginUsed" : "92",
        "netAvailableMargin" : "49999999908"
      },
      "commodityLimit" : {
        "grossAvailableMargin" : "0",
        "payInToday" : "0",
        "notionalCash" : "0",
        "marginUsed" : "0",
        "netAvailableMargin" : "0"
      }
    }

 
### Example output of error condition

    {
      "serverTime" : "29/05/20 15:34:42",
      "status" : "Failure",
      "statusMessage" : "Session Expired. Please login again."
    }


## Orderbook - Method - GET

   Orderbook retrieves and displays details of all orders placed by the user on a specific day. This API returns all states of the orders, namely, open, pending, rejected and executed ones.

        
### Parameters:

    sessionToken
    
### Sample code:

    UserRequest userLimitRequest = new UserRequest("ab8846fb77cee33c1aa175d5a6dac7ca");
    OrderBookResponse orderBook = httpConnection.getOrderBook(userLimitRequest);

    ObjectMapper objectMapper = new ObjectMapper();
    String prettyJsonString = objectMapper.writerWithDefaultPrettyPrinter().writeValueAsString(orderBook);
    System.out.println("order book res --->>>  " + prettyJsonString);

    
### Example request:
    
    https://api.stocknote.com/order/orderBook
    
### Response:  

### Example output of successful

    {
      "serverTime" : "29/05/20 15:43:49",
      "msgId" : "d2b6770c-348b-4bd0-91fa-feb5b3d10d8d",
      "status" : "Success",
      "orderBookDetails" : [ {
        "orderNumber" : "200529000000200",
        "exchange" : "NSE",
        "tradingSymbol" : "RELIANCE",
        "transactionType" : "SELL",
        "productCode" : "CO",
        "orderValue" : "0.0",
        "orderTime" : "29-May-2020 15:02:02",
        "userId" : "DA35672",
        "orderType" : "SL-M",
        "orderPrice" : "1290.00",
        "triggerPrice" : "1290.00",
        "orderValidity" : "DAY",
        "orderStatus" : "Trigger Pending",
        "filledQuantity" : "0",
        "fillPrice" : "0.00",
        "averagePrice" : "0.00",
        "rejectionReason" : "--",
        "exchangeConfirmationTime" : "29-May-2020 15:02:02",
        "coverOrderPercentage" : "0.05",
        "orderRemarks" : "--",
        "exchangeOrderNumber" : "1100000000085407",
        "symbol" : "2885_NSE",
        "displayStrikePrice" : "00.00",
        "displayNetQuantity" : "1",
        "status" : "Trigger Pending",
        "exchangeStatus" : "trigger pending",
        "expiry" : "NA",
        "pendingQuantity" : "1",
        "totalQuanity" : "1",
        "optionType" : "XX",
        "orderPlaceBy" : "--"
       } ]
    }
 
### Example output of error condition

    {
      "serverTime" : "29/05/20 15:34:42",
      "status" : "Failure",
      "statusMessage" : "Session Expired. Please login again."
    }


## Trade Book - Method - GET

   Details of all successfully executed orders placed by the user.

        
### Parameters:

    sessionToken
    
### Sample code:

    UserRequest userRequest = new UserRequest("ab8846fb77cee33c1aa175d5a6dac7ca");
    TradeBookResponse tradeBook = httpConnection.getTradeBook(userRequest);

    ObjectMapper objectMapper = new ObjectMapper();
    String prettyJsonString = objectMapper.writerWithDefaultPrettyPrinter().writeValueAsString(tradeBook);
    System.out.println("Trade Book res --->>>  " + prettyJsonString);
    
### Example request:
    
    https://api.stocknote.com/trade/tradeBook
    
### Response:  

### Example output of successful

#   need to change response

    {
      "serverTime" : "29/05/20 15:43:49",
      "msgId" : "d2b6770c-348b-4bd0-91fa-feb5b3d10d8d",
      "status" : "Success",
      "orderBookDetails" : [ {
        "orderNumber" : "200529000000200",
        "exchange" : "NSE",
        "tradingSymbol" : "RELIANCE",
        "transactionType" : "SELL",
        "productCode" : "CO",
        "orderValue" : "0.0",
        "orderTime" : "29-May-2020 15:02:02",
        "userId" : "DA35672",
        "orderType" : "SL-M",
        "orderPrice" : "1290.00",
        "triggerPrice" : "1290.00",
        "orderValidity" : "DAY",
        "orderStatus" : "Complete",
        "filledQuantity" : "0",
        "fillPrice" : "0.00",
        "averagePrice" : "0.00",
        "rejectionReason" : "--",
        "exchangeConfirmationTime" : "29-May-2020 15:02:02",
        "coverOrderPercentage" : "0.05",
        "orderRemarks" : "--",
        "exchangeOrderNumber" : "1100000000085407",
        "symbol" : "2885_NSE",
        "displayStrikePrice" : "00.00",
        "displayNetQuantity" : "1",
        "status" : "Trigger Pending",
        "exchangeStatus" : "trigger pending",
        "expiry" : "NA",
        "pendingQuantity" : "1",
        "totalQuanity" : "1",
        "optionType" : "XX",
        "orderPlaceBy" : "--"
       } ]
    }

 
### Example output of error condition

    {
      "serverTime" : "29/05/20 15:34:42",
      "status" : "Failure",
      "statusMessage" : "Session Expired. Please login again."
    }


## User Holdings - Method - GET

   Get the details of the Stocks which client is holding. Here, you will be able to get the Client holdings which are bought under ‘CNC’ product type and are not sold yet.

        
### Parameters:

    sessionToken
    
### Sample code:

    UserRequest userRequest = new UserRequest("ab8846fb77cee33c1aa175d5a6dac7ca");
    HoldingResponse holding = httpConnection.getHolding(userRequest);

    ObjectMapper objectMapper = new ObjectMapper();
    String prettyJsonString = objectMapper.writerWithDefaultPrettyPrinter().writeValueAsString(holding);
    System.out.println("get holding res --->>>  " + prettyJsonString);
    
### Example request:
    
    https://api.stocknote.com/holding/getHoldings
    
### Response:  

### Example output of successful

#   need to change response

    {
      "serverTime" : "29/05/20 16:14:42",
      "msgId" : "74ce7abe-31dc-48bb-9637-ceb90cb6330d",
      "status" : "Failure",
      "statusMessage" : "No Holdings found ! "
    }

 
### Example output of error condition

    {
      "serverTime" : "29/05/20 16:14:42",
      "msgId" : "74ce7abe-31dc-48bb-9637-ceb90cb6330d",
      "status" : "Failure",
      "statusMessage" : "No Holdings found ! "
    }


## User Positions - Method - GET

   Get position details of the user (The details of equity, derivative, commodity, currency borrowed or owned by the user).

        
### Parameters:

    sessionToken, positionType
    
### Sample code:

    PositionRequest positionRequest = new PositionRequest("ab8846fb77cee33c1aa175d5a6dac7ca", "DAY");
    PositionResponse positionResponse = httpConnection.getPositions(positionRequest);

    ObjectMapper objectMapper = new ObjectMapper();
    String prettyJsonString = objectMapper.writerWithDefaultPrettyPrinter().writeValueAsString(positionResponse);
    System.out.println("get position res --->>>  " + prettyJsonString);
    
### Example request:
    
    https://api.stocknote.com/position/getPositions?positionType=DAY
    
### Response:  

### Example output of successful

    {
      "serverTime" : "01/06/20 15:13:06",
      "msgId" : "9e143fb4-f9cb-4ea7-bd6d-bad6008816db",
      "positionDetails" : [ {
        "averagePrice" : "669.00",
        "exchange" : "NSE",
        "markToMarketPrice" : "0.00",
        "lastTradedPrice" : "669.00",
        "previousClose" : "705.45",
        "productCode" : "BO",
        "tradingSymbol" : "INFY-EQ",
        "calculatedNetQuantity" : "10.0",
        "averageBuyPrice" : "669.00",
        "averageSellPrice" : "0.00",
        "boardLotQuantity" : "1",
        "boughtPrice" : "6690.00",
        "buyQuantity" : "10",
        "carryForwardQuantity" : "0",
        "carryForwardValue" : "0.00",
        "multiplier" : "1",
        "netPositionValue" : "-6690.00",
        "netQuantity" : "10",
        "netValue" : "-6690.00",
        "positionType" : "DAY",
        "positionConversions" : [ "CNC", "NRML" ],
        "soldValue" : "0.00",
        "transactionType" : "BUY",
        "realizedGainAndLoss" : "0.00",
        "unrealizedGainAndLoss" : "0.00",
        "companyName" : "INFOSYS LIMITED"
      }]
    }


### Example output of error condition

    {
      "serverTime" : "01/06/20 15:15:52",
      "msgId" : "0ca6e725-bf03-412a-933c-3125645ee3be",
      "status" : "Failure",
      "statusMessage" : "No Positions found ! "
    }


##  Position Conversion - Method - POST

    Convert an existing position of a margin product to a different margin product type. All or a subset of an existing position quantity can be converted to a different product type.The available margin product types are MARGIN_INTRADAY_SQUAREOFF(MIS), CASHNCARRY(CNC), NORMAL(NRML).

        
### Parameters:

    sessionToken, exchange, symbol, transactionType, positionType, quantityToConvert, fromProductType, toProductType, netQuantity
    
### Sample code:

    PositionConversionRequest conversionRequest = new PositionConversionRequest();
    conversionRequest.setSessionToken("568a067f0fad56ad3a963643f61beffb");
    conversionRequest.setSymbolName("TCS");
    conversionRequest.setExchange("BSE");
    conversionRequest.setTransactionType("BUY");
    conversionRequest.setPositionType("DAY");
    conversionRequest.setQuantityToConvert("2");
    conversionRequest.setFromProductType("CNC");
    conversionRequest.setToProductType("NRML");
    conversionRequest.setNetQuantity("2");
    PositionConversionResponse convertPosition = httpConnection.convertPosition(conversionRequest);

    ObjectMapper objectMapper = new ObjectMapper();
    String prettyJsonString = objectMapper.writerWithDefaultPrettyPrinter().writeValueAsString(convertPosition);
    System.out.println("convert position res --->>>  " + prettyJsonString);
    
### Example request:
    
    https://api.stocknote.com/position/convertPosition
    
### Response:  

### Example output of successful

    {
      "serverTime" : "01/06/20 15:06:42",
      "msgId" : "ba32c75f-ee4b-4af6-a580-f17ad36fefd4",
      "status" : "Success",
      "statusMsg" : "Position Conversion from MIS to CNC successful"
    }


### Example output of error condition

    {
      "serverTime" : "01/06/20 15:08:47",
      "msgId" : "c0dd09cd-bb73-4d0a-b8c6-9d02c5d3d9c7",
      "status" : "Failure",
      "statusMsg" : "Position Conversion  not successful - Error Msg - Error:RMS:Bad Input"
    }



## Index Historical CandleData - Method - GET

   Gets the Index historical candle data such as Open, high, low, close, last traded price and volume within specific dates for a specific index. From date is mandatory. End date is optional and defaults to Today.

        
### Parameters:

    sessionToken, indexName, fromDate, toDate
    
### Sample code:

    IndexCandleDataRequest candleDataRequest = new IndexCandleDataRequest("0a61decf3cb0be39ea82695187e01566",
					"NIFTY 200", "2015-03-04", "2017-07-05");
    IndexCandleDataResponse historicalIndexCandleData = httpConnection
					.getIndexCandleData(candleDataRequest);

    ObjectMapper objectMapper = new ObjectMapper();
    String prettyJsonString = objectMapper.writerWithDefaultPrettyPrinter()
			.writeValueAsString(historicalIndexCandleData);
    System.out.println("index candle data res --->>>  " + prettyJsonString);
    
### Example request:
    
    https://api.stocknote.com/history/indexCandleData/?indexName=NIFTY 200&fromDate=2015-03-04&toDate=2017-03-05
    
### Response:  

### Example output of successful

    {
      "serverTime" : "31/05/20 20:31:02",
      "msgId" : "cf232a72-e7d3-42a3-a834-9e8cbd65aa20",
      "status" : "Success",
      "statusMessage" : "Index HistoricalCandle data retrieved successfully ",
      "indexCandleData" : [ {
        "date" : "2015-03-04",
        "open" : "4702.2",
        "high" : "4706.3",
        "low" : "4594.3",
        "close" : "4607.4",
        "ltp" : "4607.4",
        "volume" : "0"
      }, {
        "date" : "2015-03-05",
        "open" : "4612.65",
        "high" : "4630.65",
        "low" : "4576.85",
        "close" : "4621.7",
        "ltp" : "4621.7",
        "volume" : "0"
      }, {
        "date" : "2015-03-09",
        "open" : "4598.15",
        "high" : "4598.15",
        "low" : "4527.4",
        "close" : "4534.15",
        "ltp" : "4534.15",
        "volume" : "0"
      }]
    }


### Example output of error condition

    {
      "serverTime" : "31/05/20 20:34:40",
      "msgId" : "faef0108-44e2-43ec-bd6d-cbeeacda3b5f",
      "status" : "Failure",
      "statusMessage" : "Please limit the date range for 5 years"
    }sitionConversions" : [ "CNC", "NRML" ],
        "soldValue" : "1188.75",
        "transactionType" : "BUY",
        "realizedGainAndLoss" : "-111.25",
        "unrealizedGainAndLoss" : "0.00",
        "companyName" : "RELIANCE INDUSTRIES LTD"
      } ]
    }

 
### Example output of error condition

    {
      "serverTime" : "29/05/20 16:23:11",
      "msgId" : "d4d547e3-91dd-4519-b853-6039abbacfee",
      "status" : "Failure",
      "statusMessage" : "No Positions found ! "
    }


## Historical candle data - Method - GET

   Gets the historical candle data such as Open, high, low, close, last traded price and volume within specific dates for a specific symbol. From date is mandatory. End date is optional and defaults to yesterday.

        
### Parameters:

    sessionToken, exchange, symbol, fromDate, toDate
    
### Sample code:

    CandleDataRequest candleRequest = new CandleDataRequest("0a61decf3cb0be39ea82695187e01566", "BSE", "INFY",
					"2019-01-01", "2020-02-01");
    HistoricalCandleResponse historicalCandleData = httpConnection.getHistoricalCandleData(candleRequest);

    ObjectMapper objectMapper = new ObjectMapper();
    String prettyJsonString = objectMapper.writerWithDefaultPrettyPrinter()
			.writeValueAsString(historicalCandleData);
    System.out.println("historical candle data res --->>>  " + prettyJsonString);
    
### Example request:
    
    https://api.stocknote.com/history/candleData?exchange=BSE&symbolName=INFY&fromDate=2019-01-01&toDate=2020-02-01
    
### Response:  

### Example output of successful

    {
      "serverTime" : "31/05/20 20:18:07",
      "msgId" : "07701e56-fb82-4315-bad0-449da8482549",
      "historicalCandleData" : [ {
        "date" : "2019-01-01",
        "open" : "661.0",
        "high" : "667.0",
        "low" : "654.3",
        "close" : "664.65",
        "ltp" : "664.65",
        "volume" : "221951"
      }, {
        "date" : "2019-01-02",
        "open" : "668.0",
        "high" : "673.7",
        "low" : "662.45",
        "close" : "669.3",
        "ltp" : "669.3",
        "volume" : "419594"
      }, {
        "date" : "2019-01-03",
        "open" : "670.9",
        "high" : "677.0",
        "low" : "663.8",
        "close" : "667.55",
        "ltp" : "667.55",
        "volume" : "355183"
      }]
    }


### Example output of error condition

    {
      "serverTime" : "31/05/20 20:22:23",
      "msgId" : "c1b03f67-be2b-49b8-8e54-f074bed4a8ac",
      "status" : "Failure",
      "statusMessage" : "Please limit the date range for 5 years"
    }


## Index Historical CandleData - Method - GET

   Gets the Index historical candle data such as Open, high, low, close, last traded price and volume within specific dates for a specific index. From date is mandatory. End date is optional and defaults to Today.

        
### Parameters:

    sessionToken, indexName, fromDate, toDate
    
### Sample code:

    IndexCandleDataRequest candleDataRequest = new IndexCandleDataRequest("0a61decf3cb0be39ea82695187e01566",
					"NIFTY 200", "2015-03-04", "2017-07-05");
    IndexCandleDataResponse historicalIndexCandleData = httpConnection
					.getIndexCandleData(candleDataRequest);

    ObjectMapper objectMapper = new ObjectMapper();
    String prettyJsonString = objectMapper.writerWithDefaultPrettyPrinter()
			.writeValueAsString(historicalIndexCandleData);
    System.out.println("index candle data res --->>>  " + prettyJsonString);
    
### Example request:
    
    https://api.stocknote.com/history/indexCandleData/?indexName=NIFTY 200&fromDate=2015-03-04&toDate=2017-03-05
    
### Response:  

### Example output of successful

    {
      "serverTime" : "31/05/20 20:31:02",
      "msgId" : "cf232a72-e7d3-42a3-a834-9e8cbd65aa20",
      "status" : "Success",
      "statusMessage" : "Index HistoricalCandle data retrieved successfully ",
      "indexCandleData" : [ {
        "date" : "2015-03-04",
        "open" : "4702.2",
        "high" : "4706.3",
        "low" : "4594.3",
        "close" : "4607.4",
        "ltp" : "4607.4",
        "volume" : "0"
      }, {
        "date" : "2015-03-05",
        "open" : "4612.65",
        "high" : "4630.65",
        "low" : "4576.85",
        "close" : "4621.7",
        "ltp" : "4621.7",
        "volume" : "0"
      }, {
        "date" : "2015-03-09",
        "open" : "4598.15",
        "high" : "4598.15",
        "low" : "4527.4",
        "close" : "4534.15",
        "ltp" : "4534.15",
        "volume" : "0"
      }]
    }


### Example output of error condition

    {
      "serverTime" : "31/05/20 20:34:40",
      "msgId" : "faef0108-44e2-43ec-bd6d-cbeeacda3b5f",
      "status" : "Failure",
      "statusMessage" : "Please limit the date range for 5 years"
    }


##  Intraday candle data - Method - GET

    Gets the Intraday candle data such as Open, high, low, close and volume within specific time period per min for a specific symbol.

        
### Parameters:

    sessionToken, exchange, symbol, fromDate, toDate
    
### Sample code:

    CandleDataRequest candleRequest = new CandleDataRequest("0a61decf3cb0be39ea82695187e01566", "BSE", "INFY",
					"2020-04-20", "2020-05-10");
    IntradayCandleResponse intradayCandleData = httpConnection.getIntradayCandleData(candleRequest);

    ObjectMapper objectMapper = new ObjectMapper();
    String prettyJsonString = objectMapper.writerWithDefaultPrettyPrinter()
			.writeValueAsString(intradayCandleData);
    System.out.println("intraday candle data res --->>>  " + prettyJsonString);
    
### Example request:
    
    https://api.stocknote.com/intraday/candleData?exchange=BSE&symbolName=INFY&fromDate=2020-04-20&toDate=2020-05-10
    
### Response:  

### Example output of successful

    {
      "serverTime" : "31/05/20 20:46:52",
      "msgId" : "ff875ecd-5f42-47f6-a81e-37e6920acefc",
      "intradayCandleData" : [ {
        "dateTime" : "2020-04-27 11:50:00.0",
        "open" : "632.3",
        "high" : "632.3",
        "low" : "632.3",
        "close" : "632.3",
        "volume" : "1"
      }, {
        "dateTime" : "2020-04-27 12:28:00.0",
        "open" : "632.3",
        "high" : "632.3",
        "low" : "632.3",
        "close" : "632.3",
        "volume" : "0"
      }, {
        "dateTime" : "2020-04-27 12:29:00.0",
        "open" : "632.3",
        "high" : "632.3",
        "low" : "632.3",
        "close" : "632.3",
        "volume" : "0"
      }]
    }


### Example output of error condition

    {
      "serverTime" : "31/05/20 20:47:44",
      "msgId" : "a6307a3a-69a4-4a5c-9ba2-28b9337b2597",
      "status" : "Failure",
      "statusMessage" : "Please limit the date range for 30 days"
    }


##  Index IntraDay candle data - Method - GET

    Gets the Index intraday candle data such as Open, high, low, close and volume within specific time period per min for a specific index.

        
### Parameters:

    sessionToken, indexName, fromDate, toDate
    
### Sample code:

    IndexCandleDataRequest candleDataRequest = new IndexCandleDataRequest("33f250dee316939809949e03470b7e0a",
					"NIFTY 200", "2020-01-15", "2020-02-10");
    IndexIntraDayCandleDataResponse indexIntradayCandleData = httpConnection
					.getIndexIntradayCandleData(candleDataRequest);
	
    ObjectMapper objectMapper = new ObjectMapper();
    String prettyJsonString = objectMapper.writerWithDefaultPrettyPrinter()
			.writeValueAsString(indexIntradayCandleData);
    System.out.println("intraDay index candle data res --->>>  " + prettyJsonString);
    
### Example request:
    
    https://api.stocknote.com/intraday/indexCandleData?indexName=NIFTY 200&fromDate=2020-01-15&toDate=2020-02-10
    
### Response:  

### Example output of successful

    {
      "serverTime" : "31/05/20 21:19:02",
      "msgId" : "3eefcf7c-594c-4022-83a6-ebda8f0d757a",
      "status" : "Failure",
      "statusMessage" : "No Records Found. Please search a valid Index Name and date range"
    }


### Example output of error condition

    {
      "serverTime" : "31/05/20 20:47:44",
      "msgId" : "a6307a3a-69a4-4a5c-9ba2-28b9337b2597",
      "status" : "Failure",
      "statusMessage" : "Please limit the date range for 30 days"
    }


##  User Logout - Method - DELETE

    Logging out user from the application

        
### Parameters:

    sessionToken
    
### Sample code:

    UserRequest userRequest = new UserRequest("33f250dee316939809949e03470b7e0a");
    LogoutResponse logout = httpConnection.Logout(userRequest);

    ObjectMapper objectMapper = new ObjectMapper();
    String prettyJsonString = objectMapper.writerWithDefaultPrettyPrinter().writeValueAsString(logout);
    System.out.println("logout res --->>>  " + prettyJsonString);
    
### Example request:
    
    https://api.stocknote.com/logout
    
### Response:  

### Example output of successful

    {
      "serverTime" : "31/05/20 21:27:52",
      "msgId" : "41627994-5c96-411c-b15c-dbda00029269",
      "status" : "Success",
      "statusMessage" : "User has successfully logged out"
    }


### Example output of error condition

    {
      "serverTime" : "31/05/20 21:27:10",
      "status" : "Failure",
      "statusMessage" : "Session Expired. Please login again."
    }