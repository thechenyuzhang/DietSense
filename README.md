# DietSense · Can a client and a coach find a workable time?

At Next 36 in Canada, I worked with Dandi Feng and Hannah Liu on a marketplace concept connecting clients with personal trainers and nutritionists. For me, the useful design exercise was deciding how little information each side would need to decide whether to start a conversation.

[The React screen](src/App.js) welcomes the visitor. [The navigation bar](src/components/ButtonAppBar.js) places Login and Logout side by side. Neither button has an action attached. This is where the public prototype ends.

## The first match I would test

Suppose a client works changing shifts. Two coaches both advertise evening availability.

| Fictional profile | Can the client judge the fit? |
|---|---|
| “Available evenings” | A recurring weekly commitment could still be required. |
| “Tuesday or Thursday after 6, choose each week” | The client can compare two concrete times with the next shift schedule. |

The second profile asks a little more of the coach. I would test whether that extra detail lets the client choose a slot before asking either person to create an account. Matching, scheduling and a working backend remain open design work.

<details>
<summary>Open the welcome screen</summary>

```sh
npm install && npm start
```

Use a compatible React Scripts environment and record installed versions because this snapshot has no committed lockfile. See [package.json](package.json) for frontend dependencies. Go and MongoDB were part of the proposal. The welcome page runs as a React client.

</details>
