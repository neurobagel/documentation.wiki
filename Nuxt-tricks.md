## Injecting HTML head attributes

`<head>` is the default place for some things like meta tags, 
but also for linking external js scripts, for example from 
a CDN. In Nuxt, we can inject e.g. a JS script from a CND into
the `<head>` tag of all attributes using the `nuxt.config.js` file:

```js
head: {
    title: 'My Tool name',
    script: [
      {
        src: 'https://my.cdn.com/happyscript',
      },
    ],
```

[See the official docs here](https://v2.nuxt.com/docs/configuration-glossary/configuration-head/)