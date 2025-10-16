You need an app on iOS, Android, and web. Your team knows TypeScript and web development. You don't have Swift or Kotlin specialists, and you're not keen on maintaining three separate codebases where every API change means updating types in three places, testing three times, deploying three times.

React Native exists, but it means learning React Native's component system, fighting with layout constraints that feel restrictive compared to the CSS you already know, and still dealing with platform-specific code. You want the control of web development with the reach of native apps.

**The solution:** SvelteKit + Capacitor. One TypeScript codebase. Capacitor wraps your web app in native containers for iOS and Android. Your SvelteKit endpoints share types with your frontend automatically. Deploy to Cloudflare for web, Xcode for iOS, Android Studio for Android.

## Implementation

### What you'll need

- [[Xcode](https://developer.apple.com/xcode/)](https://developer.apple.com/xcode/) for iOS builds (Mac required, unfortunately)
- [[Android Studio](https://developer.android.com/studio)](https://developer.android.com/studio) for Android builds
- Package manager - [[Bun](https://bun.com/)](https://bun.com/) works well
- [[SvelteKit](https://svelte.dev/docs/kit/creating-a-project)](https://svelte.dev/docs/kit/creating-a-project)
- [[Capacitor](https://capacitorjs.com/docs/getting-started)](https://capacitorjs.com/docs/getting-started)

[[Example project on GitHub](https://github.com/SaintPepsi/sveltekit-capacitor-example)](https://github.com/SaintPepsi/sveltekit-capacitor-example)

### Adapter setup

You need different adapters for different platforms. Cloudflare for web, static for Capacitor.

```bash
bun i -D @sveltejs/adapter-cloudflare
bun i -D @sveltejs/adapter-static

```

If you prefer Vercel for web, see their [[adapter docs](https://svelte.dev/docs/kit/adapter-vercel)](https://svelte.dev/docs/kit/adapter-vercel).

Each platform gets its own build folder:

- `build/capacitor` for mobile (set in capacitor config: `webDir: 'build/capacitor'`)
- `.svelte-kit/cloudflare` and `.cloudflare` for Cloudflare deployments

### Build scripts

Install cross-platform script utilities:

```bash
bun i -D npm-run-all cross-env shx dotenv

```

Add these to your `package.json`. The `VITE_ADAPTER` environment variable determines which adapter runs. `cross-env` makes this work on both Windows and Mac.

```json
{
  "scripts": {
    "build:default": "vite build --mode production",
    "build:capacitor": "cross-env VITE_ADAPTER=capacitor vite build --mode production",
    "build:capacitor:live": "cross-env MOBILE_LIVE_RELOAD=1 VITE_ADAPTER=capacitor vite build --mode production",
    "build:capacitor:dev": "cross-env VITE_ADAPTER=capacitor NODE_ENV=development vite build --mode development",
    "build:capacitor:dev:live": "cross-env MOBILE_LIVE_RELOAD=1 VITE_ADAPTER=capacitor NODE_ENV=development vite build --mode development",
    "build:cloudflare-workers": "cross-env VITE_ADAPTER=cloudflare-workers vite build --mode production",
    "build:cloudflare-workers:dev": "cross-env VITE_ADAPTER=cloudflare-workers NODE_ENV=development vite build --mode development",
    "cap:run:ios": "cross-env NODE_ENV=production cap run ios",
    "cap:run:android": "cross-env NODE_ENV=production cap run android",
    "cap:run:ios:dev": "cross-env NODE_ENV=development cap run ios",
    "cap:run:ios:dev:live": "cross-env MOBILE_LIVE_RELOAD=1 NODE_ENV=development cap run ios",
    "cap:run:android:dev": "cross-env NODE_ENV=development cap run android",
    "cap:run:android:dev:live": "cross-env MOBILE_LIVE_RELOAD=1 NODE_ENV=development cap run android",
    "cap:sync:live": "cross-env MOBILE_LIVE_RELOAD=1 NODE_ENV=production cap sync",
    "cap:sync:ios": "cross-env NODE_ENV=production cap sync ios",
    "cap:sync:android": "cross-env NODE_ENV=production cap sync android",
    "cap:sync:ios:dev": "cross-env NODE_ENV=development cap sync ios",
    "cap:sync:ios:dev:live": "cross-env MOBILE_LIVE_RELOAD=1 NODE_ENV=development cap sync ios",
    "cap:sync:android:dev": "cross-env NODE_ENV=development cap sync android",
    "cap:sync:android:dev:live": "cross-env MOBILE_LIVE_RELOAD=1 NODE_ENV=development cap sync android",
    "build:capacitor:sync:android:run": "npm-run-all clean build:capacitor cap:sync:android cap:run:android",
    "build:capacitor:sync:ios:run": "npm-run-all clean build:capacitor cap:sync:ios cap:run:ios",
    "build:capacitor:sync:android:run:dev": "npm-run-all clean build:capacitor:dev cap:sync:android:dev cap:run:android:dev",
    "build:capacitor:sync:ios:run:dev": "npm-run-all clean build:capacitor:dev cap:sync:ios:dev cap:run:ios:dev",
    "build:capacitor:sync:android:run:dev:live": "npm-run-all clean build:capacitor:dev:live cap:sync:android:dev:live cap:run:android:dev:live",
    "build:capacitor:sync:ios:run:dev:live": "npm-run-all clean build:capacitor:dev:live cap:sync:ios:dev:live cap:run:ios:dev:live",
    "clean": "shx rm -rf .svelte-kit && shx rm -rf build && shx rm -rf .wrangler && shx rm -rf .cloudflare"
  }
}

```

The `:live` scripts enable hot reload on device - you'll see why this matters shortly.

### Setting up Capacitor

Initialise Capacitor:

```bash
npx cap init

```

Provide a reverse domain name (no dashes): `com.yourcompany.appname`

Add iOS and Android platforms:

```bash
bun i -D @capacitor/android @capacitor/ios
npx cap add android
npx cap add ios

```

Build and sync:

```bash
bun run build:capacitor
bun run cap:sync:ios
bun run cap:sync:android

```

Run on device or simulator:

```bash
bun run cap:run:ios
bun run cap:run:android

```
<img width="496" height="1002" alt="running-on-ios-simulator" src="https://github.com/user-attachments/assets/ef0b26f4-9817-4de8-a9cd-7859c21187ec" />

That's it. Your SvelteKit app running in a native container.

### Cloudflare setup

Reference: [[SvelteKit Cloudflare adapter docs](https://svelte.dev/docs/kit/adapter-cloudflare)](https://svelte.dev/docs/kit/adapter-cloudflare)

Your `wrangler.jsonc`:

```json
{
  "name": "sveltekit-capacitor-example",
  "account_id": "YOUR_ACCOUNT_ID_HERE",
  "main": "./.cloudflare/worker.js",
  "workers_dev": true,
  "send_metrics": true,
  "compatibility_flags": ["nodejs_compat"],
  "compatibility_date": "2025-01-01",
  "preview_urls": true,
  "assets": {
    "binding": "ASSETS",
    "directory": ".svelte-kit/cloudflare"
  },
  "limits": {
    "cpu_ms": 25
  }
}

```

The `cpu_ms: 25` limit kills runaway processes. Cloudflare has no budget restrictions - if something breaks badly, you need your processes killed before they rack up costs. Found this value by checking production performance dashboards and adding headroom.

### Mobile live reload

This is where it gets good. Change your code, see it update on your physical device instantly.

Create a `.env` file:

```bash
PUBLIC_LIVE_RELOAD_URL=http://localhost:5173/

```

Update your `capacitor.config.ts`:

```tsx
import { CapacitorConfig } from '@capacitor/cli';
import 'dotenv/config';

const NODE_ENV = process.env.NODE_ENV;
const PUBLIC_LIVE_RELOAD_URL = process.env.PUBLIC_LIVE_RELOAD_URL;
const MOBILE_LIVE_RELOAD = process.env.MOBILE_LIVE_RELOAD;
const clearTextAllowed = NODE_ENV === 'development' || MOBILE_LIVE_RELOAD ? true : false;

const config: CapacitorConfig = {
  appId: 'com.yourcompany.appname',
  appName: 'Your App Name',
  webDir: 'build/capacitor',
  server: {
    androidScheme: process.env.MODE === 'development' || MOBILE_LIVE_RELOAD ? 'http' : 'https',
    ...(MOBILE_LIVE_RELOAD ? { url: PUBLIC_LIVE_RELOAD_URL } : {}),
    cleartext: clearTextAllowed,
  },
};

export default config;

```

More config options: [[Capacitor config docs](https://capacitorjs.com/docs/config)](https://capacitorjs.com/docs/config)

Run the live reload build:

```bash
bun run build:capacitor:sync:ios:run:dev:live
```

The app launches but shows a white screen - it's waiting for your dev server.

Start the dev server:

```bash
bun run dev
```

Reload the app. Now you've got hot reload on device.

<img width="477" height="992" alt="live-reload-on-ios-simulator" src="https://github.com/user-attachments/assets/db3cde32-1966-4811-84c3-4e40445e6a00" />

Make a change in your code. Watch it update on your phone in real time.

https://github.com/user-attachments/assets/a8b68e8b-3abd-466d-b5f3-f1c22deb141b

## Results

One codebase. Three platforms. Your team writes TypeScript, HTML, and CSS - skills they already have. No Swift, no Kotlin, no maintaining separate API types across platforms.

**Features deploy 3x faster.** Implement once, works everywhere. No porting the same feature to Swift, then Kotlin, then making sure the web version matches. Build it, test it across platforms, ship it.

**Team of two can maintain production apps.** One of us only has Windows - the cross-platform npm packages (cross-env, shx) mean we both work on the same codebase without platform friction. No "works on my Mac" issues.

I've shipped one production app with this exact setup: [[EATView](https://eatview.app/)](https://eatview.app/). Before SvelteKit + Capacitor, I built three other production apps using PhoneGap and Cordova, plus dozens more as experiments. The tooling has improved significantly - Capacitor's plugin ecosystem and SvelteKit's type safety make this the best iteration of the approach.

SvelteKit's type sharing between endpoints and frontend means your API contracts stay in sync automatically. Change a route's response type, your frontend knows immediately.

The entire Capacitor plugin ecosystem is available - in-app purchases, push notifications, camera access, file system access. Most plugins work across both iOS and Android with the same API.

Credit to Stanislav Khromov's articles - they laid the groundwork for this approach:

- [[The missing guide to understanding adapter-static in SvelteKit](https://khromov.se/the-missing-guide-to-understanding-adapter-static-in-sveltekit/)](https://khromov.se/the-missing-guide-to-understanding-adapter-static-in-sveltekit/)
- [[How I published a gratitude journaling app for iOS and Android using SvelteKit and Capacitor](https://khromov.se/how-i-published-a-gratitude-journaling-app-for-ios-and-android-using-sveltekit-and-capacitor/)](https://khromov.se/how-i-published-a-gratitude-journaling-app-for-ios-and-android-using-sveltekit-and-capacitor/)

His articles go much deeper technically - read them if you want the full technical breakdown.

## Tradeoffs

Every change affects all three platforms. You need to test across all of them. Platform-specific code requires gating:

```tsx
import { Capacitor } from '@capacitor/core';

if (Capacitor.getPlatform() === 'ios') {
  // iOS-only code
}

if (Capacitor.getPlatform() === 'web') {
  // Don't initialize mobile-only plugins
}

```

Some Capacitor plugins only work on iOS and Android. Make sure they're not initialised on web. Some web APIs don't exist in the mobile webview. Gate appropriately.

The frame rate is capped at 60fps in the webview. Most users won't notice. If you need 120fps animations or heavy 3D graphics, this isn't the approach.

## When not to use this

**App store reviews are painful.** Apple and Google are strict and inconsistent. One reviewer approves your update, another rejects it for the same code. Deployment can take days or weeks of back-and-forth. With web deployment, you click publish and it's live. With mobile, you wait for review, get rejected for something arbitrary, resubmit, wait again, different reviewer disagrees with the first one, more back-and-forth.

If you already have dedicated iOS and Android teams building platform-specific features, stick with native. This approach is for teams that need to ship across platforms without platform specialists.

If your app needs heavy native integration - complex AR, intensive graphics, deep system access - native development gives you more control.

For everything else - business apps, content apps, tools, services - this works.