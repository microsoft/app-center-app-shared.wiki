Mobile Center Apps Sync - 2/7

Agenda Items
* Forms vs Native
* logistics update

Rough feature priority 

1. Distribution features
    1. Support for seeing all apps, and Distribution Groups available and see and install builds.
2. Access to crash and analytics data
3. Access to data from builds, status and info

We would like some design support. We shouldn’t wait on mockups or design. All developers should feel empowered to pickup a feature and self define. We shouldn’t have a design sign-off process. 

Forms vs Native ??

We can have API access for all types of apps, both forms and native. 
We should show that the Forms platform maximizes code sharing. And provides all performance and experience that is needed. The early statement was that Xamarin Forms was a bit more for prototype, and could fall back to Native. But that isn’t as true, Forms is more often support. 
For someone coming from the native objc or swift markets they might want to see the native experience as it is more natural.

We have 2 options for priority.
* We can optimize for making an great companion app for mobile center. 
* We can optimize for what is best for demonstrating the value of mobile center.
We should take the 1st as a shared goal. And make our decisions based on that.
Given that, we should make the platform choice based more of the resources and skills for accelerating. 

The choice of forms is great. But you can’t be captured into forms only. You should feel comfortable to change to implementing things natively when there is a need for it. It is important when using forms to not be afraid to write native code.

The choice is a spirited discussion. The conversation of how to make this choice is a high value for developers as this is a behavior that all Xamarin developers have to make when starting a project.

What are some other preference for why you would want to choose Native?
We are only currently looking at 2 platforms, iOS and Android. 
When we look at how lots of new Forms developers start, they often make a lot of mistakes by being too focused on Forms.
We all agree that Forms is the overall faster dev velocity. 

We feel that we can do Forms in the “right” way. And that our demonstration of the use of forms and the right architecture choices at times to not use it is very high value. 

We have consensus on use of a Forms based app. That doesn’t mean exclusive Forms use, but we feel that is the right starting point. When needed we can extend into custom renders and native implementations.

We saw recently from instagrams post had many parts written in react native. People were surprised as they have been using the app, and it still felt native, even though it was in react native. We feel we can do a similar approach. To show that you can be highly successful with forms, get all of the development speed benefits of forms, without the drawback in performance or user experience. 

Default to forms. But when you see things that doesn’t work in forms, then just custom render it. 

The amount of code that is able to be shared between iOS and Android is not decided at development time. It is defined at design time. 
Our goal is to prioritize the user experience, including during design time. If that results in leaving forms as the implementation, we will follow those goals.

We are going to build a SDK for the apps. How well consumed do we think those SDKs will be (as a product on their own). This SDK is a SDK around the Mobile Center APIs. 
We are uncertain the use case. The APIs are already public. And the swagger definitions are available as well. The SDK might be used for things like building a custom CLI, but we think that is probably a pretty small use case.

Is there reason to not separate the SDK. The only drawback is the extra complexity from separating the repo. It adds too much architecture and abstraction.

We have 2 code bases that were roughly done as prototypes. One repo has a clearer generation of API wrapper, but it takes a dependency on other repo projects from Clancey. Discussed if we just take the prototype as a force push, or start with a file new. 

Choice was made that fastest would be to take the prototype and refurbish rather then a start from file new. 

It is also setup with Mobile Center, so we will get everyone from the team added in.
