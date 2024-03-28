> Integrate Snowpal APIs. Reduce Time to Market.

We launched our first B2B product recently, and the APIs are now available for integration. This took a lot of commitment and effort from our team (_no surprises there)_, and I figured it was worth sharing the journey. Hope it helps you (_if we known some of this before we started, it would have helped us)_.

[](https://substackcdn.com/image/fetch/f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fde9353da-87b0-4b82-a6ff-ab1e12b9c0e6_1200x1200.jpeg)

<img src="https://substackcdn.com/image/fetch/f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fde9353da-87b0-4b82-a6ff-ab1e12b9c0e6_1200x1200.jpeg" width="650"/>

A brief history of our company.

> _Snowpal is a Software Product company that offers several products. We started off as a B2C company and built our first offering a few years ago. It is a Project Management [Web App](https://snowpal.com/) that will help you manage both personal and professional projects of all sizes. We followed that up by building Native Mobile Apps, for both [iOS](https://consulting.snowpal.com/iOSApp) and [Android](https://consulting.snowpal.com/androidApp), to support a majority of features available on our Web App. Very recently, we launched our first B2B product in the form of [8 APIs](http://aws.snowpal.com/) that companies building Web, Mobile and/or Server Side solutions can seamlessly integrate with._

Without further ado, let’s get started. About a year ago, we explored the idea of building a second Mobile App to solve a different problem (_one that is very different from what our current app addresses)_. As a full stack development team that has done something like this several dozen times, we began to go about our business — socialize the idea with our team members, write detailed requirements, create architectures, and kick off both UI and API related development work.

Our API team is quite used to writing new APIs and endpoints all the time so they hit the ground running immediately. However, this time around, something slightly different happened. _A realization dawned upon this_. A realization that the process of building APIs may be a bit overwhelming for companies/teams that may not have done this necessarily before. Or, even if they are very used to doing it, it may or may not be something they actually might want to focus their energies on. As it is, there’s a number of things you have to be worried about when you kick off a new product offering, and depending on the size of your team, there may be one too many things to do. (_We’ve always felt that)._

So, we asked ourselves if we should make life a tad easier for other organizations by doing some (_if not all)_ of the backend heavy lifting for them. This would allow them to focus on building what they really want to quickly build and in turn, drastically improve their _Time to Market._ And the answer to the earlier question, across our team, was an astounding **Yes**.

> _If someone had the API ready for us to consume, we would have been thrilled as that would have granted us the luxury to spend 95% of our time in building the UI/UX, and not worry one bit about what’s happening on the server side._

That’s when we decided we would foray into the B2B market. _It was about time._

[](https://substackcdn.com/image/fetch/f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe6c890e5-0a1a-407d-a46c-6b3694994892_300x300.png)

![](https://substackcdn.com/image/fetch/w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe6c890e5-0a1a-407d-a46c-6b3694994892_300x300.png)

We changed our priorities, altered our RoadMap, and shifted gears to building our very first B2B product! Were we a bit overwhelmed? _Maybe._ But it was hard to tell as we were super thrilled and all we could feel was the excitement of doing something we hadn’t done before (_not for ourselves, that is)._

The idea of building a rich set of APIs for other companies to consume was exhilarating to say the least. By doing this, we would allow other teams to get their product offerings out to market a whole lot sooner. The idea, _as depicated in the simple diagram below,_ was quite simple — no matter the client, they should all be able to leverage the power of our APIs.

[](https://substackcdn.com/image/fetch/f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4fe0388d-7ae9-4a30-a7de-798bd24354f0_900x900.png)

![](https://substackcdn.com/image/fetch/w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4fe0388d-7ae9-4a30-a7de-798bd24354f0_900x900.png)

Okay, now that we had clarity on what we wanted to do, the next logical question was: _how to go about doing it?_ And most importantly, where to start.

Well, that’s another article, and for another day. This has been a long journey. You sure didn’t expect me to cover all of that in one go, and in a single article, _did you?_ :)