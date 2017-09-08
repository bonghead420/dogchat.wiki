# DogChat Web v1

## General

  This is a primarily a public portfolio piece for upcoming job hunt.
  
  Therefore:

  - *Design/UI*
    - minimal, slick, mobile-first web (limited responive rules for larger screens)
    - lightweight, no component library, no css framework
  - *Engineering*
    - localStorage / No backend!
    - SPA in React / ReactNative for future ReactNative mobile app
    - Showcase of best pracitices... Must include all the trappings of a "real" product: workflow, style/linting, build tooling, tests, CI, etc.
    - via configuration DogChat can be CatChat, HamsterChat, etc. 

## Feature: Chat

  - "My Contacts" shows index of dogs available for chat
  - store timestamps and (limited, see Ads) chat history for each dog
  - if returning user, launch with most recent chat selected
  <pre>Dog = {
      id,
      name,
      avatarPhoto,
      photos, (link to gallery from contacts, dogs will occiasionly send a photo in chat)
      age,
      location,
      breed, 
      one-line bio,
      vocabulary (woof vs yap vs grrrr),
      status (available, offline)
 }</pre>

  <pre>Chat = {
      id,
      dogId,
      messages (list of messageIDs)
}</pre>

  <pre>Message = {
      id,
      timestamp,
      content,
}</pre>


## Feature: Account

  - Simulated account creation... 
  - Opt-in... user assumes default account until they register...

  1) Form: 

       Select one:
         [ ] I am a dog
         [ ] I want to chat with dogs

       Username ________________________
       
       Profile Photo [browse]

       button: "Connect with Facebook/Google/..."

  2) Save form data to localStorage as "myAccount"
  3) Show simulated Facebook overlay

    Text: show one of... [
      'Are you really going to connect your Facebook/Google/... account to a site called DogChat?'
      'snarky message - link to privacy article'
      'snarky message - link to Facebook Criticism'
      etc...
    ]

## Social
  
  - TBD
  - one click to capture and share "screenshot"?
  - ??????

## $$$$$$$$$$$$$$

  - Dog profiles can reflect / link to real-world adoptable dogs
  - Donate: BTC, ETH, LiteCoin, PayPal (receive access to celebrity dogs e.g. Doug The Pug, Jumpy?)
  - Show ads, offer bogus incentives ("longer chat retention", "extra dogs", etc) to disable AdBlockers
  - lion's share of proceeds, if any, go to good animal causes
