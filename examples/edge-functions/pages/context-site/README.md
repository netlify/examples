![Netlify examples](https://raw.githubusercontent.com/netlify/examples/main/netlify-badge-examples.png)

# Access Site Information from Edge Functions

Netlify Edge Functions give access to site information via `context.site`.

## Code example

Edge Functions are files held in the `netlify/edge-functions` directory.

```ts
import type { Context } from "@netlify/edge-functions";

export default async (request: Request, context: Context) => {
  return new Response(`Hello from ${context.site.name}!`);
};
```

- [Explore the code for this Edge Function](../../netlify/edge-functions/context-site.ts)

## View this example on the web

- https://edge-functions-examples.netlify.app/example/context-site

## Deploy to Netlify

You can deploy this and all the other examples in this repo as a site of your own to explore and experiment with, by
clicking this button.

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/netlify/examples/&create_from_path=examples/edge-functions/&utm_campaign=dx-examples&utm_source=edge-functions-examples&utm_medium=web&utm_content=Deploy%20Edge%20Functions%20Examples%20to%20Netlify)
