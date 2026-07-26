# Privacy Policy — YouTube Story Studio

**Effective date:** 2026-07-25
**Last updated:** 2026-07-25

## 1. What this software is

YouTube Story Studio ("the Software") is a personal, single-operator tool that runs locally on
its owner's own computer. It is used by one person — its owner — to upload videos that person
produced to YouTube channels that person controls.

The Software is **not** a public service. It has no accounts, no sign-up, no server, no website
and no users other than its owner. It is not distributed to, offered to, or operated on behalf
of anyone else.

Throughout this policy, "you" means the owner and sole operator of the Software, who is the only
person whose information it ever touches.

## 2. The Software uses YouTube API Services

**The Software uses YouTube API Services.**

By using the Software you are also bound by:

- the [YouTube Terms of Service](https://www.youtube.com/t/terms), and
- the [Google Privacy Policy](http://www.google.com/policies/privacy).

## 3. What information the Software accesses

When you authorise it, the Software accesses your own Google account through Google's OAuth 2.0
flow, using the narrowest scope needed to upload a video to your own channel.

Through that authorisation the Software accesses:

- an **OAuth access token and refresh token** issued by Google for your account;
- the **YouTube channel** associated with that account, in order to upload to it;
- the **API response** returned by each upload — principally the video ID, its processing status
  and its privacy status.

The Software does **not** access, request or collect: your password (Google's OAuth flow never
discloses it), your contacts, your browsing history, your location, your viewing history,
biometric or facial data, health data, financial data, demographic attributes, or any
information belonging to any other YouTube user, viewer, channel or creator.

The Software does **not** read, search, harvest, index or store other people's YouTube content,
comments, subscriber lists or analytics.

## 4. What the Software stores, and where

Everything the Software stores is stored **locally, on your own computer**. Nothing is
transmitted to the developer, and there is no server, database or cloud service operated by or
for the Software.

| Stored | Where | Why |
|---|---|---|
| OAuth access and refresh tokens | a local credentials file on your machine | so an upload can run without re-authorising every time |
| Video IDs, upload status, privacy status, timestamps | local project records on your machine | so a failed upload can be retried rather than silently dropped, and so the same video is never uploaded twice |
| The video files and metadata you produced | local project folders on your machine | they are your own work product |

The Software keeps these files for as long as you keep them. There is no retention schedule
imposed by the Software because there is no system for it to be retained on: deleting the local
files deletes the data completely and immediately.

## 5. How the information is used, processed and shared

The information described in section 3 is used for exactly one purpose: **authenticating to the
YouTube Data API and uploading your own videos to your own channels.**

It is not used for profiling, advertising, analytics, model training, resale or any secondary
purpose.

**The Software shares this information with no one.** The only party it transmits anything to is
Google/YouTube itself, as an unavoidable part of performing the upload you requested. There are
no third-party processors, no subcontractors, no analytics providers and no data brokers.

## 6. Third-party content, advertising and cookies

The Software **does not** serve advertising, does not display third-party content, and does not
allow any third party to collect information through it.

The Software is a locally run command-line tool with no web interface. It **does not** use
cookies, web beacons, local storage, device fingerprinting, advertising identifiers or any
similar technology to collect data from a device.

## 7. Revoking access

You can revoke the Software's access to your Google account at any time, independently of the
Software, at:

**https://security.google.com/settings/security/permissions**

Revoking access immediately and permanently prevents the Software from uploading to your channel
or reading anything from your account. Any tokens already stored locally stop working. You can
delete the local credentials file at the same time to remove them entirely.

## 8. Deleting your data

Because all stored data is local, you delete it by deleting the files — the credentials file for
tokens, and the project folders for upload records. No request to anyone is required, and there
is no copy held elsewhere.

If you nonetheless wish to make a deletion request, contact the address in section 10. Any such
request will be actioned within 30 days.

## 9. Children

The Software is not directed at children and is not usable by anyone other than its owner. It
knowingly collects no information from anyone, of any age.

## 10. Contact

Questions about this policy or about the Software's privacy practices:

**peculiarpast.official@gmail.com**

## 11. Changes to this policy

If this policy changes, the revised version will be published at this address with an updated
"last updated" date. Because the Software has a single user, material changes will be apparent
to that user directly.
