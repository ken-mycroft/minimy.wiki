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
NLU (short for natural language understanding) is a somewhat ambiguous term but for the purposes of **this** code repository it simply means the ability to take the spoken/written word and consistently convert it into an _easy to use_ abstract representation. 

Specifically, given a sentence, if we parse() that sentence we will get back a data Sentence Information object.
<br/><br/>
**SentenceInfo**<br/>
 &nbsp; &nbsp; &nbsp; Type<br/>
 &nbsp; &nbsp; &nbsp; Structure<br/>
 &nbsp; &nbsp; &nbsp; Insight<br/>

Where **'type'** is one of 

* command
* question
* informational

A 'Structure' object has the following attributes.
<br/><br/>
**Structure**<br/>
 &nbsp; &nbsp; &nbsp; Original Sentence<br/>
 &nbsp; &nbsp; &nbsp; Normalized Sentence<br/>
 &nbsp; &nbsp; &nbsp; Tree<br/>
 &nbsp; &nbsp; &nbsp; Nodes<br/>
 &nbsp; &nbsp; &nbsp; Shallow Tokens<br/>


An 'Insight' object has the following attributes.
<br/><br/>
**Insight**<br/>
 &nbsp; &nbsp; &nbsp; Verb<br/>
 &nbsp; &nbsp; &nbsp; Subject<br/>
 &nbsp; &nbsp; &nbsp; Aux Verb<br/>
 &nbsp; &nbsp; &nbsp; Squal<br/>
 &nbsp; &nbsp; &nbsp; Question<br/>
 &nbsp; &nbsp; &nbsp; Question Type<br/>
 &nbsp; &nbsp; &nbsp; Value<br/>
 &nbsp; &nbsp; &nbsp; NP<br/>
 &nbsp; &nbsp; &nbsp; VP<br/>
 &nbsp; &nbsp; &nbsp; Dependent<br/>
 &nbsp; &nbsp; &nbsp; Proper Nouns<br/>
 &nbsp; &nbsp; &nbsp; Tense<br/>
 &nbsp; &nbsp; &nbsp; Plural<br/>
 &nbsp; &nbsp; &nbsp; Location<br/>
 &nbsp; &nbsp; &nbsp; Concept<br/>
 &nbsp; &nbsp; &nbsp; Context<br/>

Typically, an application uses the verb and subject to partition work but this is left up to the user. See the **'example1'** skill for an introduction to building simple voice applications.

# History
MiniMy was developed in response to the Mycroft AI open source project and shares many concepts but is a smaller version with many additional features.

* Multiple Configurable Wake Words
* System Level Supervisor
* Targeted Messaging
* Out of Band Verbs and Phrases
* Local and Remote STT and TTS with Fallback
* Subject/Verb Based Intents
* Unlimited Skill Interrupts


