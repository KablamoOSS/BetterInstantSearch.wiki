Welcome to the Better Instant Search for Confluence wiki!

You can find some details on how to get started with Better Instant Search here.

## Installing

You can install Better Instant Search by search for "better instant search" in the Atlassian Marketplace. Look for the friendly Koala Image and click "Try it free" or "Buy it now" in the top right. Otherwise visit the following link to get started [Better Instant Search for Confluence](https://marketplace.atlassian.com/apps/1225034/better-instant-search-for-confluence?hosting=cloud&tab=overview)

After going though the install process you are ready to search!

## After Installing

Once Better Instant Search is installed you can access it though the App's dropdown, with the title "Better Search"

![Better Instant Search location](https://raw.githubusercontent.com/KablamoOSS/BetterInstantSearch/main/installed.png)

It will take minute or so for Better Instant Search to be allowed to index your content from Confluence but once it starts you will be able to start searching. When finished it will re-index every hour to remain in sync with your Confluence install.

## Searching

Searching is a matter of typing a single or multiple characters. You can search for any portion of a term. For example a search for

`.168.`

Will match pages which list IP addresses such as `192.168.0.100`. You could also search for `luence` to find `confluence`. You can also filter down your search results by time, space or type if you require. Click the filter and the updated results will apply instantly.

![Example usage](https://github.com/KablamoOSS/BetterInstantSearch/raw/main/usage.gif)

### Regular Expressions

You can perform RE2 type regular expressions against your content. This can be useful when performing security scans against your content. To perform a regular expression search wrap it in `/` characters. For example

`/[cb]at/`

Will search for both cat or bat in your content.

To test your regular expressions the following site is very helpful [regex101](https://regex101.com) and be sure to select FLAVOR -> Golang to get the RE2 engine.

An example regular expression that looks for AWS AKIA keys is `/AKIA[a-z0-9A-Z]{16}/`

![Regular Expression Search](https://raw.githubusercontent.com/KablamoOSS/BetterInstantSearch/main/regex.png)