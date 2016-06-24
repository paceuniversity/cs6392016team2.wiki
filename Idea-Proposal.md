# Idea Proposal & Research
**1.	What is/are the problem/s you want to solve? Please provide background based on research.** 

An app where, based on your location, you are search for specific items anyone of your neighbors are giving away FOR FREE.
 
A little background on this... I live in Park Slope, Brooklyn which is a fairly affluent neighborhood with many brownstone houses and wealthy people living in them. Park Slope is also a very progressive neighborhood that tries improve the environment, reuse, recycle, and anything along those lines. One of it's most notable fixtures is it's [Food Coop](https://www.foodcoop.com/). In order to become a member, you must volunteer a specific amount of time each month to working at the food coop: organizing, cleaning, and performing other tasks. This helps keep food prices down so people can save money and it promotes a general camaraderie amongst neighbors. That's one example of the communal nature of Park Slopers. Another is, if you walk around the neighborhood chances are you will come across perfectly good and usable items on people's stoops that the previous owners would rather give away, for free, rather then try to resell them or throw away. This is where our app comes into play. This app will be a platform that allow users to post their unwanted items (Givers) to other users who are searching for that particular item (Takers). 

Items such as: old records, books, clothes in good condition, working kitchen appliances, small furniture, lamps, garden tools, etc.

Givers will get value out of this app by giving away usable items without the creating waste (by throwing something out) nor by wasting time (trying to actively sell an item). Takers will get value out of this app by getting items for free thus saving them money or by avoiding consumerism by instead reusing an old (yet perfectly good) item. 

**2.	Who are the users you are targeting? Please use a Persona to describe your users and draw a picture of your target user. **

Two types of users: those looking to give away stuff (Givers) and those looking to acquire stuff (Takers). 

Bob is a Giver. He is an investment banker living in brownstone in Park Slope. He was just given a deluxe coffee/espresso machine as a gift for being at the same job for 30 years. But, Bob just bought a new coffee maker less than a year ago. It works fine and is in great condition. Instead of trashing it (what a waste) or trying to sell it (doesn't need the money or want to spend time looking for a buyer) he puts it outside on his stoop for anyone to take for free. 

Jenny is a Taker. She just graduated college and living in a studio in Park Slope. She lives paycheck to paycheck as rent is high but it's worth it to live in such a trendy neighborhood. Her coffee machine just broke and she needs that caffeine jolt to get going everyday. She could try craigslist and pay for a cheap one, or she can use this app to search if any coffee makers are being offered around her and then quickly run out to pick it up if there is one. 

**3.	What are the major features of the solution? List the features.**

1. Search for items being given away based on user’s geo location.
1. See what's available around your vicinity at any time. 
1. Database of items
1. Profile creation for Givers and Takers to post items
1. Option to donate to a Giver via PayPal

**4.	How is this solution unique? How does it relate to existing solutions on the market? What are 5 solutions similar or related to what you want to do in the Google Play Store. Do the research and know that you are probably not reinventing the wheel!**

All these apps can be used to search items for sale based on the user’s location. 

1. Craigslist
1. Wallapop
1. WishLocal
1. Garage Sales by Map
1. OfferUp

Yet this app provides a marketplace for FREE items that people want to give away from the goodness of their own heart. Givers are going to get rid of these items freely one way or another, why not have these items be searchable via an app and Takers can efficiently go in search of specific items. It's a great way to promote recycling and community.

**5.	What technologies, APIs etc will you be using to develop this solution? Provide links and explanations.**

1. geo-location – for tracking a Taker's location and displaying what Giver's are around: [https://developer.android.com/guide/topics/location/strategies.](https://developer.android.com/guide/topics/location/strategies.)    
1. PayPal – for optional donations to Giver's who provided an excellent item or to donate to charity:  [https://github.com/paypal/PayPal-Android-SDK](https://github.com/paypal/PayPal-Android-SDK)
1. User Auth – for Giver's and Taker's to sign in [https://developers.google.com/android/guides/http-auth](https://developers.google.com/android/guides/http-auth)
1. User Profiles – for Giver's and Taker's have their past items (either taken or given) remembered, also make suggestions for other similar items: [http://www.greenbot.com/article/2109083/getting-started-with-androids-user-profiles.html](http://www.greenbot.com/article/2109083/getting-started-with-androids-user-profiles.html)
1. Item notifications – create alerts for a particular item: https://developer.android.com/reference/android/app/Notification.html
1. Item Database – storing of past items: [https://developer.android.com/reference/android/database/package-summary.html](https://developer.android.com/reference/android/database/package-summary.html)


