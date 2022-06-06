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
NLU (short for natural language understanding) is a somewhat ambiguous term but for the purposes of this code repository it simply means the ability to take the spoken/written word and consistently convert it into an _easy to use_ abstract representation. 

Specifically, given a sentence if we parse() that sentence we will get back a data Sentence Information object.

SentenceInfo<br/>
 &nbsp; &nbsp; wtf<br/>
 &nbsp; &nbsp; wtf<br/>
 &nbsp; &nbsp; wtf<br/>

