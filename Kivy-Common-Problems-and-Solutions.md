There are a lot of stumbling blocks for new users, that I want to streamline Kivy from. 20 recorded hours to pass data between classes? to call groups of widgets? Shouldn't be happening. 

# Common Problems and Solutions

## Non-Coding/Thinking

P: Don't really understand what you're trying to code.   
S: Read this article--what a commenter called ['The Algorithm of Creation'](https://simpleprogrammer.com/2011/01/08/solving-problems-breaking-it-down/). (Not my blog, btw.)

## Basics

P: Call multiple widgets at once in your code 
S: Copy the class name into the BoxLayout (or whatever) **without the colon**. The colon implies a root. Brackets around it imply a class. A 'bare word' (what you want) implies an instance of a class.  

(Note: This should probably be linked to a new page, but I'm testing out having <100-word P&S's directly on here.)

## Data Control

P: Pass data between screens  
S: (Needs a better solution) Create an attribute in the AppTitleApp(App) class. Update the property from one screen. Then, set the element on the other screen to contain data from the app attribute. A good metaphor for this might be volleyball. If you try to pass the ball direct between classes, you'll hit the net. Lob it over, and it'll reach the other side. 

More to come

## From my convo with ZenCODE:

<ZenCODE>
'What are the actual problems? having widget behave similarly is easily achieved via sub-classing and not a kivy issue. Or am I missing something?'

<choppy__> 
'I only just made it, and the common problems will be ongoing. The site I linked won't be used (will be using the GitHub wiki instead). But, for the GitHub wiki page, it'll contain whatever problems that seem to come up constantly. For example, passing data between classes. Properly calling groups of widgets at once. Handling the late binding feature of a lambda (esp. with DropDowns).

'For example, tim|mint and I both have issues passing data between screens. Would be awesome if that were more intuitive, or solutions were spelled out. Instead of having to create an app property, or deal with the ugly methodology of using Properties, then having properties of properties (i.e. property_name: property_name), then setting text: property_name. There are better ways to handle this using things like the ids property.

'Or if that needs to be done, then the CP&S will show a simple and elegant way to handle that.'