# @capgo/capacitor-persistent-uuid

Get a stable app-scoped UUID in your Capacitor app, without device identifiers or extra permissions. Native persistence is designed to survive store updates on iOS and Android and reinstalls on iOS. On Android, a full uninstall can reset it.

<a href="https://capgo.app/?ref=plugin_persistent_uuid"><img src="https://capgo.app/readme-banner.svg?repo=Cap-go/capacitor-persistent-uuid" alt="Capgo - Build Capacitor apps with AI, ship updates instantly" /></a>

<div align="center">
  <p><b>Capgo</b>: push fixes to your Capacitor users in minutes, build signed iOS and Android apps without a Mac, and roll back in one click.</p>
  <h2><a href="https://capgo.app/register/?ref=plugin_persistent_uuid">➡️ Get started for free</a></h2>
  <p>14-day unlimited free trial. No credit card required</p>
</div>

> 🤖 **Building with an AI coding agent?** Install [Capgo skills](https://capgo.app/skills/?ref=plugin_persistent_uuid) so Claude Code, Codex, Cursor, Copilot, or Gemini CLI know how to install and use `@capgo/capacitor-persistent-uuid` in your Capacitor app: `npx skills add Cap-go/capgo-skills`. Then ask your agent: *"Add @capgo/capacitor-persistent-uuid to my Capacitor app and wire it up."* [Agent setup guides](https://capgo.app/agents/?ref=plugin_persistent_uuid) · [Hosted MCP](https://capgo.app/docs/ai/mcp/?ref=plugin_persistent_uuid)

<p align="center">
  <img src="https://raw.githubusercontent.com/Cap-go/capacitor-persistent-uuid/main/assets/github-social-preview.png" alt="@capgo/capacitor-persistent-uuid for Capacitor apps" width="300" />
</p>

## Built and maintained with AI

We build, improve and fix our plugins with heavy use of AI, so issues usually get fixed in under a day and pull requests get feedback the same day. A human still reviews, tests and merges 50+ pull requests daily.

- Most plugin issues get a fix pull request the same day, often within a couple of hours, and are usually resolved in one to two days.
- Every pull request goes through our AI review system, usually within minutes.
- Our AI pre-checks tests, code review, conventions and security, then a human reviews, tests and merges.
- A human, Martin, reviews, tests and merges 50+ pull requests every day.
- In the last 90 days, 95% of plugin issues were resolved.

[Learn more about how we build with AI](https://capgo.app/docs/plugins/ai-engineering/)

## Key features

- **Stable ID**: `getId()` returns the UUID, creating one on first use.
- **Reset**: `resetId()` replaces the stored UUID.
- **Scopes**: pass a custom `scope` to keep one ID across debug and production builds.
- **Native persistence**: Keychain on iOS and `AccountManager` on Android.
- **Platforms**: iOS, Android and Web. Web stores the ID in `localStorage`, so clearing site data can reset it.

## Documentation

The most complete doc is available here: https://capgo.app/docs/plugins/persistent-uuid/

## Compatibility

| Plugin version | Capacitor compatibility | Maintained |
| -------------- | ----------------------- | ---------- |
| v9.*.* | v9.*.* | Yes |
| v8.*.* | v8.*.* | On demand |
| v7.*.*         | v7.*.*                  | On demand  |
| v6.*.*         | v6.*.*                  | On demand  |

## Migrating from v8 to v9

v9 of `@capgo/capacitor-persistent-uuid` targets Capacitor 9. Update Capacitor and this plugin together, then sync the native projects:

```bash
npm install @capacitor/core@^9.0.0 @capacitor/cli@^9.0.0 @capacitor/ios@^9.0.0 @capacitor/android@^9.0.0 @capgo/capacitor-persistent-uuid@^9.0.0
npx cap sync
```

Capacitor 9 needs Node.js 24+, iOS 16+ (Xcode 27) and Android minSdk 26 / compileSdk 37. Follow the official [Capacitor 9 update guide](https://capacitorjs.com/docs/updating/9-0) for the app side changes.

No plugin API was removed: the JavaScript API of v9 is the same as v8.

## Install

You can use our AI-Assisted Setup to install the plugin. Add the Capgo skills to your AI tool using the following command:

```bash
npx skills add https://github.com/cap-go/capacitor-skills --skill capacitor-plugins
```

Then use the following prompt:

```text
Use the `capacitor-plugins` skill from `cap-go/capacitor-skills` to install the `@capgo/capacitor-persistent-uuid` plugin in my project.
```

If you prefer Manual Setup, install the plugin by running the following commands and follow the platform-specific instructions below:

~~~bash
npm install @capgo/capacitor-persistent-uuid
npx cap sync
~~~

## Usage

~~~typescript
import { PersistentUuid } from '@capgo/capacitor-persistent-uuid';

const { id, created, scope } = await PersistentUuid.getId();
console.log(id, created, scope);

// Use a custom scope when debug and production builds use different package IDs
// but should share one persistent UUID.
const scoped = await PersistentUuid.getId({ scope: 'com.example.app' });
console.log(scoped.id);

// Rotate the UUID when the user logs out or requests data reset.
const replacement = await PersistentUuid.resetId();
console.log(replacement.id);
~~~

## Persistence model

- Android stores the UUID in an AccountManager account owned by the plugin authenticator. The default scope is the app package name, so the UUID can survive uninstall/reinstall and debug vs Play installs with different signing keys when the package name stays the same.
- iOS stores the UUID in Keychain using a device-only item. The default scope is the bundle identifier, and the value survives app updates and iOS updates. Keychain access still follows Apple team/bundle access rules.
- Web stores the UUID in localStorage. It is a development fallback, not a reinstall-resistant identifier.
- This is not a hardware identifier and does not survive factory reset, user account removal, Keychain clearing, or an explicit resetId() call.

## API

<!-- capgo-related-plugins:start -->
## Related Capgo Plugins

### Related & complementary Capgo plugins

- [`@capgo/capacitor-native-biometric`](https://github.com/Cap-go/capacitor-native-biometric) ([docs](https://capgo.app/docs/plugins/native-biometric/)) — Single app-scoped UUID persisted natively across reinstalls (`getId` / `resetId`). Narrow single-purpose alternative if you only need a stable reinstall-surviving device/app identifier.
- [`@capgo/capacitor-secure-storage`](https://github.com/Cap-go/capacitor-secure-storage) ([docs](https://capgo.app/docs/plugins/secure-storage/)) — If you only need a single reinstall-surviving app UUID, use `capacitor-persistent-uuid`; for arbitrary encrypted key-value secrets, use `capacitor-secure-storage`.

<!-- capgo-related-plugins:end -->

<docgen-index>

* [`getId(...)`](#getid)
* [`resetId(...)`](#resetid)
* [`getPluginVersion()`](#getpluginversion)
* [Interfaces](#interfaces)

</docgen-index>

<docgen-api>
<!--Update the source file JSDoc comments and rerun docgen to update the docs below-->

Persistent UUID API.

### getId(...)

```typescript
getId(options?: PersistentUuidOptions | undefined) => Promise<PersistentUuidResult>
```

Read the persistent UUID, creating one when none exists for the selected scope.

| Param         | Type                                                                    |
| ------------- | ----------------------------------------------------------------------- |
| **`options`** | <code><a href="#persistentuuidoptions">PersistentUuidOptions</a></code> |

**Returns:** <code>Promise&lt;<a href="#persistentuuidresult">PersistentUuidResult</a>&gt;</code>

--------------------


### resetId(...)

```typescript
resetId(options?: PersistentUuidOptions | undefined) => Promise<PersistentUuidResult>
```

Replace the stored UUID for the selected scope and return the new value.

| Param         | Type                                                                    |
| ------------- | ----------------------------------------------------------------------- |
| **`options`** | <code><a href="#persistentuuidoptions">PersistentUuidOptions</a></code> |

**Returns:** <code>Promise&lt;<a href="#persistentuuidresult">PersistentUuidResult</a>&gt;</code>

--------------------


### getPluginVersion()

```typescript
getPluginVersion() => Promise<PluginVersionResult>
```

Returns the platform implementation version marker.

**Returns:** <code>Promise&lt;<a href="#pluginversionresult">PluginVersionResult</a>&gt;</code>

--------------------


### Interfaces


#### PersistentUuidResult

Persistent UUID payload.

| Prop          | Type                 | Description                                          |
| ------------- | -------------------- | ---------------------------------------------------- |
| **`id`**      | <code>string</code>  | RFC 4122 UUID generated once for the selected scope. |
| **`scope`**   | <code>string</code>  | The scope used to read or create the UUID.           |
| **`created`** | <code>boolean</code> | True when this call generated and stored a new UUID. |


#### PersistentUuidOptions

Options used when reading or resetting the persistent UUID.

| Prop        | Type                | Description                                                                                                                                                                                                                                   |
| ----------- | ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`scope`** | <code>string</code> | Optional namespace for the UUID. By default, native platforms use the app package/bundle identifier. Pass a stable custom scope when debug and production builds use different package identifiers but should share the same persistent UUID. |


#### PluginVersionResult

Plugin version payload.

| Prop          | Type                | Description                                                 |
| ------------- | ------------------- | ----------------------------------------------------------- |
| **`version`** | <code>string</code> | Version identifier returned by the platform implementation. |

</docgen-api>
