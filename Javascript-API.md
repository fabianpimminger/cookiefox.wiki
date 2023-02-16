# Functions

## Open Privacy Notice

Opens the cookie notice (modal or banner)

`cookiefox.api.show()`

### Example Usage

`<a href="javascript:void(0)" onclick="cookiefox.api.show()">Open Privacy Settings</a>`


<br />


## Get Consent

Returns the user consent as an object of categories (category consent mode) or a boolean value (single consent mode). Can also be `null` if consent is not yet initialized

`cookiefox.api.getConsent()`

### Example Usage

`let consent = cookiefox.api.getConsent()`

### Example Return

`categories: {functional: true, statistics: true, marketing: true, external-media: true}`

<br />

# Events

## Init

`cookiefox:init`

### Example Usage

`document.addEventListener("cookiefox:init", function(){ console.log("Cookiefox Initialized"); });`


<br />

## Consent Changed

`cookiefox:consent-changed`

### Example Usage

`document.addEventListener("cookiefox:consent-changed", function(e){ console.log("Cookiefox Consent Changed", e.detail); });`
