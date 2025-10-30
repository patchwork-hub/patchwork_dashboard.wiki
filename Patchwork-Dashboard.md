## Overview

[Jump to installation guide](https://github.com/patchwork-hub/patchwork_dashboard/wiki/Patchwork-Dashboard#installation-guide)

The dashboard makes it easier to manage your Mastodon instance, and gives you more control. It also enhances the experience of users on your server by bringing additional features.

## Dashboard features
**Opt users in to search**

By default, Mastodon users have to opt-in to allowing their profile and public posts to be indexed during searches. Patchwork enables the admin to choose whether all new users are opted-in to Search when they join. Users can always opt out if they choose.

**Custom post length**

Choose the maximum number of characters you want a post to be.

**Auto-Bluesky bridge**

Automatically bridge new users to Bluesky via Bridgy Fed. Users can always opt out if they choose. Please note, bridging takes place two weeks after the account has been created.

**Spam block**

Block spam posts arriving on your server from the federated network. Filters identify keywords or phrases associated with spam in a post. Create your own list for customised filters.

**Content filters**

Block harmful content arriving on your server from the federated network. Filters identify keywords or phrases in lists of words for specific harms eg. NSFW, Hate speech etc. Each list can be toggled on or off. Create your own list for customised filters.

**Customise email branding**

Replace the Mastodon logo in automatic emails with your own. This feature allows you to add your own header image, footer image and accent colour.

## Installation guide
You can install Patchwork from source-code or using a Docker image. To install from source-code, please see the instructions on below. To install Patchwork using a Docker image, please use the guides [here](https://github.com/patchwork-hub/patchwork_dashboard/blob/main/DOCKER_INSTALLATION_BASIC_FLAVOR.md).

### 1.1 Project setup

**Pre-requisites**
* Up & running a Mastodon instance
* Ruby v3.3.0

1. Download Patchwork Dashboard repository:  

    Download the latest release of Patchwork Dashboard Basic from [here](https://github.com/patchwork-hub/patchwork_dashboard/releases/tag/v1.0.0-basic).   

2. Create .env file by copying the .env.sample file:

```bash
cp .env.sample .env
```

3. Read the comments mentioned in the ENV file thoroughly and configure the environment accordingly.

4. Install the gems:
```bash
bundle install
```

5. Run database migrations:
```bash
bundle exec rails db:migrate
```

6. Import required data and create a master admin account:
```bash
bundle exec rails db:seed
```

7. Start your server(change the port number according to your need):
```bash
bundle exec rails s -p 3002
```

### 1.2 Activate Patchwork Dashboard
To fully activate your Patchwork Dashboard, add an API key by following below steps:
1. Generate an API key
    1. Go to [Patchwork Hub](https://hub.patchwork.online/), register a new account and verify it.
    2. Once you have verified it, generate an API key on the landing page of the Patchwork Hub.

2. Add the generated API key in your Patchwork Dashboard
   1. Login to your Patchwork Dashboard with the master admin account.
   2. On the left-side menu, click the "API key".
   3. In the API key page, add the Key and Secret values generated from the Patchwork Hub.
   4. After entering the credential, the Patchwork Dashboard is fully activated.

### 1.3 Plug-ins installation
In order to enable The Newsmast Foundation's apps to work, you need to install the following plug-ins in your Mastodon instance as required to deliver the associated features in the app. This is an essential step to deliver these features to your users. The version of the app you install needs to be matched to these Gems, to ensure that the app works as expected.

This setup assumes that you have installed Mastodon from source.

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
