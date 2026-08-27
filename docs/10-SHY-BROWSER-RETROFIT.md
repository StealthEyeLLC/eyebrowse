# 10 — SHY Browser Identity / Playwright Handoff Qualification

Status: **PASS**  
Date: **2026-08-27**  
Scope: SHY preparatory browser substrate qualification  
Starting eyeBROWSE main commit: `2e27f44ebd3522d0d26b036dc57f790535df3533`  
Starting tree: `6af044a71f3e41168abf6fb03bee80e0bd2d2b0c`

## 1. Executive result

SHY does **not** need the Generation-3 eyeBROWSE runtime, a dedicated browser profile, a custom browser kernel, a Node Program Host, or a second automation framework.

The smallest empirically sufficient browser substrate is:

```text
ordinary Chrome / Edge
        |
official Playwright Extension
        |
privileged connect.html seed page
        |
  chrome.tabs discovery
  exact tab adoption
  chrome.debugger document identity
        |
Playwright CLI / Playwright
        |
commodity actuation
```

The key discovery is that token-bypass attachment lands Playwright on the official extension's own privileged `connect.html` page. Playwright can evaluate JavaScript on that page. The page has extension privileges, including `chrome.tabs` and `chrome.debugger`.

Therefore SHY can enumerate arbitrary ordinary tabs, adopt an exact existing tab by native browser tab ID into the active Playwright tab group, obtain its current main-frame loader identity, and then use Playwright for normal browser mechanics. After controller death, SHY can reconnect to a fresh seed page and repeat the same deterministic adoption against surviving tabs.

No custom eyeBROWSE extension code earned permanence in this qualification.

## 2. Qualified versions

- Google Chrome: `151.0.7922.175`
- Microsoft Edge: `151.0.4129.101`
- `@playwright/cli`: `0.1.18`
- Playwright Extension: `0.3.0`
- Extension ID: `mmlmfjhmonkocbjadbfplnigmagldckm`
- Node: `24.18.1`

Chrome and Edge were the ordinary installed browsers and ordinary user profiles. No Chrome for Testing, dedicated automation user-data directory, persistent remote-debugging port, or replacement browser profile was used.

## 3. Final authority and process boundary

StealthEye Connection Direct V2 remained unchanged and executed machine work as `NT AUTHORITY\SYSTEM`.

Browser-facing Playwright work was launched in the already logged-in interactive user's session using a bounded `InteractiveToken` task. No resident user worker was introduced.

The browser itself remained the owner of authenticated profile/session state.

## 4. Discovery and adoption law

After the one-time Playwright Extension connection authorization, later connections can use the browser-owned extension token. The token must remain machine-side and must not be committed to a repository or stored in semantic memory.

A token-bypass connection starts on the extension's `connect.html` seed tab. From that page SHY can:

```javascript
const seed = await chrome.tabs.getCurrent();
const tabs = await chrome.tabs.query({});
```

An exact ordinary target is adopted with its native numeric browser tab ID:

```javascript
await chrome.tabs.group({
  groupId: seed.groupId,
  tabIds: [targetTabId],
});
```

The official Playwright Extension observes the group membership and attaches the target to the existing Playwright relay. The same page then appears as a normal Playwright page without a replacement tab.

This is the handoff seam. Do not recreate Playwright actuation inside eyeBROWSE.

## 5. Target identity (`t_*`)

The stable target identity for one browser incarnation is derived rather than stored in a database.

Use the pair:

```text
(browser incarnation, native browser tab ID)
```

The browser incarnation must include process creation identity, not PID alone. A suitable exact source is the ordinary browser root process observed from Windows as `(browser, pid, creation_time)`.

A logical `t_*` may be a compact encoding/hash of that tuple.

Properties proven in this qualification:

- native tab ID is stable across same-document mutation;
- native tab ID is stable across hard page navigation;
- native tab ID is stable across reload;
- native tab ID survives Playwright controller death while the browser survives;
- after token reconnect, the same native tab can be rediscovered from `chrome.tabs.query({})` and adopted again.

A browser restart is a new browser incarnation and is not required to preserve the same `t_*`.

## 6. Document identity (`d_*`)

Playwright extension mode rejects `browserContext.newCDPSession(page)` with `Target.attachToBrowserTarget: Not allowed`; do not build around that path.

The official extension itself already owns a debugger attachment for adopted tabs. From the privileged seed page SHY can ask the extension for the target's frame tree:

```javascript
const frameTree = await chrome.debugger.sendCommand(
  { tabId: targetTabId },
  'Page.getFrameTree',
  {},
);
```

Use the main-frame `loaderId` as the document-incarnation component.

A logical `d_*` is therefore derived from:

```text
(t_*, main-frame loaderId)
```

Chrome empirical semantics on one target:

- hard navigation created a new loader ID;
- `history.pushState()` preserved the loader ID;
- replacing live DOM structure preserved the loader ID;
- reload created a new loader ID;
- controller death/reconnect preserved the loader ID when the browser document itself survived.

Thus `loaderId` gives the desired distinction between browser target continuity and actual document continuity.

## 7. Element identity (`e_*`)

Do **not** preserve the old NodeSerial/logical-element machinery in SHY by default.

Playwright semantic references are sufficient for ordinary actuation. They should be treated as document/session-scoped and re-resolved after meaningful DOM changes.

Only promote a persistent conceptual `e_*` rebinding layer later if real SHY workloads demonstrate a consequential reliability failure that semantic re-resolution cannot handle.

False rebinding is worse than returning stale/ambiguous.

## 8. Chrome acceptance

### Existing ordinary-tab handoff — PASS

Chrome was started as the ordinary user browser with fixture tabs present **before** Playwright attachment and with no automation/debug/profile flags.

After one-time extension authorization, the untouched pre-existing fixture tab was enumerated from the token-bypass seed page and adopted by exact native tab ID.

Observed target:

- tab ID: `269918001`
- pre-adoption URL: `https://www.iana.org/help/example-domains?shy=chromeB`
- initial observed loader ID: `82EFE2D5789FE3006740DEE53C0000F2`

Playwright immediately surfaced the exact adopted page. Semantic `find`, snapshot, and click operations succeeded through Playwright.

No replacement tab, browser, or profile was created for the target.

### Controller-death recovery — PASS

Before controller death:

- browser root PID: `24992` (runtime value only)
- target tab ID: `269918001`
- document loader ID: `E17B7446C9BF7245D348F00ACB601C1C`

The Playwright controller processes were detached/killed while Chrome was left running.

After token reconnect:

- Chrome survived;
- the same native tab ID `269918001` was rediscovered;
- it was re-adopted programmatically;
- the same document loader ID `E17B7446C9BF7245D348F00ACB601C1C` was recovered;
- a new semantic Playwright action succeeded against that same target.

After the post-recovery Playwright navigation, the target tab ID remained the same and loader identity changed, as expected for a new document.

## 9. Edge acceptance

Edge was already running in the ordinary interactive-user profile with existing user tabs before this qualification. Two fixture tabs were opened before Playwright attachment with no automation/debug/profile flags.

### Exact ordinary-tab handoff — PASS

After the one-time extension token existed, SHY token-reconnected to the privileged seed page and programmatically enumerated/adopted only the exact two fixture tabs.

Observed fixture targets:

- edgeA tab ID `1787551913`, initial loader `A22D1809E1D75CF4F21428581CCEA6E4`
- edgeB tab ID `1787551914`, initial loader `853B71E2BBABCDCA18D7C70F4019B4B6`

Both joined the same active Playwright group and became normal Playwright pages. Playwright semantic `find` and click operations succeeded on the selected fixture.

No unrelated user tab was included in the recurring programmatic adoption path.

### Controller-death recovery — PASS

Before hard controller death:

- Edge root PID: `26336` (runtime value only)
- edgeA loader: `A22D1809E1D75CF4F21428581CCEA6E4`
- edgeB loader after navigation: `962489AA383C0EDF2CFC30C5C1B85204`

All qualification Playwright controller processes were killed while Edge remained alive.

After silent token reconnect:

- Edge root process survived;
- exact tab IDs `1787551913` and `1787551914` were both rediscovered;
- both were adopted into the new Playwright group;
- both loader IDs were unchanged because the documents themselves survived;
- Playwright performed another semantic navigation successfully.

## 10. Multi-tab acceptance — PASS

The Edge test began with multiple ordinary fixture tabs that existed before controller attachment.

The seed page enumerated both exact tabs. Both were adopted by numeric ID. Playwright could select them independently.

After recovery, explicit tab selection returned distinct exact pages:

- slot 1: IANA Example Domains page
- slot 2: IANA Reserved Domains page

No wrong-tab actuation was observed. Both identities survived controller death and were independently recoverable.

## 11. Playwright remains the actuator — PASS

The qualification used Playwright, not new eyeBROWSE actuator code, for:

- semantic snapshot;
- `find`;
- semantic click;
- semantic locator/run-code navigation;
- tab selection/listing;
- ordinary network request inspection.

The request inspection command ran successfully on a fixture page; static requests were bounded by Playwright's normal output reduction.

## 12. WebMCP

WebMCP remains an opportunistic representation, not a subsystem.

The fixture page did not expose `document.modelContext`, so no WebMCP tool invocation was required for PASS.

When a future page exposes WebMCP, prefer page-native tools through the existing browser context before lower-level semantic actuation. Do not add a WebMCP daemon/service.

## 13. Raw CDP boundary

Do not create a second permanent CDP connection or remote-debugging port against the ordinary profile.

For narrow CDP-only observations, use the official extension's existing debugger authority from the privileged seed page, e.g. `chrome.debugger.sendCommand`.

This qualification proved `Page.getFrameTree` through that route on both Chrome and Edge.

## 14. Permanent components that survived

For SHY, the browser substrate requires:

1. the ordinary installed Chrome/Edge browsers and user profiles;
2. the official Playwright Extension in each browser;
3. Playwright CLI/runtime as the commodity actuator;
4. a small SHY Skill/procedure defining discovery, derived `t_*`/`d_*` identity, exact adoption, and recovery.

No custom browser daemon, eyeBROWSE kernel, dedicated profile, custom extension, custom action engine, Node Program Host, custom network stack, or browser-state database is required.

The current Generation-3 eyeBROWSE implementation remains historical/general project work; it is **not** the SHY browser architecture.

## 15. One-time setup versus recurring operation

A first browser installation/authorization may require a normal extension approval. This qualification exercised the browser UI under the logged-in user session to establish that authorization.

Afterward, recurring controller connections can be silent through the browser-owned token and exact tab adoption is fully programmatic.

There is no recurring requirement to drag tabs into a group or manually select a tab.

In SHY Genesis, store the reconnect token as a machine-side secret alias. Never put it in Git, model context, or `shy-memory`.

## 16. Genesis browser interface

Genesis should consume a **procedural interface**, not another browser service.

Conceptually:

```text
attach(browser)
  -> token-connect Playwright to official extension seed page

discover()
  -> chrome.tabs.query({})
  -> return compact ordinary-tab candidates

adopt(tabId...)
  -> chrome.tabs.group into seed's active Playwright group
  -> query Page.getFrameTree for each tab
  -> derive t_* and d_*

act(...)
  -> Playwright

recover()
  -> reconnect seed
  -> rediscover surviving native IDs
  -> re-adopt exact targets
  -> verify loader/document identity
```

This does not require those names to become permanent CLI subcommands. They describe mechanics that SHY can derive through Playwright and the official extension.

## 17. SHY browser law

> eyeBROWSE contributes the identity model and empirical attachment doctrine. The official Playwright Extension supplies discovery/adoption/debugger access. Playwright supplies commodity actuation. If a browser-specific attachment seam later fails, repair only that seam; do not grow eyeBROWSE into another automation framework.

## 18. Verdict

**PASS**

Chrome existing-tab handoff: PASS.  
Chrome controller recovery: PASS.  
Edge existing-tab handoff: PASS.  
Edge controller recovery: PASS.  
Document identity semantics: PASS.  
Multi-tab: PASS.  
Playwright-as-actuator boundary: PASS.  
Special automation profile/browser required: NO.  
Recurring human tab selection/dragging required: NO.  
Permanent user worker/daemon required: NO.
