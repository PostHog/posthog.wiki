PostHog captures almost every event by default.

* Every page view
* Every click on a link, button, input or other form element
* Every change of an input element

The advantage of this approach (the vast majority of other tracking software requires you to push events) is that it means you will never lose any tracking data.

You can watch a short training video on Actions here - https://www.youtube.com/watch?v=7RcVfsXHG58

# Events PostHog does not capture

Examples of events PostHog does not capture are:

* Hover / ‘non-click’ mouse events (like mouseOver)

# Cleaning up events

Since PostHog captures so many events, it is important to define Actions in the system.

Actions are used to build funnels and to view the most important user behaviour later on.

# Defining actions

Important: to define your actions, read the Actions docs.

# Viewing actions log

Go to the Actions>’Live Actions’ in the left hand navigation – you ought to be able to see the action you just performed there:

![left hand navigation - actions selected](https://posthog.com/wp-content/uploads/2020/02/Screenshot-2020-02-09-at-16.32.37.png)

Run an action yourself and you can see it in the log looking something like this: 

![Actions log](https://posthog.com/wp-content/uploads/2020/02/Screenshot-2020-02-09-at-16.34.23.png)