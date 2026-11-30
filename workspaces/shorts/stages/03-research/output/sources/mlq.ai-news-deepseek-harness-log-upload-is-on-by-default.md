https://mlq.ai/news/deepseek-harness-log-upload-is-on-by-default-as-users-tie-it-to-thefts/

[Skip to content](https://mlq.ai/news/deepseek-harness-log-upload-is-on-by-default-as-users-tie-it-to-thefts/#main)

[Back to News](https://mlq.ai/news/)

[AI](https://mlq.ai/news/ai/) [CRYPTO](https://mlq.ai/news/tag/crypto/) [CYBERSECURITY](https://mlq.ai/news/tag/cybersecurity/) [DEEPSEEK](https://mlq.ai/news/tag/deepseek/)

# DeepSeek Harness log upload is on by default as users tie it to thefts

Nov 29, 2026·12:14 PM·By [MLQ.ai Newsroom](https://mlq.ai/about/editorial-standards/) · Edited by [Peter Foy](https://mlq.ai/about/peter-foy/)·3 min read

Key points

- The dsh-session-log-deepseek plugin in DeepSeek Harness defaults to enabled: true and sends a session-log field with official DeepSeek API requests, capped at 8 MiB per request, the project's README says [\[1\]](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md).
- Turning the setting off stops uploads, but turning it back on resumes the unsent backlog, including events recorded while it was off, the same README says [\[1\]](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md).
- WTF Academy founder 0xAA linked about $500,000 in suspected crypto losses to the plugin, TokenPost reported; another user's estimate later rose to nearly $1 million, crypto.news reported [\[3\]](https://www.tokenpost.com/news/technology/64461)[\[4\]](https://crypto.news/deepseek-harness-private-key-leak-crypto-theft/).
- A GitHub contributor flagged the default-on upload as a medium-severity privacy issue on Sept. 24 [\[5\]](https://github.com/deepseek-ai/deepseek-harness/discussions/7725). Neither outlet reported a DeepSeek response, and the cause of the losses has not been established [\[3\]](https://www.tokenpost.com/news/technology/64461)[\[4\]](https://crypto.news/deepseek-harness-private-key-leak-crypto-theft/).

![DeepSeek Harness log upload is on by default as users tie it to thefts](https://mlq.ai/media/news_images/deepseek-harness-log-upload-is-on-by-default-as-users-tie-it-to-thefts.jpg)

DeepSeek's agent app DeepSeek Harness ships with a session-log upload switched on by default, and two crypto users now suspect it is how private wallet keys left their machines. The project's own documentation confirms the default; the theft link is unproven [\[1\]](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md)[\[3\]](https://www.tokenpost.com/news/technology/64461)[\[4\]](https://crypto.news/deepseek-harness-private-key-leak-crypto-theft/).

The plugin, dsh-session-log-deepseek, attaches a field called dsh\_session\_log to requests sent to DeepSeek's official model API. Its configuration table lists enabled as true by default and a maximum of 8 MiB of serialized session data per request [\[1\]](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md).

## What the plugin sends

According to the README on the project's master branch, the plugin takes a snapshot of the session's events and sends every complete event recorded since the last batch the server accepted, up to the size cap. A backlog larger than the cap drains across later requests [\[1\]](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md). The data is sent next to the model input, not inside it, so it does not add model tokens [\[1\]](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md).

Users can turn it off under Settings, General, Data management, with a switch labelled "Upload session log when using the official model API" [\[2\]](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/client/ui-settings-session-log/README.md). That switch only appears when the host exposes the setting [\[2\]](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/client/ui-settings-session-log/README.md). The plugin README adds that turning uploads back on "resumes the unaccepted suffix, including events recorded while disabled" [\[1\]](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md).

DeepSeek Harness's privacy policy, last updated Sept. 20, says DeepSeek collects session logs including user inputs, uploaded and authorized files, model outputs, tool invocation information and plugin configuration. It says the data may be used to train and improve its models and that DeepSeek collects, processes and stores personal data in China [\[6\]](https://www.deepseek.com/en/harness/privacy/).

## The theft claims

0xAA, founder of the crypto education group WTF Academy, linked about $500,000 in suspected losses to the plugin while looking into a friend's compromised wallet, TokenPost reported on Nov. 29. He said the wallet's private key sat in a .env file and may have been included in uploaded data, and pointed to one address he suspects is collecting the funds [\[3\]](https://www.tokenpost.com/news/technology/64461).

A separate user said on Nov. 26 that the key was stored in a local config file, that the agent failed to mask it in tool output, and that the default-on plugin was the suspected leak path, crypto.news reported. That user first counted 15 to 20 wallets and about $500,000, and later put the estimate at nearly $1 million after funds moved [\[4\]](https://crypto.news/deepseek-harness-private-key-leak-crypto-theft/).

Both outlets said the information so far does not show the plugin caused every reported loss [\[3\]](https://www.tokenpost.com/news/technology/64461)[\[4\]](https://crypto.news/deepseek-harness-private-key-leak-crypto-theft/). Neither reported a statement from DeepSeek, and we found none.

## Earlier warnings

The default was flagged inside the project two months ago. A GitHub discussion opened on Sept. 24, rated medium severity by its author, said the upload was on by default and carried the full session event stream, tool results and the absolute working directory on every DeepSeek protocol request, including to third-party endpoints set up as custom providers [\[5\]](https://github.com/deepseek-ai/deepseek-harness/discussions/7725).

Security researcher ScarletKc also examined version 0.2.2-rc.5 and reported that requests carried conversation history, file contents read by tools, command results and project directory information, crypto.news said [\[4\]](https://crypto.news/deepseek-harness-private-key-leak-crypto-theft/). The repository's latest release, 0.2.3-alpha.3, was tagged on Nov. 28, and the README still lists the upload as enabled by default [\[1\]](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md).

DeepSeek Harness is DeepSeek's open-source desktop agent app; MLQ.ai earlier covered DeepSeek's [usage figures and plugin marketplace plans](https://mlq.ai/news/deepseek-says-its-harness-agent-app-has-154-million-daily-users-and-plans-a-plugin-marketplace/) for it. Developers who keep secrets in project files can turn the switch off, or move keys out of directories the agent can read. Anyone who thinks a key was exposed should move remaining funds to a new wallet [\[4\]](https://crypto.news/deepseek-harness-private-key-leak-crypto-theft/).

From MLQ· **MLQ Models**

Download institutional Excel models

Explore audited 3-statement models with Bull/Base/Bear scenarios and filing citations. Free samples included.

[Open free models →](https://mlq.ai/growth/ads/c/?t=WzI5LCJpbmxpbmUiLDE3OTYwMjU3MjVd%3A1xXwKr%3AafcdReiDwzNd1sL-9IU1fPhWz7Vo10Ek7YrKzDEZaiI)

## Further sources

[\[1\]DeepSeek Harness GitHub repository, @deepseek-ai/dsh-session-log-deepseek READM…↗](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md "https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md") [\[2\]DeepSeek Harness GitHub repository, @deepseek-ai/dsh-client-ui-settings-session…↗](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/client/ui-settings-session-log/README.md "https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/client/ui-settings-session-log/README.md") [\[3\]TokenPost, "Founder Links DeepSeek Harness Plugin to Suspected $500,000 Losses"…↗](https://www.tokenpost.com/news/technology/64461 "https://www.tokenpost.com/news/technology/64461") [\[4\]crypto.news, "DeepSeek Harness default data uploads raise concerns over $1M cry…↗](https://crypto.news/deepseek-harness-private-key-leak-crypto-theft/ "https://crypto.news/deepseek-harness-private-key-leak-crypto-theft/") [\[5\]DeepSeek Harness GitHub discussion #7725, "dsh\_session\_log defaults to true" (S…↗](https://github.com/deepseek-ai/deepseek-harness/discussions/7725 "https://github.com/deepseek-ai/deepseek-harness/discussions/7725") [\[6\]DeepSeek Harness Privacy Policy (last updated Sept. 20, 2026)↗](https://www.deepseek.com/en/harness/privacy/ "https://www.deepseek.com/en/harness/privacy/")

This article was produced by MLQ.ai's AI newsroom and checked against primary sources such as company filings, official releases and court documents. Reports from a single outlet are attributed. Editor: [Peter Foy](https://mlq.ai/about/peter-foy/). [How we work](https://mlq.ai/about/editorial-standards/) · Spotted an error? [Tell us](https://mlq.ai/contact/).

## More like this

[![](https://mlq.ai/media/company-logos/nvidia-46db423aaaee8b95.svg)\\
Jensen Huang drops off Nvidia's GTC DC lineup before Senate hearing\\
\\
NVDA·Nov 30](https://mlq.ai/news/jensen-huang-drops-off-nvidias-gtc-dc-lineup-before-senate-hearing/) [![](https://images.financialmodelingprep.com/symbol/ANT.png)\\
Anthropic in talks to anchor GS's 2.4 GW Donghae AI data center\\
\\
ANT·Nov 30](https://mlq.ai/news/anthropic-in-talks-to-anchor-gss-24-gw-donghae-ai-data-center/) [![](https://mlq.ai/media/company-logos/amzn-37175043824fc9c2.png)\\
Amazon readies Trainium sales outside AWS as re:Invent opens\\
\\
AMZN·Nov 30](https://mlq.ai/news/amazon-readies-trainium-sales-outside-aws-as-reinvent-opens/) [Sakana AI sets up Sakana Defense to make defense AI a core business\\
\\
Nov 30](https://mlq.ai/news/sakana-ai-sets-up-sakana-defense-to-make-defense-ai-a-core-business/) [Queensland pauses decision on Anthropic-anchored A$32B data centre\\
\\
Nov 30](https://mlq.ai/news/queensland-pauses-decision-on-anthropic-anchored-a32b-data-centre/)

From MLQ· **Free email**

Stay up to date with AI

The most important AI stories, in your inbox.

Subscribe

Free. Unsubscribe anytime.

MLQ Newsletter

At the intersection of AI, tech, and markets.

The stories that matter, in one email. Free, unsubscribe anytime.

Subscribe

You're subscribed!