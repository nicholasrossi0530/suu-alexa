# Thunderbird Dining (suu-alexa)

An Amazon Alexa skill that read out the day's meals at the Southern Utah University dining hall. "Alexa, ask Thunderbird Dining what's for lunch."

Built in April and May 2017 by Nick Rossi as a student project while studying Computer Science at SUU. It was published to the Alexa Skills Store and placed in the top 12 of 58 entries in a MindSumo Alexa skill contest.

## Status: retired (archived December 2026)

The skill was removed from the Alexa Skills Store in December 2026, and this repository is archived as a historical artifact. It is no longer maintained and will not run as-is today.

## How it worked

- **Platform:** the original Alexa Skills Kit SDK for Node.js (`alexa-sdk` v1), deployed by hand to AWS Lambda as a zip bundle (`index.zip` / `Archive.zip`).
- **Data:** menus came from the Dine On Campus JSON API that powered SUU's dining menus at the time, filtered by meal (breakfast, lunch, dinner) and dietary restriction (vegetarian, vegan).
- **Code:** a single `index.js` handler with intents for meals and restrictions.

## Why it no longer works

- `alexa-sdk` v1 was deprecated in 2018 in favor of `ask-sdk` v2, and the Node.js Lambda runtimes it targeted have been retired.
- The 2017 Dine On Campus endpoint is no longer reachable for scripted requests.
- Known bugs from the original submission: the date was pinned for the contest demo, every response ended the session, conversation state was stored at module level, and the dietary filter did not work as intended.

## If you want to build the 2026 version

A campus dining assistant is still a good, well-sized project: find a supported data source (ideally an official feed from campus dining), design the voice or chat experience, deploy it serverless, and test it. SUU CS students interested in taking this on as a project are welcome to reach out.
