# Replace App Center
#### A place to discuss Alternatives

----------------

In this post Microsoft have said that they are shutting down support for cordova
https://devblogs.microsoft.com/appcenter/announcing-apache-cordova-retirement/

It is expected that this will also kill this that has only relatively recently been working well https://github.com/mapiacompany/capacitor-codepush

One alternative alternative is Ionic's AppFlow, but with a $499/month price tag, it’s not an option for some developers.

So, we're all developers, right ?  So why don't we all contribute and work towards our own alternative?  Yes this will take some of your time, and time is money, but we either do it, kill the feature in our app, or pay $499/month....  The worst outcome = 500 differnt teams all go and do this on their own...  Better if we can all pool our resources...

I don't have personal experince, but it seems many people (mainly in China) use https://github.com/lisong/code-push-server (translated https://github-com.translate.goog/lisong/code-push-server?_x_tr_sl=auto&_x_tr_tl=en&_x_tr_hl=en-GB&_x_tr_pto=nui) to allow for pushing updates.  So could a few people help to check this out and see how it goes, and then perhaps a few people could help to adjust it (if needed) to work with
- https://github.com/microsoft/cordova-plugin-code-push
- https://github.com/mapiacompany/capacitor-codepush

Do you have Thoughts/Questions/Comments  ?  Lets discuss in issues ?

UPDATE 1:  A few people have said they will be 'watching' this repo to see what happens....  Which is a bit passive...  Can i ask that anyone who wants a solution actively adds a reply in the issues and tells us how they use it / what they can possibly contribute / at a very very minimum adds words of encouragement/describes how they will buy everyone who works on it a ferrari when they have made their 2nd million dollars? 🤣  Just waiting for someone else to create a solution for you will result in the same problem we have now = no alternative.  We will need to have as many interested people as possible to pull together and work on this so that we have a supported solution for the long term..  So please don't just follow, please engage. 👍


----------------

## Known alternatives (updated 2026)

The Cordova/App Center CodePush gap is largely filled now. Options people actually use for Capacitor (and some Cordova) OTA / live updates:

- **[Capgo](https://capgo.app/)** — open-source Capacitor live-update plugin (`@capgo/capacitor-updater`) with a hosted cloud and optional self-host. Free tier available; aimed at teams that found Appflow pricing too high. Docs: https://capgo.app/docs/
- **[Ionic Appflow](https://ionic.io/appflow/)** — still a full CI + live-update product (pricing has changed since this repo started; check current plans).
- **Self-host CodePush-compatible servers** — e.g. [microsoft/code-push-server](https://github.com/microsoft/code-push-server) / community forks such as [lisong/code-push-server](https://github.com/lisong/code-push-server), paired with a Capacitor or Cordova CodePush client.

If you maintain another working alternative, open a PR or issue so it can be listed here.
