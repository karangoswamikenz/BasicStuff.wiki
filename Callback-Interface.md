## Framework and Application

We are going to build an application API and a framework for it. The purpose of this interface is to encrypt a data message. For example: a message in whatsapp.

![CallbackInterface](https://thispointer.com/wp-content/uploads/2015/07/callback.png)

* The application will call an API from the framework to build the message with a header and footer. This is part of the framework.
* Each application has it's own encryption logic.
* Our framework API should be very secure. It takes a message and does the needful. After that it must call back (Call after!) the encryption application function to encrypt the message.
* The encryption callback is part of each application and will encrypt the message for us.

We will write multiple application callback functions with different encryption logic to show the callback implementation.

### Sources:
* [Designing callbacks in c/c++](https://thispointer.com/designing-callbacks-in-c-part-1-function-pointers/)