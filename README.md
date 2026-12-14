# Tyrone Thomas CAD Portfolio

Static portfolio site for the Vercel deployment.

## Vercel Analytics

This site is plain HTML rather than a React/Next.js application, so it uses Vercel's browser script integration in `index.html`:

```html
<script>
  window.va = window.va || function () {
    (window.vaq = window.vaq || []).push(arguments);
  };
</script>
<script defer src="/_vercel/insights/script.js"></script>
```

The `@vercel/analytics` React package and `<Analytics />` component are intended for React/Next.js projects and are not required for this static site.
