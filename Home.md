Welcome to the MiniMy wiki!

# What is MiniMy
MiniMy is a Linux command line program which runs a few Python processes in the background. These processes provide the ability for a user to voice augment an application. The user inherits from the 'SimpleVoiceAssistant' Python base class which provides the following built-in methods 

* speak()
* play_media()
* converse()
* get_user_input()
* get_confirmation()
* send_message()
* register_intent()
 
MiniMy components communicate with each other using a 'targeted' WebSocket based message bus. Messages are sent using the send_message() method and received asynchronously by the message bus client.  

# What is NLU
 
