2/24/2017 Sync Meeting

# Agenda

- Intros from anyone who is joining this effort / meeting for the first time.
- Gather any open topics / agenda items from meeting attendees.
- Review the “Backlog” [Josh]
    - Go over the first draft of user stories for prioritization for support in the app.
- Go / No Go on Public Repo status. [Josh]
    - We intend to mark all repos public on 2/24. Talk with a Go / No Go on 
- Review current status of Xamarin app [James]
    - Quick update on where the app stands today.
    - Recommendations on next steps.
- Review current status of React Native app [Bo]
    - Same as above. Quick status on where the app is at. 
- Recommendations on next steps.

# Meeting Notes

## Go / No Go

We are happy with the public set of the repos. But we need to wait till end of day. We need to add a 3rd party notice to the repo. And clear with Microsoft legal on use of OSS 3rd party components. 

## Xamarin Status

Has been focusing on Build and Distribute functionality. Can see all builds, can see logs. Can manage Distribution Groups, can install builds. Core functionality is pretty much done.
No UI. Needs lots of UI styling. Needs much more styling to make it look nice.
Would love to have more design help. From our internal designers or others.
Concern on the app installing other apps. We have had some experience with the apple store on this scenario. The workaround is to simply redirect from the app to the web experience, which is okay to install from. We will delay worry about this scenario until we get much closer to the app store submission.

## React Native Status

Is not as functional as the Xamarin code base.
For code architecture we are making use of Redux. 

## Next Steps
Would like to prioritize stubbing out screens for all portions of the API calls. Filling out basic screens for each of the services. 
Josh will work on some rough UX mocks for the UI. Will fill them as issues for open discussion.

Possible future value / blog post about comparison in building an app in both React Native and Xamarin. Pros and Cons of the two platforms. 