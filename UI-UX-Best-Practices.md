##Why:

***Quality is one of the most important things here at Teeps.***

 The polish factor that we put on apps is one of the ways we differentiate ourselves from other mobile app developers and consultancies. Without following the guidelines below, *we can't ensure that our quality is any better than cheap, offshore development.*

#####If you are building for iOS, read this first:
- https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/MobileHIG/

#####If you are building for Android, read this first:
- http://developer.android.com/design/get-started/principles.html

##General
#####Never Deviate from the UI/UX Specifications
Never build anything that doesn't match the UI/UX exactly. This is what the client signs off on, and it needs to be the most important aspect of your UI phase of development.   

Every line, pixel, button, shape, and color needs to be exactly as it is in the design documents. If there is a functional reason to deviate from the plan, do not just deviate; instead, take your findings to the design team so you can all work out a solution together.

#####Don't Fill In The Blanks Yourself   
Never build your own versions of assets that you notice are missing if there is an alert that was missed, a popup, a button, etc. Always go to the design team so that they can assist in getting you the appropriate language and design assets to fill in the blanks.

## Text Fields


##### Never Block Input Fields  

The Text Field and view should always move or resize accordingly to accommodate the keyboard. This means that the field we are typing in should never be covered or obstructed by the keyboard in any way.

**Make Keyboard Dismissal Easy**  

Tapping outside of a Text Field anywhere in the view background should always dismiss the keyboard and resign the Text Field's control.

##### Use Proper Input Modes  
Take care to choose the right input type for every Text Field in the app. For example, if you're asking for a phone number, make sure you use the appropriate Phone Number input mode.

##### Navigation & Tabbing Via Keyboard
Text fields should be navigable with the keyboard as well. Always make sure the "Return" key on the keyboard is labeled and works properly. For example, to move to another text field in order, it would say "Next", and not "Return" or "Done." The wrong labels just make no sense and will confuse users.

##### Use Appropriate Capitalization Modes
Always use appropriate capitalization modes for each text field. No one wants to start typing their email address and have it auto capitalize the first letter. This UX annoyance can be easily avoided.

##### Use Appropriate Auto Correct Modes
Similarly, no one wants to be typing their Email Address and have the OS keep trying to Auto Correct it. Make sure you don't use auto correct on fields that obviously should not have it enabled. 

## Table / List Views
#####Never Show a Blank List
A user should never see a blank tableview with no explanation of what is going on. Always put some kind of label saying "There are no posts to show." or something similar and relevant to the data of each specific app.

#####Always Use Pagination
Always assume that you need to use pagination on a Table View that will eventually grow into a large data set. The only time you should NOT build with pagination enabled or kept in mind is when the app requirements explicitly say not to build with it. You'll save yourself headaches later if you build your queries around a proper, paginated model and display data either with a "Load More" button at the bottom, or automatically load more records when a user scrolls down.

#####Always Use Pull to Refresh
Always build your Table Views with Pull To Refresh functionality. The only time they shouldn't be built with it, is when the app requirements explicitly say so.

#####Navigation & Tabbing Via Keyboard
Text fields should be navigable with the keyboard as well. Always make sure the "Return" key on the keyboard is labeled and works properly. For example, to move to another text field in order, it would say "Next", and not "Return" or "Done." The wrong labels just make no sense and will confuse users.

#####Use Appropriate Capitalization Modes
Always use appropriate capitalization modes for each text field. No one wants to start typing their email address and have it auto capitalize the first letter. This UX annoyance can be easily avoided.

Use Appropriate Auto Correct Modes
Similarly, no one wants to be typing their Email Address and have the OS keep trying to Auto Correct it. Make sure you don't use auto correct on fields that obviously should not have it enabled. 