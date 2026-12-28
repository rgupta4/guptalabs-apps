# Cellar privacy policy

Effective December 23, 2026.

Cellar is an iPhone app for keeping track of a wine cellar, made by guptalabs. This policy says what Cellar does with your information. In short: your cellar lives on your iPhone and, if you turn on iCloud sync, in your own iCloud. Nothing is sent to us unless you agree to share crash reports and usage counts, and those never include your wines or notes. Some features send what they need to an outside service when you use them, and this page lists each one.

## What stays on your iPhone

Your wines, bottles, tasting notes, ratings, label photos, prices and purchase dates are stored on your iPhone. So are the app's diagnostic log, App health reports, usage counts, safety backups and settings. The Drink soon reminder, if you turn it on, is a notification your iPhone makes itself; no server sends it. We have no server and no account, and we can't see any of it. (If you agree to share crashes and usage, the reports listed [below](#sharing-crashes-and-usage-off-until-you-agree) are sent, and only those.)

Your iPhone's own backup (iCloud Backup or a computer) includes the app's data, as it does for any app. Your Gemini key is kept in the iPhone's Keychain for this iPhone only: an encrypted backup holds it, but it never moves to another phone.

## iCloud sync and sharing (Apple)

iCloud sync is off until you turn it on in Settings. When it's on, your wines (with what you paid, when you bought them and their barcodes), tasting notes, bottle history and label photos are kept in your own private iCloud database, so they are the same on your iPhones and iPads. Wines, notes and history are end-to-end encrypted. Label photos are encrypted by iCloud, but not end-to-end. Apple's [privacy policy](https://www.apple.com/legal/privacy/) covers iCloud. We can't read your iCloud data.

If you share your cellar, the people you invite see the same wines (with what you paid), label photos, bottle history and tasting notes, with your name on your notes, and can change the wines. If someone leaves or you remove them, the copy on their phone stays with them. If you join someone else's cellar, the same applies to you.

## Features that send data to an outside service

Each of these sends data only when you use the feature.

### Google Gemini (AI features, off until you add a key)

AI features use Google's Gemini API with your own free key from Google AI Studio, so requests are made under your Google account. While AI is off, nothing is sent, except your key when you save or check it. With AI on:

- **Open tonight** sends up to 8 wines you could open (name, vintage, style, grapes, region, drinking window, bottles left, your stars, your last quick taps, and the occasion and food tags you gave it), your taste summary, the occasion and food you picked, the year, and anything you typed or dictated to ask, as you wrote it, up to 300 characters, with whether you want a lighter or fuller wine and for how many people, as read from it.
- **Is this a good buy?** sends up to 40 lines of text read from your photo of a label or shelf tag, the shelf price and your taste summary. Never the photo itself.
- **New to try** sends your taste summary, a price range worked out from what you usually pay (never what you paid for any bottle), and the names of up to 8 favourite wines, up to 60 wines in your cellar (everyone's in a shared cellar), the wines on screen and up to 30 wines you skipped.
- **Scan label** sends one photo of the label you scan, made smaller, and up to 40 lines of text read from it.

Your taste summary is how many notes you've rated, your average stars, the producers, grapes, regions and styles you rate highest and lowest, and the quick taps that go with your best ratings. Gemini is never sent the text of your tasting notes, your name or the names of people you share with (unless you type them when you ask Open tonight), what you paid or when, other photos, barcodes you scan, your location, or the diagnostic log. (Text read from a photo can include numbers printed on a label or tag.)

The free tier of Gemini is governed by Google's [Gemini API terms](https://ai.google.dev/gemini-api/terms) and [privacy policy](https://policies.google.com/privacy). Google may use what is sent to improve its products, and people at Google may read it, so don't type anything private when you ask Open tonight. The app's Settings > What Google gets lists all of this, feature by feature.

### Barcode lookups (Open Food Facts, UPCitemdb)

When you scan a barcode, its number is looked up in [Open Food Facts](https://world.openfoodfacts.org/privacy), then in [UPCitemdb](https://www.upcitemdb.com/privacy) if needed. Like any website, they see your IP address and keep request logs, as their privacy policies say. Nothing else is sent.

### Reviews and scores, and Find prices

When you tap Vivino, Wine-Searcher, CellarTracker or Google on a wine's page, the wine's producer, name and vintage open that site's search in Safari or its app.

When you tap a shop under Find prices in Buy next or New to try (Wine-Searcher, Whole Foods, Costco or Total Wine), the wine's producer and name (or, for a wine without a name of its own, its producer, up to two grapes and region) open that shop's search in Safari or the shop's app. Costco's search also gets the main grape and the style, Wine-Searcher's one-vintage search gets the vintage, and Wine-Searcher gets whether your iPhone's region is the US, to show US prices.

Only the site or shop you tap gets them, and its own privacy policy applies.

## Sharing crashes and usage (off until you agree)

After a few days of use, Cellar asks once whether you want to share crash reports and basic usage counts with us, to help find problems and see which features are used. Until you agree, nothing is collected or sent for this, and Cellar works the same if you don't. You can change your answer at any time in Settings > Share crashes and usage. The choice isn't synced to your other devices, but an iPhone set up from this one's backup keeps it.

If you agree, we use Google Firebase (Analytics and Crashlytics) to receive:

- **What Cellar reports:** that you added wine, a new one or more of one you have, and how (typed, from a label or from a barcode); that Gemini was asked and whether it worked, failed or reached its daily limit; and once a day, how long Cellar takes to open, how often it hung and the most memory it used.
- **What Google Firebase adds:** when Cellar is first opened, used and updated, and for how long; the app version, iPhone model, iOS version and language; your country or region, worked out from your internet address; and random numbers that tell one installed copy of Cellar from another.
- **Crash reports:** where in the app's code it stopped, the error, the app version, iPhone model, iOS version, language and region, how the screen was turned, whether Cellar was on screen, and the usage reports just before the crash, with a random number.

This never includes your wines, tasting notes, ratings, prices, photos, barcodes, your name, your Apple Account, your Gemini key, what you type or ask Gemini, or the diagnostic log. Cellar adds none of your data to a crash report. The error message iOS itself writes goes with it, and in rare cases such a message can quote a word the app was handling.

The random numbers aren't linked to your name or any account. Advertising identifiers, ad personalisation and data sharing with Google's other products are turned off, and none of this is used for ads or to track you across apps and websites.

Google stores this for us, and may process it outside your country, under its [Firebase privacy terms](https://firebase.google.com/support/privacy) and [privacy policy](https://policies.google.com/privacy). Usage tied to a random number is kept for 2 months and crash reports for 90 days. Totals that point to no one are kept longer. Google sets no end date for the installation number itself, one of the random numbers above.

Turning sharing off stops it at once and deletes reports not sent yet. Until Cellar is next closed, Firebase may still download its own settings from Google; no usage or crash report is sent with that. The random numbers are removed from your iPhone by the next time you open Cellar, so if you agree again you get new ones. What was already sent goes when its time above is up. The old installation number stays with Google, but nothing on your iPhone uses it any more.

## Permissions

Cellar asks for the camera when you first scan a label, barcode or shelf tag, or take a label photo. Photos you choose come through Apple's photo picker, which gives the app only the photo you pick. If you turn on the Drink soon reminder, Cellar asks to send notifications. It sends one a year, naming wines from your cellar, which can show on your Lock Screen; iOS Settings > Notifications > Cellar controls that. Cellar doesn't ask for your location, contacts, microphone or any other permission.

## What we don't do

No ads, no tracking, no data brokers, and no selling of your information. Usage counts reach us only if you agree to share them (above). Crash reports reach us only the same way, and through Apple: from the App Store version only if you chose to share analytics with app developers in iOS Settings > Privacy & Security > Analytics & Improvements, and from TestFlight beta versions through TestFlight.

## Deleting your data

- **Your cellar:** Settings > Delete all wines. The safety backups made before it stay on the iPhone for at least 30 days, so you can undo it; to remove them sooner, use Erase everything (below). Clear the diagnostic log in Settings > Diagnostic log > Clear log.
- **Your Gemini key:** Settings > AI recommendations > Remove key. iOS can keep Keychain items after an app is deleted, so remove the key first; if you didn't, Cellar removes the old key the first time it opens after being installed again.
- **Your iCloud data:** turn off sync, then in iOS Settings > [your name] > iCloud > Manage Account Storage > Cellar, delete the data. People you shared with keep their copies.
- **Everything on this iPhone at once:** Settings > Erase everything on this iPhone removes your wines, notes, safety backups, the diagnostic log, App health reports, your Gemini key and your settings, and turns off sharing crashes and usage. It doesn't touch iCloud or your other devices. If you're in someone else's shared cellar, leave it first. Deleting the app also removes everything on the phone but the Gemini key (see above) and, if you were sharing crashes and usage, Firebase's installation number. To remove that too, turn sharing off and open Cellar once more before you delete it. Otherwise Cellar removes it when it is first opened after being installed again.
- **Crash and usage reports:** Settings > Share crashes and usage, turned off, stops them and removes the random numbers from your iPhone. Those numbers are the only thing that tells your reports from others, and we can't look them up by name.
- **What Google, Open Food Facts or UPCitemdb keep:** ask them, under their privacy policies above.

## Children

Cellar is about alcohol and is meant for adults. Google's Gemini terms require users of the AI features to be 18 or over.

## Changes

If this policy changes, the new version is posted on this page with a new effective date.

## Contact

Questions about this policy: open an issue at [github.com/rgupta4/guptalabs-apps/issues](https://github.com/rgupta4/guptalabs-apps/issues).
