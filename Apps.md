# Overview
The Newsmast Foundation offers a white labelled app service, based on our best-in-class Mastodon client.

We partner with communities to deploy the app according to their needs.

The app offers a smooth experience and enables users to make the most of Patchwork’s features.

## Installation guide

In order to expand your server’s capabilities and let its unique features interface with apps, you must install the following plug-ins in your *Mastodon instance*. This is an essential step. If you do not do this, key features enabled by Patchwork will not be usable by users of your app.

This setup assumes that you have installed Mastodon from source. All four plug-ins are mandatory for your instance.

- [Accounts](https://github.com/patchwork-hub/accounts)  
  A Ruby on Rails plugin that adds custom account management, push notifications, and authentication overrides to Mastodon instance.

- [Content filters](https://github.com/patchwork-hub/content_filters)  
  A Ruby on Rails plugin that filters Mastodon timelines by defined keywords and hashtags.

- [Conversations](https://github.com/patchwork-hub/conversations)  
  A Ruby on Rails plugin that extends Mastodon conversations with custom API endpoints and mobile app functionality.

- [Posts](https://github.com/patchwork-hub/posts)  
  A Ruby on Rails plugin that enhances Mastodon’s posting features with customizable character limits, draft management, quote posts, and automatic ALT text generation.


1. Connect to your Mastodon instance's server, access the installation files and locate the Gemfile. Add the ruby gems below to the Gemfile:
```ruby
gem "accounts", git: "https://github.com/patchwork-hub/accounts/"
gem "content_filters", git: "https://github.com/patchwork-hub/content_filters"
gem "conversations", git: "https://github.com/patchwork-hub/conversations"
gem "posts", git: "https://github.com/patchwork-hub/posts"
```

2. Run the bundle command to install the gems:
```bash
$ bundle install
```

3. Run migration command:
```bash
$ bundle exec rails db:migrate
```

4. Run the gem setup command for the necessary setup:
```bash
bundle exec rake content_filters:install
```

6. Add below environment keys to your Mastodon instance:
```yaml
AUTO_FOLLOW_ENABLED=false
ALT_TEXT_ENABLED=false
BOOST_POST_ENABLED=false 
```

5. After that, restart your application to load the gems.