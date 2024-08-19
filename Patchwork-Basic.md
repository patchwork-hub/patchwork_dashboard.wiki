The basic layer sits between a Mastodon server and the app that is used to access it. For now, Mastodon is the ActivityPub plumbing Patchwork makes use of, but our ambition is to be platform agnostic. Patchwork enhances a Mastodon server by modifying it with plug-in Ruby Gems, rather than creating a fork.

The basic layer enables easy server setup from scratch and a user friendly dashboard where Server Admins can manage their server with ease. 

Ruby Gems can be installed and enabled using radio buttons to bring extra features including custom spam & moderation filters, Federation controls, guest sign-in with any Mastodon account and advanced features for your users.

You can build on top of the base layer with Patchwork Community features. This allows you to create dedicated spaces in your server with their own rules.

## Enhanced server settings
_Spam & moderation filters_

Create custom lists of filtered keywords to control what content from the wider network federates and appears on your server.

_Federation choices_

Decide which parts of the social web you want to be connected to - opt in or out of connections to Bluesky, Threads, the Fediverse & nostr.

Federation choices are listed publicly on your server home page, helping new users decide which server they want to join.

These controls won’t affect your IFTAS blocklists or connections within the Fediverse at first, but we’re hoping to integrate IFTAS services down the road.

## Enhanced end user experience
_Guest sign in_

Allow anyone with a Mastodon account to participate on your server with guest sign-in. You can control their access and permissions in each Community, creating levels of engagement and participation.

_Quote posts_

Enable or prevent users from being able to add their thoughts as they share someone else’s post.

_Local posts_

Allow users to publish posts just to your server, fostering a greater sense of community.

_Long posts_

Set a custom character limit for posts on the server.

_Markdown_

Make all text within the server, including user’s posts and bios, are visible to search. Users are able to opt-out if they choose.

_Full text search_

Make all text within the server searchable including posts and bios.