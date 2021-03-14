The visual appearance of the privacy notice can be easily customized using the settings page in WordPress. For advanced customization, you can either include your own stylesheet in a (child) theme or use CSS Variables ([custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)). This makes Customization without overriding styles in the CSS cascade or - even worse - using `!important`.

Here are all variables you can customize out of the box. All are set for the `.coofiefox` class selector.

```
.cookiefox{
    --cookiefox--color-primary: #000000;
    --cookiefox--color-secondary: #666666;
    --cookiefox--color-accent: #60B665;
    --cookiefox--background: #ffffff;
    --cookiefox--font-family: inherit;
    --cookiefox--font-size: 16px;
    --cookiefox--font-size-mobile: 14px;
    --cookiefox--line-height: 1.5;
    --cookiefox__notice--box-shadow: 0px 0px 15px rgba(0,0,0,0.1);
    --cookiefox__modal--border-radius: 10px;
    --cookiefox__title--font-size: 1.3125em;
    --cookiefox__title--font-weight: bold;
    --cookiefox__text--font-size: 1em;
    --cookiefox__text--font-weight: normal;
    --cookiefox__button--font-size: 1.0625em;
    --cookiefox__button--font-weight: normal;
    --cookiefox__button--text-transform: none;
    --cookiefox__button--border-radius: 5px;
    --cookiefox__footer--background: rgba(0,0,0,0.025);
    --cookiefox__footer--color-border: rgba(0,0,0,0.05);
    --cookiefox__embed--background: #f0f0f0;
    --cookiefox__embed--border-color: #e8e8e8;
}
```

