# RTDM Web Integration Kit

Historical browser demo showing how a website could request and display decisions from SAS Real-Time Decision Manager.

## Contents

- Landing, login, and example content pages
- `js/rtdm-integration-0.8.js` integration helper
- jQuery-based UI and lightbox assets
- Example images and styles

## Historical usage

Serve the files from a web server and configure the integration helper for the intended RTDM endpoint and event contract. The original external decision service is not included in this repository.

## Security and compatibility

The project uses obsolete browser libraries and an old product integration model. Do not use it with real customer data or production services without reviewing authentication, transport security, cross-origin behavior, input handling, and current SAS APIs.

## Status

Unmaintained demonstration from 2015.
