# Introduction
These configurations are PSAP specific i.e. We can add/edit the configuration for particular psap.

For example: To display an auto response message in conversation for NYC, we can add **AUTO_RESPONSE_MESSAGE** configuration with some message value for NYC PSAP only and it will show this message to NYC users only.

## PSAP Configurations

### Add/Edit Users

1. **ENABLE_CONSOLE_FIELD**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable console field in Add/Edit User page.   
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **GENERATE_IDENTIFIER**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable generate identifier button in Add/Edit User page, which will generate unique token and can used it in chat forwarder url.    
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.

***

### Canned Messages

1. **CANNED_MESSAGE_FEATURE**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable canned message feature in chat window. Also, by enabling it user can view the new UI for Canned Messages Configuration page, otherwise it will show default UI for this page.   
   1. **Type and Value**: It’s type is Boolean and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.

***

### CAPI

1. **API_ENABLED**  
   1. **Prerequisite**: `API_POST_URL` configuration should be needed to get the URL to hit the request.
   1. **Description**: It is used to enable or disable post api request check to CAPI.    
   1. **Type and Value**: It’s type is Boolean and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **API_POST_URL**  
   1. **Prerequisite**: `API_ENABLED` configuration should be enable.
   1. **Description**: It is used to add post api url for CAPI.    
   1. **Type and Value**: It’s type is String and have value as following:   
      1. http://69.89.12.169/demo/incomingtextpostservlet
1. **CAPI_IP_VALIDATION_ENABLED**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable and disable the check for IP validation in case of CAPI request.   
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **DELIVERY_CONFIRMATION_POST_ENABLED**  
   1. **Prerequisite**: `DELIVERY_CONFIRMATION_POST_URL` configuration should not be blank.
   1. **Description**: It is used to enable and disable the check for CAPI delivery confirmation post when message status updated in E911CAPIDeliveryConfirmationHandler.   
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **DELIVERY_CONFIRMATION_POST_URL**  
   1. **Prerequisite**: `DELIVERY_CONFIRMATION_POST_ENABLED` configuration should be enable.
   1. **Description**: It is used to set the CAPI delivery confirmation post url.   
   1. **Type and Value**: It’s type is String and have value as following:   
      1. http://x4.11x.71.x6:80/NG911WebListener/postdata.
      1. http://dev.a511.net/demo/incomingtextpostservlet etc.

***

### CCMIS

1. **DEFAULT_MAX_QUEUE_WAITING_TIME**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to set the default value of maximum queue waiting time.   
   1. **Type and Value**: It’s type is String and have value as following:   
      1. 90000000 (milliseconds)
      1. 20000 (milliseconds) etc.
1. **DEFAULT_VOICE_CALL_ASSIGNED_EVENT_RETRY_INTERVAL**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to set the value of voice call assign event retry time interval. It will schedule at this time interval, to check if the conversation is assigned or need to be terminated.   
   1. **Type and Value**: It’s type is String and have value as following:   
      1. 50000 (milliseconds)
      1. 20000 (milliseconds) etc.
1. **CCMIS_MAX_Q_WAIT_TIME_DEFAULT**  
   1. **Prerequisite**: `TERMINATE_OUT_OF_ORDER_ENABLED` configuration should be enable.
   1. **Description**: It is used to set the default maximum queue wait time in ccmis.    
   1. **Type and Value**: It’s type is String and have value as following:   
      1. 200000 (milliseconds)
1. **CCMIS_MAX_Q_WAIT_TIME_OFFSET**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to set maximum queue time offset in ccmis.    
   1. **Type and Value**: It’s type is String and have value as following:   
      1. 200000 (milliseconds)
1. **CCMIS_MAX_Q_WAIT_TIME_TIMEOUT**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to set maximum queue time interval in ccmis.    
   1. **Type and Value**: It’s type is String and have value as following:   
      1. 80000 (milliseconds)
1. **CCMIS_PATH**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to set CCMIS path and add it in CCMIS configuration.    
   1. **Type and Value**: It’s type is String and have value as following:   
      1. cqs/queues
1. **CCMIS_REQUEST_TIMEOUT**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to set CCMIS request timeout.    
   1. **Type and Value**: It’s type is String and have value as following:   
      1. 60000 (milliseconds)
1. **CCMIS_URL_APP1**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to set CCMIS URL for app server 1.    
   1. **Type and Value**: It’s type is String and have value as following:   
      1. http://69.89.12.169:8080/demo/cqs/queues
1. **CCMIS_URL_APP2**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to set CCMIS URL for app server 2.    
   1. **Type and Value**: It’s type is String and have value as following:   
      1. http://69.89.12.169:8080/demo/cqs/queues
1. **TERMINATE_OUT_OF_ORDER_ENABLED**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable and disable the check for termination of the call if assigned out of order.   
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.

***

### RAPI

1. **RAPI_ADDITIONAL_CONVERSATION_XML_POST_ENABLED**  
   1. **Prerequisite**: `RAPI_ENABLED` configuration should be enable.
   1. **Description**: It is used to enable or disable the check for a separate POST for XML. This is specifically for Intergraph.    
   1. **Type and Value**: It’s type is Boolean and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **RAPI_ENABLED**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the rapi request check.    
   1. **Type and Value**: It’s type is Boolean and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **RAPI_INCLUDE_CLIENT_ID**  
   1. **Prerequisite**: `RAPI_ENABLED` configuration should be enable.
   1. **Description**: It is used to enable or disable the rapi check to get client id (It is is specifically for Intergraph).    
   1. **Type and Value**: It’s type is Boolean and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **RAPI_URL**  
   1. **Prerequisite**: `RAPI_ENABLED` configuration should be enable.
   1. **Description**: It is used to add the Rapi URLs for particular psap.    
   1. **Type and Value**: It’s type is String and have value as following:   
      1. http://localhost:8080/demo/incomingtextpostservlet
      1. https://129.135.208.101:6030/Agent511,http://localhost:8080/demo/incomingtextpostservlet etc.

***

### Reports

1. **MSG_REPORT_EXCEL_DOWNLOAD_LIMIT**  
   1. **Prerequisite**: If there is no default limit added in the session, then it will check the value from this configuration.
   1. **Description**: It is used to add the download limit of messaging report in excel format.    
   1. **Type and Value**: It’s type is Integer and have value as following:   
      1. 100000
      1. 95000 etc.
1. **REPORT_DEFAULT_DATE_TIME_FRAME**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to set the default maximum date range filter in reports.    
   1. **Type and Value**: It’s type is String and have value as following:   
      1. 90
      1. 365 etc.
1. **REPORT_DOWNLOAD_ENABLED**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the check for report download.    
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **RPT_SESSION_SUMMARY_EXPORT_ALL**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the check for export All Data links in all of the reports. It is specially used in GHC to hide export All Data link from all reports. By default, All Data link should be visible in all reports.    
   1. **Type and Value**: It’s type is Boolean and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.

***

### Text Chat

1. **APP_SOUND_ENABLED**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable application sound and set the value in session.    
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **AUTOMATIC_REBID_DISABLED**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable automatic rebid location.    
   1. **Type and Value**: It’s type is Boolean and have value 1 and 0.   
      1. 1 means Disable.
      1. 0 means Enable.
1. **AUTO_REPLY_MT_DISABLED**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable auto reply message feature.    
   1. **Type and Value**: It’s type is Boolean and have value 1 and 0.   
      1. 1 means Disable.
      1. 0 means Enable.
1. **AUTO_RESPONSE_MESSAGE**  
   1. **Prerequisite**: `AUTO_REPLY_MT_DISABLED` configuration should be disable.
   1. **Description**: It is used to set the automatic response message.    
   1. **Type and Value**: It’s type is String and have value as following:   
      1. 911:  please standby for assistance.
      1. NYC-911: Call 911 if you can, text only if you cannot. If unable to call, text LOCATION and NATURE of emergency and standby for assistance etc.
1. **AUTO_RESPONSE_MESSAGE_ON_INITIATE_SESSION**  
   1. **Prerequisite**: `SEND_MT_ON_INITIATE_SESSION` configuration should be enable.
   1. **Description**: It is used to add an automatic response message when a new session is initiated.    
   1. **Type and Value**: It’s type is String and have value as following:   
      1. 911:  please standby for assistance.
      1. NYC-911: Call 911 if you can, text only if you cannot. If unable to call, text LOCATION and NATURE of emergency and standby for assistance etc.
1. **AUTO_RESPONSE_MESSAGE_ON_REACTIVE_SESSION**  
   1. **Prerequisite**: `SEND_MT_ON_INITIATE_SESSION` configuration should be enable.
   1. **Description**: It is used to display an automatic response message whenever a conversation is reactivated.    
   1. **Type and Value**: It’s type is String and have value as following:   
      1. Your text session with 911 has been restarted.
      1. NYC-911: Your text session with NYC-911 has been restarted etc.
1. **BLOCKED_SYSTEM_MESSAGE**  
   1. **Prerequisite**: `IS_BLOCKED_CHECK_REQUIRED` configuration should be enable.
   1. **Description**: It is used to display a system response message for the blacklisted contact numbers.    
   1. **Type and Value**: It’s type is String and have value as following:   
      1. Your phone is blocked!!!
      1. Chat services were denied due to blacklist etc.
1. **CANNED_DROPDOWN_TITLE**  
   1. **Prerequisite**: `CANNED_MESSAGE_FEATURE` configuration should be disable.
   1. **Description**: It is used to set canned message dropdown title and display it in chat window.    
   1. **Type and Value**: It’s type is String and have value as following:   
      1. CANNED MESSAGES
1. **CHAT_FILTERS_ENABLED**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the chat filters and add it in user session.    
   1. **Type and Value**: It’s type is Boolean and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **CHECK_ACTIVE_CONVERSATIONS_BEFORE_LOG_OUT**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the active conversation check before user log out.    
   1. **Type and Value**: It’s type is Boolean and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **CONVERSATION_ENDING_MESSAGE_x**  
   1. **Prerequisite**: `NUMBER_OF_CONVERSATION_ENDING_MESSAGES` should not be blank.
   1. **Description**: It is used to set the conversation ending message, so that we can check if the sent message matches with this message then end this conversation. _x_ is replaced by digit.  
   1. **Type and Value**: It’s type is String and have value as following:   
      1. Your text session with 911 has ended. Please call or text 911 if you require further assistance.
      1. NYC-911: Your text session with NYC-911 has ended. Please call or text 911 if you require further assistance etc.
1. **CONVERSATION_INACTIVITY_END_THRESHOLD**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to set the threshold value for inactive conversation. After this threshold value, call will be terminated. Default is 900000 ms.   
   1. **Type and Value**: It’s type is String and have value as following:   
      1. 180000 (milliseconds)
      1. 300000 (milliseconds) etc.
1. **CONVERSATION_INACTIVITY_WARNING_ENABLED**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the check for inactive conversation state warning.   
   1. **Type and Value**: It’s type is Boolean and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **CONVERSATION_INACTIVITY_WARNING_THRESHOLD**  
   1. **Prerequisite**: `CONVERSATION_INACTIVITY_WARNING_ENABLED` configuration might be needed in some cases.
   1. **Description**: It is used to set the threshold value for inactive conversation. After this threshold value, a warning message will display. Default is 60000 ms.   
   1. **Type and Value**: It’s type is String and have value as following:   
      1. 100000 (milliseconds)
      1. 120000 (milliseconds) etc.
1. **CUSTOMIZE_TRANSLATION**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the translation check, which will handle if the conversation messages should be translated or not. Also, if translation option should be display or not in chat window.   
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **DEFAULT_LANGUAGE**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to set the default language in the chat window.   
   1. **Type and Value**: It’s type is String and have value as following:   
      1. en.
      1. es etc.
1. **DISABLED_CALLER_PROFILE**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable caller profile button in the chat window.   
   1. **Type and Value**: It’s type is Boolean and have value 1 and 0.   
      1. 1 means Disable.
      1. 0 means Enable.
1. **DISABLEED_GOOGLE_LOCATION**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the google location check while processing rebid location command. If it is disabled, then we get location information from google map.   
   1. **Type and Value**: It’s type is Boolean and have value 1 and 0.   
      1. 1 means Disable.
      1. 0 means Enable.
1. **DISABLED_INITIAL_MAP**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable map button in the chat window.   
   1. **Type and Value**: It’s type is Boolean and have value 1 and 0.   
      1. 1 means Disable.
      1. 0 means Enable.
1. **E911_CHAT_MANAGER_TITLE**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to set the page title of the chat manager page.   
   1. **Type and Value**: It’s type is String and have value as following:   
      1. TXT29-1-1
1. **E911_CHAT_WINDOW_TITLE_EN**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to set the page title of the chat window in English. If this configuration is not present, then it will default value i.e. 911 Chat Window.  
   1. **Type and Value**: It’s type is String and have value as following:   
      1. Chat Window.
1. **E911_CHAT_WINDOW_TITLE_FR**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to set the page title of the chat window in French. If this configuration is not present, then it will default value i.e. 911 Chat Window.  
   1. **Type and Value**: It’s type is String and have value as following:   
      1. Urgence.
1. **END_CONVERSATION_MESSAGE**  
   1. **Prerequisite**: `SEND_END_CONVERSATION_MESSAGE` and `PRIORITIZE_END_CONVERSATION_DB_MESSAGE` configurations might need to be enable in some cases.   
   1. **Description**: It is used to display the message when a conversation is ended.   
   1. **Type and Value**: It’s type is String and have value as following:   
      1. Your text session with 911 has ended. Please call or text 911 if you require further assistance.
      1. NYC-911: Your text session with NYC-911 has ended. Please call or text 911 if you require further assistance etc.
1. **EXTERNAL_PSAP_TRANSFER_ENABLED**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the external psap dropdown in chat window.   
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **FORMAT_FIRST_MESSAGE**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the format location information.   
   1. **Type and Value**: It’s type is Boolean and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **HIDE_DELIVERY_CONFIRMATION_FEATURE_ENABLED**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the delivery button in chat window.   
   1. **Type and Value**: It’s type is Boolean and have value 1 and 0.   
      1. 1 means Disable.
      1. 0 means Enable.
1. **INITIATE_SESSION**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the start session field in chat manager.   
   1. **Type and Value**: It’s type is Boolean and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **LANGUAGE_CHOICE_DISABLED**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the check for translation feature in chat window.   
   1. **Type and Value**: It’s type is Boolean and have value 1 and 0.   
      1. 1 means Disable.
      1. 0 means Enable.
1. **LL_FORMAT**  
   1. **Prerequisite**: `SHOW_LATEST_LOCATION_AS_WINDOW_TITLE` should be enable to display location of caller in chat window, so that it will format the location and Also, `FORMAT_FIRST_MESSAGE` should be enable to format the location information in longitude and latitude.
   1. **Description**: It is used to enable or disable the check to format the location information in longitude and latitude.   
   1. **Type and Value**: It’s type is Boolean and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **LOCATION_ROUTING_DISABLED**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the check to get the location of a caller in case of E911 request or creating conversation.   
   1. **Type and Value**: It’s type is Boolean and have value 1 and 0.   
      1. 1 means Disable.
      1. 0 means Enable.
1. **NEW_CONVERSATION_UNANSWERED_NOTIFICATION_EMAIL_ADDRESS**  
   1. **Prerequisite**: `NOTIFY_CLIENT_OF_INACTIVE_CONVERSATION` and/or `NOTIFY_CLIENT_OF_CONVERSATION_IN_WARNING` configuration should be enable to handle inactive conversation and those conversation which are in warning state.
   1. **Description**: It is used to set the email address, to whom the notification will be send depend on the conversation state.    
   1. **Type and Value**: It’s type is String and have value as following:   
      1. username@domain.com
1. **NOTIFY_CLIENT_OF_INACTIVE_CONVERSATION**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the check for sending notification to client in case of handling inactive conversation.    
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **NOTIFY_CLIENT_OF_CONVERSATION_IN_WARNING**  
   1. **Prerequisite**: `CONVERSATION_INACTIVITY_WARNING_ENABLED` configuration should be enable.
   1. **Description**: It is used to enable or disable the check for sending notification to client in case of handling conversation in warning state.    
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **NUMBER_OF_CONVERSATION_ENDING_MESSAGES**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to set the total number of conversation messages added in the psap configurations table, which is used in iterating different messages added in `CONVERSATION_ENDING_MESSAGE_x` configuration.  
   1. **Type and Value**: It’s type is Number and have value as following:   
      1. 2
      1. 5 etc.
1. **POP_UP_MAP_DISABLED**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the caller location map pop-up window feature. By clicking on rebid button in chat window, a new pop-up window will appear with map.    
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Disable.
      1. 0 means Enable.
1. **PRIORITIZE_END_CONVERSATION_DB_MESSAGE**  
   1. **Prerequisite**: `SEND_END_CONVERSATION_MESSAGE` should be enable to prioritize the end conversation message.
   1. **Description**: It is used to prioritize the end conversation response message which will fetch value from another configuration i.e. `END_CONVERSATION_MESSAGE`.    
   1. **Type and Value**: It’s type is Boolean and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **REACTIVATE_CONVERSATION_ENABLED**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the check for reactivate conversation button in chat window.    
   1. **Type and Value**: It’s type is Boolean and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **REBID_LOCATION_DISABLED**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the check to display rebid button in chat window.    
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Disable.
      1. 0 means Enable.
1. **REQUEST_MEDIA_DISABLED**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the check for request media in chat window.    
   1. **Type and Value**: It’s type is Boolean and have value 1 and 0.   
      1. 1 means Disable.
      1. 0 means Enable.
1. **SEND_END_CONVERSATION_MESSAGE**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the check for sending end conversation message.    
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **SEND_MT_ON_INITIATE_SESSION**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the check for sending response message when a new session is initiated.    
   1. **Type and Value**: It’s type is Boolean and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **SESSION_MANAGER_TONE**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to configure the application sound by adding file name as value. It is specially used for GHC. If it is not present, then default file _**message**_ will play.
   1. **Type and Value**: It’s type is String and have value as following:   
      1. MessageTone1.
      1. MessageTone2 etc.
1. **SHOW_LATEST_LOCATION_AS_WINDOW_TITLE**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the location information in chat window title.    
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **SHOW_MEET_ME_CODE**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the conference code information in chat window.    
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **SHOW_REBID_CENTER**  
   1. **Prerequisite**: `REBID_LOCATION_DISABLED` configuration should be disable.
   1. **Description**: It is used to enable or disable the rebid button in chat window.    
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **SHOW_CID_AT_LEFT**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the check for displaying conversation id at left side of chat window.    
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **SHOW_END_BUTTON_AT_BOTTOM**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the check for displaying end chat button at the bottom of chat window.    
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **SHOW_END_CONVERSATION_BUTTON_EN**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the end chat button (English).    
   1. **Type and Value**: It’s type is Boolean and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **TRANSFER_BUTTON_DISABLED**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the transfer button in chat window.    
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Disable.
      1. 0 means Enable.
1. **TRANSFER_CONVERSATION_MESSAGE_BODY**  
   1. **Prerequisite**: `TRANSFER_MT_DISABLED` should be disable.
   1. **Description**: It is used to add the transfer message when a chat is transfered.    
   1. **Type and Value**: It’s type is String and have value as following:   
      1. Transfer successful etc.
1. **TRANSFER_MT_DISABLED**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the transfer MT check. If it is disable, then we get transfer message body, add message in database and send message to end user.    
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Disable.
      1. 0 means Enable.
1. **TRANSFER_TO_EXTERNAL_PSAP_ENABLED**  
   1. **Prerequisite**: `TRANSFER_BUTTON_DISABLED` configuration should be disable.
   1. **Description**: It is used to enable or disable the transfer to external psap check for ilec users. If current user is a ilec and this configuration is enabled, then it will fetch the list of psaps to be shown in transfer psap's dropdown of chat window.    
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **USE_ALPHANUMERIC_CONF_CODE**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the check for using alphanumeric conference code.    
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.

***

### TPI

1. **SHOULD_END_CONVERSATION**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the check for ending conversation when a voice call is disconnected and if it is enable then it will check `SEND_END_CONVERSATION_MESSAGE` configuration is enable or not, to send the end response message.    
   1. **Type and Value**: It’s type is Boolean and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.

***

### Voice Call

1. **CONV_ENDED_DUE_TO_RETRIES_MESSAGE**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to display the system message for the ended conversation due to retries (Currently we do not use this configuration).   
   1. **Type and Value**: It’s type is String and have value as following:   
      1. Conversation ended as its an orphan call.
1. **END_CALL_ON_VOICE_IF_NO_VOICE_PLAYED**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the end call check when voice call is failed.   
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **END_CONVERSATION_ON_VOICE_CALL_ASSIGN_WAITING_INTERVAL**  
   1. **Prerequisite**: None.   
   1. **Description**: It is used to set the wait time interval on voice call assignment retries before terminating the call.    
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **END_CONVERSATION_WHEN_ASSIGNMENT_TIMEOUT**  
   1. **Prerequisite**: None.   
   1. **Description**: It is used to enable or disable the check to terminate the call, when maximum retries for assign event reached.    
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **END_CONVERSATION_WHEN_CCMIS_TIMEOUT**  
   1. **Prerequisite**: None.   
   1. **Description**: It is used to enable or disable the check to terminate the call, when there is no voice call assigned event.    
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **VOICE_BROADCAST_PHONE**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to add voice broadcast phone value to send voice call message.    
   1. **Type and Value**: It’s type is String and have value as following:   
      1. sip:deep_test@sip.linphone.org.
      1. sip:13472500928@10.164.222.72 etc.
1. **VOICE_CALL_DIAL_TIMEOUT**  
   1. **Prerequisite**: `VOICE_CALL_METHOD` configuration might be needed in some cases to get the voice interface to make a voice call.
   1. **Description**: It is used to add default value of voice call timeout.    
   1. **Type and Value**: It’s type is String and have value as following:   
      1. 60s.
      1. 30s etc.
1. **VOICE_CALL_FAILURE_EMAIL_ADDRESS**  
   1. **Prerequisite**: `VOICE_BROADCAST_PHONE` configuration should not be blank.
   1. **Description**: It is used to set the voice call failure email address.    
   1. **Type and Value**: It’s type is String and have value as following:   
      1. username@domain.com etc.
1. **VOICE_CALL_METHOD**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to set the type of voice interface to make a voice call.    
   1. **Type and Value**: It’s type is String and have value as following:   
      1. VOXEO etc.
1. **VOICE_ON_ANSWER_MESSAGE**  
   1. **Prerequisite**: `VOICE_BROADCAST_PHONE` configuration should not be blank.
   1. **Description**: It is used to set the message for sending voice call.    
   1. **Type and Value**: It’s type is String and have value as following:   
      1. You have an urgent text messaging call. Please click the Text Message icon to open the chat window etc.

***

### XMS

1. **E911_CHECK_FOR_USERS_AVAILABILITY**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the user availability check in xms call event.   
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **E911_NO_USERS_AVAILABLE_AUTO_RESPONSE**  
   1. **Prerequisite**: `E911_CHECK_FOR_USERS_AVAILABILITY` configuration should be enable.
   1. **Description**: It will display an auto response message if there are no user available to take the call.   
   1. **Type and Value**: It’s type is String and have value as following:   
      1. No users are available to handle call.
      1. Text is not available at this time. Please call 911 etc.
1. **END_CALL_ON_NO_ANSWER**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the end call check when call is not picked.   
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **END_CONVERSATION_ON_VOICE_CALL_FAILED**  
   1. **Prerequisite**: `END_CALL_ON_NO_ANSWER` configuration should be enable for those case when there is no answer or called party is busy and `END_CALL_ON_VOICE_IF_NO_VOICE_PLAYED` configuration should be enable for those case when call taker has ended connected voice call. In case of internal error, _**END_CONVERSATION_ON_VOICE_CALL_FAILED**_ will be needed to end the conversation. 
   1. **Description**: It is used to enable or disable the voice call failed check to terminate the call.    
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **END_VOICE_CALL_ON_SESSION_TERMINATED**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the check to terminate the voice call through XMS Impl.   
   1. **Type and Value**: It’s type is Boolean and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **VOICE_CALL_FAILED_RESPONSE_MESSAGE**  
   1. **Prerequisite**: `END_CONVERSATION_ON_VOICE_CALL_FAILED` configuration might need to be enable, if making voice call using xms.
   1. **Description**: It is used to add the automatic response message and display it when a voice call is end.    
   1. **Type and Value**: It’s type is String and have value as following:   
      1. NYC-911: Your text session with NYC-911 could not be connected. Please call 911 for assistance.
      1. Your text session with 911 could not be connected. Please call 911 for assistance etc.

***

### ZIPWHIP

1. **ZIPWHIP_LONG_CODE_API_KEY**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to set the ZIPWHIP API Key.    
   1. **Type and Value**: It’s type is String and have value as following:   
      1. 29afxxxx-xxxx-xxxx-8c3d-072cf242c523:xxxx29802 etc.

***

### Miscellaneous

1. **ADDRESS_INQUIRY_MESSAGE**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to set the address inquiry response message.    
   1. **Type and Value**: It’s type is String and have value as following:   
      1. Your SMS was received by T911.  Reply with your address. Example:  123 main st apt 23 cider creek.  If unknown, reply NO.
      1. Your SMS was received by Metro.  Reply with your address. Example:  123 main st apt 23 cider creek.  If unknown, reply NO etc.  
1. **CHECK_FOR_UNSOLICITED_MESSAGE**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the check for unsolicited message while validating the E911 request.   
   1. **Type and Value**: It’s type is Boolean and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **CLOSE_WINDOW_ON_LOGOUT**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the check for close window button.   
   1. **Type and Value**: It’s type is Boolean and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **CONTACT_URL**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to set the url for contact-us page. If it is not set, then it will pick default contact page.   
   1. **Type and Value**: It’s type is String and have value as following:.   
      1. http://www.agent511.com/contact-us.html
1. **EMAIL_BODY**  
   1. **Prerequisite**: `NEW_CONVERSATION_EMAIL_ENABLED` configuration should be enable and `NOTIFICATION_EMAIL_ADDRESS` configuration should not be blank.
   1. **Description**: It is used to set the value of email body, to whom the new conversation email should be send.   
   1. **Type and Value**: It’s type is String and have value as following:   
      1. A text message for Evanston 311 was received by AGENT511\n\nMobile #: <MDN>\n\nDate/Time: <DateTime>\n\nBody: Visit http://chi.a511.net/demo/admin to access the messages. You must have valid credentials to login etc.
1. **END_CONVERSATION_MESSAGE_FOR_BLOCKED_SENDER**  
   1. **Prerequisite**: `IS_BLOCKED_CHECK_REQUIRED` configuration should be enable.   
   1. **Description**: It is used set the message for blacklisted contact number. It is used when incoming call requested through ZipWhip or CAPI.   
   1. **Type and Value**: It’s type is String and have value as following:   
      1. Your phone is blocked!!!
1. **IS_BLOCKED_CHECK_REQUIRED**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the check that will determine if the contact number is blacklisted or not.   
   1. **Type and Value**: It’s type is Boolean and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **LONG_CODE_FOR_PSAP**  
   1. **Prerequisite**: It will first check if there is no value in `GHC_INITIATE_SESSION_SHORTCODE` configuration from server custom data configuration, then get value from this. But through CAPI message request process, `GHC_INITIATE_SESSION_SHORTCODE` configuration will not be needed.
   1. **Description**: It is used to set the long code value for particular psap.    
   1. **Type and Value**: It’s type is ZIPWHIP and have value as following:   
      1. 28444
      1. 8474981551 etc.
1. **MANUAL_REFRESH_ENABLED**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the manual refresh in RadioChatRequest jsp.    
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **NEW_CONVERSATION_EMAIL_ENABLED**  
   1. **Prerequisite**: `NOTIFICATION_EMAIL_ADDRESS` configuration should not be blank.
   1. **Description**: It is used to enable or disable the send email feature while handling the call in e911 request or refresh handler class.    
   1. **Type and Value**: It’s type is String and have value 1 and 0.   
      1. 1 means Enable.
      1. 0 means Disable.
1. **NOTIFICATION_EMAIL_ADDRESS**  
   1. **Prerequisite**: `NEW_CONVERSATION_EMAIL_ENABLED` configuration should be enable.
   1. **Description**: It is used to set the email address, to whom new conversation email will be send.    
   1. **Type and Value**: It’s type is String and have value as following:   
      1. username@domain.com
1. **NUMBER_OF_CONVERSATIONS_PER_PAGE**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to set the total number of conversations per page, which we are using and saving it from RadioChatRequest jsp.  
   1. **Type and Value**: It’s type is String and have value as following:   
      1. 25
      1. 50 etc.
1. **OVERFLOW_MESSAGE_DISABLED**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to enable or disable the check for sending overflow message to caller. It is used in RequestHandler class. Default value of message will be this: Your request has been forwarded to the overflow call taker. You will receive a reply in less than 1 minute etc.  
   1. **Type and Value**: It’s type is String and and have value 1 and 0.   
      1. 1 means Disable.
      1. 0 means Enable.
1. **SESSION_EXPIRATION_TIME**  
   1. **Prerequisite**: None.
   1. **Description**: It is used to set the session expiration time, which is used in RadioChatRequest jsp. Also, it's value used in archiving the radio chat conversation after the session time exceeded.    
   1. **Type and Value**: It’s type is String and have value as following:   
      1. 86400000 (milliseconds).