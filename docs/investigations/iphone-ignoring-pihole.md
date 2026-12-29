[← Back to overview](../../README.md)

# The iPhone that ignored Pi-hole

My laptop worked right away. My iPhone scored 5% on an ad-blocking test, even though Pi-hole's log showed its requests being blocked.

| Theory | Test | Result |
|---|---|---|
| The phone wasn't using Pi-hole | Checked the query log | It was, and the requests were marked as blocked |
| Safari was showing a saved copy | Blocked a site the phone had never opened | It still loaded |
| iCloud Private Relay was going around it | Compared the phone's public IP with my laptop's | They matched, so probably not |
| The phone was switching to cellular | Turned cellular data off and tried again | The site finally failed to load |

## The cause

It was **Connectivity Assist**, an iOS 27 feature that uses cellular data when something won't load over Wi-Fi. When Pi-hole said no, the phone got the answer another way. After I turned it off in the Wi-Fi settings, the score went from 5% to 96%.

## What I took from it

Pi-hole's log was right that it had refused the request, but the page still loaded. A log shows what the server did, not what happened on the device, so I have to check both.
