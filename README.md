# Vis3 for Vue

Put the Kavimo Vis3 video player in a Vue app with a single component.

- Vue 2.6, Vue 2.7 and Vue 3
- Plays videos and live streams, with the live's chat
- Safe with server-side rendering (e.g. Nuxt)
- Plays signed, one-time links from the Kavimo API
- Cleans up after itself: when the component unmounts, the player stops downloading and is removed


## Installation

```bash
npm install @kavimo-tehran/vis3-vue
```

`vue` is a peer dependency: the component uses the Vue your app already has.


## Quick start

```vue
<script setup>
import Vis3 from '@kavimo-tehran/vis3-vue'
</script>

<template>
  <Vis3 domainName="stream.domain.com" ID="xxxxxxxxxxxx" />
</template>
```

- `domainName` is your Kavimo stream domain, without `https://`
- `ID` is the ID of the video. For a live, add `live`: see [Live stream](#live-stream)

To play a signed, one-time link from the API instead, see [One-time link from the API](#one-time-link-from-the-api).


## Examples

### Vue 3 (or Vue 2.7): `<script setup>`

```vue
<script setup>
import Vis3 from '@kavimo-tehran/vis3-vue'

const handleLoad = (media) => {
  console.log('Player is ready', media.api.get.Title())
}
</script>

<template>
  <main>
    <h1>My course</h1>
    <Vis3 domainName="stream.domain.com" ID="xxxxxxxxxxxx" :onLoad="handleLoad" />
  </main>
</template>
```

### Vue 2: Options API

```vue
<template>
  <main>
    <h1>My course</h1>
    <Vis3 domainName="stream.domain.com" ID="xxxxxxxxxxxx" :onLoad="handleLoad" />
  </main>
</template>

<script>
import Vis3 from '@kavimo-tehran/vis3-vue'

export default {
  components: { Vis3 },
  methods: {
    handleLoad(media) {
      console.log('Player is ready', media.api.get.Title())
    }
  }
}
</script>
```

### Autoplay

```vue
<Vis3 domainName="stream.domain.com" ID="xxxxxxxxxxxx" autoplay />
```

Browsers may block autoplay with sound until the viewer has interacted with the page.

### Start muted

```vue
<Vis3 domainName="stream.domain.com" ID="xxxxxxxxxxxx" autoplay mute />
```

The player starts without sound, and the viewer turns it on with the volume button. It works for a live too. The button has to be there: when the volume control, or all the controls, are off in the settings of the video or the live, `mute` has no effect.

### Player size

```vue
<!-- A preset -->
<Vis3 domainName="stream.domain.com" ID="xxxxxxxxxxxx" size="portrait" />

<!-- A resolution -->
<Vis3 domainName="stream.domain.com" ID="xxxxxxxxxxxx" size="1280x720" />
```

### Control the player with your own buttons

Keep `media.api` from `onLoad`, then call it whenever you need:

```vue
<script setup>
import Vis3 from '@kavimo-tehran/vis3-vue'

let player = null
const handleLoad = (media) => { player = media.api }
</script>

<template>
  <Vis3 domainName="stream.domain.com" ID="xxxxxxxxxxxx" :onLoad="handleLoad" />

  <button @click="player?.actions.Play()">Play</button>
  <button @click="player?.actions.Pause()">Pause</button>
  <button @click="player?.actions.Seek(60)">Jump to 1:00</button>
</template>
```

### Listen to playback events

```js
const handleLoad = (media) => {
  const api = media.api

  api.events.OnPlay(() => console.log('Playing'))
  api.events.OnPause(() => console.log('Paused'))
  api.events.OnEnded(() => console.log('Finished'))

  api.events.OnTimeupdate(() => {
    console.log('Now at second', api.get.CurrentTime())
  })
}
```

### Save the viewer's progress

```js
const handleLoad = (media) => {
  const api = media.api

  api.events.OnEnded(() => {
    fetch('/api/progress', {
      method: 'POST',
      body: JSON.stringify({ video: api.get.ID(), done: true }),
    })
  })
}
```

### Show another video

The props are read when the component mounts. Give it a `key`, so it rebuilds when the video changes:

```vue
<script setup>
import { ref } from 'vue'
import Vis3 from '@kavimo-tehran/vis3-vue'

const videoID = ref('xxxxxxxxxxxx')
</script>

<template>
  <Vis3 :key="videoID" :ID="videoID" domainName="stream.domain.com" />
  <button @click="videoID = 'yyyyyyyyyyyy'">Next lesson</button>
</template>
```

### Live stream

Add `live` when `ID` is the ID of a live:

```vue
<Vis3 domainName="stream.domain.com" ID="xxxxxxxxxxxx" live />
```

The player shows when the live starts, plays by itself once it is on air, and carries its chat. A few things differ from a video:

- `autoplay` has no effect: a live always plays by itself.
- `get.Duration()` returns `undefined`.
- `Seek`, `Forward` and `Rewind` work only when the live has DVR.
- Don't rely on `OnEnded` for the end of the broadcast.

The chat asks viewers for a name. If the viewer is signed in to your site, name them in `onLoad` and the chat asks nothing:

```vue
<script setup>
import Vis3 from '@kavimo-tehran/vis3-vue'

const props = defineProps({ user: Object })

const handleLoad = (media) => {
  media.api.SetViewer({ id: props.user.id, name: props.user.name })
}
</script>

<template>
  <Vis3 domainName="stream.domain.com" ID="xxxxxxxxxxxx" live :onLoad="handleLoad" />
</template>
```

To play a live by a signed link, pass it to `url`, without `live`: see [One-time link from the API](#one-time-link-from-the-api).

### One-time link from the API

Instead of `domainName` and `ID`, give `url` a signed embed link from the Kavimo API: `POST /medias/secure-embeds` (or `/lives/secure-embeds` for a live) returns it in `result.embeds.script.src`. By default it works only once, so a copied link plays nothing. When `url` is set, `domainName` and `ID` are ignored.

Ask for the link on your server, since the request carries your API token, which must never reach the browser:

```js
// server/api/embed-link.post.js (Nuxt; any backend works the same way)
export default defineEventHandler(async (event) => {
  const { id } = await readBody(event)
  // Check here that the signed-in viewer may watch this video

  const res = await fetch(`https://${process.env.KAVIMO_API_DOMAIN}/medias/secure-embeds`, {
    method: 'POST',
    headers: {
      Authorization: `Bearer ${process.env.KAVIMO_API_TOKEN}`,
      'Content-Type': 'application/x-www-form-urlencoded',
    },
    body: new URLSearchParams({ id }),
  })
  const data = await res.json()

  return { url: data.result.embeds.script.src }
})
```

Then fetch a new link each time the player is shown, and pass it to `url`:

```vue
<!-- SecurePlayer.vue -->
<script setup>
import { ref, onMounted } from 'vue'
import Vis3 from '@kavimo-tehran/vis3-vue'

const props = defineProps({ videoID: String })
const url = ref(null)

onMounted(async () => {
  const res = await fetch('/api/embed-link', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ id: props.videoID }),
  })
  url.value = (await res.json()).url
})
</script>

<template>
  <Vis3 v-if="url" :url="url" />
</template>
```

To show another video, give it a `key`: `<SecurePlayer :key="videoID" :videoID="videoID" />`.

A one-time link builds the player once. The props are read when `<Vis3 />` mounts, and each mount needs a link that has not been used yet:

- Fetch the link in the component that shows the player, as above, so that every mount gets its own. Don't keep it in a store or a cache, or render it into a page that is cached or prerendered: whoever comes next would get a used link.
- To play a new link in the same `<Vis3 />`, give it `:key="url"` so it rebuilds.
- The link also expires (24 hours by default, set with `--expire-time-link`), so ask for it just before showing the player.

### Watermark (DRM text)

Show the viewer's details over the video, so a screen recording can be traced back. There are two ways.

**In the address (recommended).** Add `drmtext_options` to the link on your server, where you know who the viewer is. The watermark is set before the player loads, and no JavaScript is needed. The value is the options as JSON, encoded in base64, then URL-encoded. In the route of [One-time link from the API](#one-time-link-from-the-api), replace the last line with:

```js
  // The viewer comes from your session, never from the request body
  const viewer = await getViewer(event) // your own code

  const options = {
    text: [viewer.email, viewer.phone],
    time: 4,
    color: '#FFFFFF',
    fontSize: '15px',
    opacity: 0.4,
  }
  const drmtext = encodeURIComponent(Buffer.from(JSON.stringify(options)).toString('base64'))

  return { url: `${data.result.embeds.script.src}?drmtext_options=${drmtext}` }
```

The component stays `<Vis3 :url="url" />`, and adds its own parameters after `drmtext_options`.

- `Buffer` encodes the text as UTF-8, so a watermark in any language, Persian too, shows correctly. Don't use `btoa()` on its own: it fails on non-Latin text.
- When the address has `drmtext_options`, the address wins: `api.DRMText()` is ignored and returns `false`.
- This works without a signed link too: `url` can be the plain embed address, e.g. `https://stream.domain.com/xxxxxxxxxxxx/embed?drmtext_options=...`.

**With the player API.** Call `api.DRMText()` once, in `onLoad`:

```js
const handleLoad = (media) => {
  media.api.DRMText({
    text: ['user@example.com', '09123456789'],
    time: '2.5',        // seconds between moves (optional)
    color: '#FFFFFF',   // (optional)
    fontSize: '13px',   // px or % (optional)
    fontStyle: 'bold',  // normal, bold or italic (optional)
    fontName: 'arial',  // (optional)
    opacity: '0.4',     // (optional)
  })
}
```

- The watermark is written once. The first call sets it and returns `true`. Any later call, from your code or from anything else on the page, is ignored and returns `false`.
- To show another watermark, for example after another user signs in, rebuild the player with a new `:key`.


## Props

| Prop         | Type     | Required     | Description                                              |
| ------------ | -------- | ------------ | -------------------------------------------------------- |
| `domainName` | String   | Unless `url` | Your stream domain, e.g. `stream.domain.com`             |
| `ID`         | String   | Unless `url` | The ID of the video or the live                          |
| `live`       | Boolean  | No           | Set it when `ID` is the ID of a live. Not needed with `url`. See [Live stream](#live-stream) |
| `url`        | String   | No           | An embed address to load instead of the one built from `domainName` and `ID`, usually a signed link from the API (`script.src`). It may carry its own parameters, such as `drmtext_options`. See [One-time link from the API](#one-time-link-from-the-api) |
| `onLoad`     | Function | No           | Called once the player is ready, with the `media` object |
| `autoplay`   | Boolean  | No           | Start playing as soon as the player is ready             |
| `mute`       | Boolean  | No           | Start without sound. See [Start muted](#start-muted)     |
| `size`       | String   | No           | A preset like `"portrait"` or a resolution like `"1280x720"` |


## The `media` object

`onLoad` receives `media`. Everything you can do with the player is on `media.api`.

### `api.get`: read information

| Method              | Returns                      |
| ------------------- | ---------------------------- |
| `get.ID()`          | The video ID                 |
| `get.Title()`       | The video title              |
| `get.Duration()`    | Length, in seconds           |
| `get.CurrentTime()` | Current position, in seconds |

### `api.is`: check the state

| Method            | Returns                    |
| ----------------- | -------------------------- |
| `is.Play()`       | `true` while playing       |
| `is.Pause()`      | `true` while paused        |
| `is.Mute()`       | `true` while muted         |
| `is.Fullscreen()` | `true` while in fullscreen |

### `api.actions`: control playback

| Method                     | Does                                           |
| -------------------------- | ---------------------------------------------- |
| `actions.Play()`           | Plays                                          |
| `actions.Pause()`          | Pauses                                         |
| `actions.Seek(seconds)`    | Jumps to a position                            |
| `actions.Forward(seconds)` | Goes forward (5 seconds if you leave it out)   |
| `actions.Rewind(seconds)`  | Goes back (5 seconds if you leave it out)      |
| `actions.Destroy()`        | Removes the player and stops all its downloads |

You don't need `Destroy()` with `<Vis3 />`: unmounting the component already does it.

### `api.events`: listen to playback

| Method                    | Your function runs when…                       |
| ------------------------- | ---------------------------------------------- |
| `events.OnPlay(fn)`       | Playback starts or resumes                     |
| `events.OnPause(fn)`      | Playback pauses                                |
| `events.OnEnded(fn)`      | The video reaches the end                      |
| `events.OnTimeupdate(fn)` | The position changes; read `get.CurrentTime()` |

### `api.SetViewer({ id, name })`: name the viewer in a live's chat

The chat writes under this name and asks none. Only the first valid call counts: it returns `true`, any later one `false`. For another viewer, rebuild the player with a new `:key`.

### `api.DRMText(options)`: watermark

| Option      | Example                | Description                      |
| ----------- | ---------------------- | -------------------------------- |
| `text`      | `['user@example.com']` | Lines of text to show (required) |
| `time`      | `'2.5'`                | Seconds between moves            |
| `color`     | `'#FFFFFF'`            | Text color                       |
| `fontSize`  | `'13px'`               | Size in px or %                  |
| `fontStyle` | `'bold'`               | `normal`, `bold` or `italic`     |
| `fontName`  | `'arial'`              | Font family                      |
| `opacity`   | `'0.4'`                | From `0` to `1`                  |


## Good to know

- **Unmounting** removes the player (`beforeDestroy` in Vue 2, `beforeUnmount` in Vue 3): it stops downloading and leaves nothing behind. No cleanup code is needed.
- **`<keep-alive>` / `<KeepAlive>`**: a cached component is not unmounted, so the player is kept. While it is off the page a video downloads nothing, and it carries on when it comes back. A live goes on downloading: leave it out of `<KeepAlive>`, so it is unmounted instead.
- **Server-side rendering (e.g. Nuxt)**: the server renders an empty `<div>`, and the player is built in the browser.


## Troubleshooting

| Problem                          | Fix                                                                 |
| -------------------------------- | ------------------------------------------------------------------- |
| Nothing shows up                 | Check `domainName` (no `https://`, no trailing `/`) and `ID`; for a live, add `live` |
| Nothing shows up with `url`      | The link was used already or has expired: get a new one for each mount of the player. Pass `script.src`, not `script.tag` |
| Changing `ID` shows the old video | Add `:key="ID"` so the component rebuilds (see *Show another video*) |
| `onLoad` is never called         | Pass a function: `:onLoad="handleLoad"`, not `onLoad="handleLoad"`  |
