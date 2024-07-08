No one has asked me anything about this, I'm just anticipating some questions people may ask.


## Why do I have to host on Vercel?

You don't **have** to use Vercel for hosting if you don't want to. An alternative setup is to get a VPS, install the required tooling, and run the required `vercel` command to serve it, kinda like in development.

This project is tiny and Vercel allows small projects to be hosted for free.


## Why are the serverless API endpoints written in Go lang instead of JavaScript or TypeScript?

This project also serves as a proof-of-concept for how good/bad it would be to use Vercel's Go lang runtime. For back-end development, I prefer Kotlin, but Vercel doesn't have a runtime for Kotlin. They had one for Go and I like Go too, so I gave it a try.

Another option I was considering was writing the endpoints in Cloudflare Workers using the Rust WASM runtime. I would've had to build the back-end and front-end as separate repositories, or figure out how to deploy both Cloudflare Workers and Cloudflare Pages from a single repository.

Vercel, Netlify, and Cloudflare are some of the few services that allow you to sign up for free without a credit card and deploy small projects.


## Why do I have to deploy this? Can't I just login and set up a queue?

That would be nice, and [the first issue I opened is to add support for multi-tenancy](https://github.com/techygrrrl/queuerrr/issues/1). For now, if you want to use it, you'll need to deploy it and host it.
