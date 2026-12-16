# DietSense · Coaching platform concept

DietSense began as a team concept for connecting clients with fitness and nutrition coaches. This checkout preserves the first React screen.

I explored the idea with Dandi Feng and Hannah Liu through Next 36 in Canada. The product question was how to help a potential client decide whether a coach's availability and approach suited their goals before making contact.

## What would bring a client back?

Imagine a client looking for a coach who can meet in the evening and work around a changing schedule. Before browsing a catalog, the client needs to know whether the platform can help express those constraints. The welcome screen is the first opportunity to make the next action obvious.

A quick design review can start from the navigation. Ask a first-time visitor where they would describe their goals and what information they would expect before contacting a coach. Record the first thing they point to. This is a proposed usability exercise.

## Implementation

The [root component](src/App.js) renders the [application bar](src/components/ButtonAppBar.js) and a welcome panel. [The package manifest](package.json) describes the frontend dependencies. The original proposal also mentioned Go and MongoDB.

Use a compatible React Scripts environment and run the client locally. The project has no committed dependency lockfile, so record the versions used if restoring the build.

## Run locally

```sh
npm install && npm start
```

## Prototype scope

The visible milestone is a branded welcome screen with navigation. The coaching marketplace, matching logic and backend are outside the committed implementation.

If the project resumes, a useful next milestone is a single fictional coach profile and a clear route back to the welcome screen. That would make navigation testable before introducing real client data.
