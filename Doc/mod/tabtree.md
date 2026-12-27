English | [简体中文](https://github.com/PaRr0tBoY/Awesome-Vivaldi/blob/main/Doc/mod/modzh/tabtree.md)

---

# Vivaldi Workspaces and Tab Trees

## Goal

Use the Vivaldi UI DevTools console to list workspaces, find the tabs in each workspace, and reconstruct their tab stacks. The full console script below logs and returns an object with one tree per workspace.

## Conclusion

Vivaldi's UI reads workspace and tab data from internal stores. In the version examined here, the UI console could not access the webpack runtime directly. The script builds the tree from three APIs available in that console.

- `vivaldi.prefs.get("vivaldi.workspaces.list")` supplies workspace definitions.
- `chrome.tabs.query({})` returns tabs across windows.
- `vivaldi.tabsPrivate.get(tabId)` supplies Vivaldi-specific tab properties. The script reads `workspaceId` and `group` from `vivExtData` to associate tabs with workspaces and stacks.

## Internal findings

The UI uses the following getters.

| Store | Getters |
| --- | --- |
| Workspace | `Qn.Z.getWorkspaces()`, `Qn.Z.getWorkspaceById(id)` |
| Active workspace | `Qn.Z.getActiveWorkspaceId(windowId)`, `Qn.Z.getActiveWorkspaces()` |
| Page | `ce.ZP.getWorkspacePages(workspaceId)`, `ce.ZP.getWorkspaceTabs(workspaceId, stackingOff)` |
| Tabs in a window | `ce.ZP.getWorkspaceTabsInWindow(windowId, workspaceId, stackingOff)` |

The **Windows and Tabs** panel calls `Qn.Z.getWorkspaces()` and `ce.ZP.getWorkspaceTabs(workspaceId, false)`. The workspace tab bar uses `ce.ZP.getWorkspaceTabsInWindow(windowId, workspaceId, ...)` to limit the result to one window.

The original investigation traced these calls in `Others/UsefulResources/Source/source/pretty-bundle.js`. The `sessionsPrivate` workspace definitions in `Doc/EveryAPI.txt` describe the session model. The script below reads live tab data.

## Why the script avoids the internal runtime

In the build examined, webpack module `53454` contained the workspace store and module `83065` contained the page store. The Vivaldi UI console exposed neither a `webpackChunk*` property on `globalThis` nor `self.webpackChunkgapp_browser_react`. Without access to webpack's internal `require`, the console could not reliably load the stores.

## Data sources

### 1. Workspace list

```js
vivaldi.prefs.get("vivaldi.workspaces.list")
```

`Doc/LonmDoc/vivaldi-preferences.txt` describes `vivaldi.workspaces.list` as the list of all workspaces.

### 2. Tab list

```js
chrome.tabs.query({})
```

An empty query includes tabs in every accessible window.

### 3. Vivaldi-specific tab data

```js
vivaldi.tabsPrivate.get(tabId)
```

`Doc/EveryAPI.txt` documents `tabsPrivate.get` as the method for retrieving Vivaldi-specific properties for a tab.

### 4. Workspace and group metadata

Vivaldi stores workspace and stack membership in `vivExtData`. The script accepts either an object or a JSON string.

| Fields | Purpose |
| --- | --- |
| `workspaceId`, `group` | Assign the tab to a workspace and, where applicable, a stack. |
| `groupColor`, `fixedTitle`, `fixedGroupTitle` | Preserve stack colors and custom tab and stack titles. |
| `ext_id`, `parentFollowerTabExtId`, `followerTabExtId` | Keep identifiers that can help reconstruct more detailed relationships. |

## Design

### Overall strategy

1. Read the workspace definitions and create an empty entry for each one.
2. Query all tabs.
3. Retrieve extra properties with `tabsPrivate.get(tabId)` and parse `extra.vivExtData`, falling back to `tab.vivExtData`.
4. Assign tabs by `workspaceId` and reconstruct stacks from `group`.

### Tree reconstruction

Within a workspace, the script sorts pinned tabs first, then sorts by `windowId` and tab `index`. It collects tabs with a shared `groupId` and walks the sorted list again.

- The first occurrence of a stack produces one `type: "group"` node. Its `children` contain all tabs in that stack in sorted order.
- Later occurrences of the same stack are skipped because their tabs are already in `children`.
- An ungrouped tab produces a `type: "tab"` node directly in the workspace tree.

This representation preserves workspace membership, stack membership, and tab order. Vivaldi's panel may use a different internal tree structure.

## Full console script

Run this in DevTools for the Vivaldi browser UI (`window.html`). An ordinary webpage console does not have access to the required Vivaldi APIs.

```js
(async () => {
  const call = (fn, ...args) =>
    new Promise((resolve, reject) => {
      try {
        fn(...args, (result) => {
          const err = chrome.runtime?.lastError;
          if (err) reject(err);
          else resolve(result);
        });
      } catch (e) {
        reject(e);
      }
    });

  const getPref = async (path) => {
    if (vivaldi?.prefs?.get) {
      try {
        const v = await vivaldi.prefs.get(path);
        if (v !== undefined) return v;
      } catch {}
      return await call(vivaldi.prefs.get.bind(vivaldi.prefs), path);
    }
    throw new Error("vivaldi.prefs.get is unavailable");
  };

  const queryTabs = async () => {
    try {
      return await chrome.tabs.query({});
    } catch {
      return await call(chrome.tabs.query.bind(chrome.tabs), {});
    }
  };

  const getTabExtra = async (tabId) => {
    if (!vivaldi?.tabsPrivate?.get) return {};
    try {
      const v = await vivaldi.tabsPrivate.get(tabId);
      return v ?? {};
    } catch {
      try {
        return (await call(vivaldi.tabsPrivate.get.bind(vivaldi.tabsPrivate), tabId)) ?? {};
      } catch {
        return {};
      }
    }
  };

  const parseVivExtData = (value) => {
    if (!value) return {};
    if (typeof value === "object") return value;
    if (typeof value === "string") {
      try {
        return JSON.parse(value);
      } catch {
        return {};
      }
    }
    return {};
  };

  const titleOf = (tab, extra) =>
    extra.fixedTitle ||
    tab.title ||
    extra.title ||
    tab.pendingUrl ||
    tab.url ||
    "";

  const workspaces = await getPref("vivaldi.workspaces.list");
  const tabs = await queryTabs();
  const enrichedTabs = await Promise.all(
    tabs.map(async (tab) => {
      const extra = await getTabExtra(tab.id);
      const ext = parseVivExtData(extra.vivExtData ?? tab.vivExtData);
      return {
        ...tab,
        extra,
        ext,
        workspaceId: ext.workspaceId,
        groupId: ext.group || "",
        fixedTitle: ext.fixedTitle || extra.fixedTitle || "",
        groupColor: ext.groupColor || extra.groupColor || "",
        parentFollowerTabExtId: ext.parentFollowerTabExtId || "",
        followerTabExtId: ext.followerTabExtId || "",
        extId: ext.ext_id || "",
      };
    })
  );

  const byWorkspace = new Map();
  for (const ws of workspaces || []) {
    byWorkspace.set(ws.id, {
      id: ws.id,
      name: ws.name,
      icon: ws.icon,
      emoji: ws.emoji,
      tabs: [],
    });
  }

  for (const tab of enrichedTabs) {
    if (tab.workspaceId == null) continue;
    if (!byWorkspace.has(tab.workspaceId)) {
      byWorkspace.set(tab.workspaceId, {
        id: tab.workspaceId,
        name: `(unknown ${tab.workspaceId})`,
        icon: "",
        emoji: "",
        tabs: [],
      });
    }
    byWorkspace.get(tab.workspaceId).tabs.push(tab);
  }

  const buildWorkspaceTree = (tabsInWorkspace) => {
    const sorted = [...tabsInWorkspace].sort((a, b) => {
      if (a.pinned !== b.pinned) return a.pinned ? -1 : 1;
      if (a.windowId !== b.windowId) return a.windowId - b.windowId;
      return a.index - b.index;
    });

    const groups = new Map();
    for (const tab of sorted) {
      if (tab.groupId) {
        if (!groups.has(tab.groupId)) {
          groups.set(tab.groupId, {
            type: "group",
            groupId: tab.groupId,
            title: tab.ext.fixedGroupTitle || "",
            color: tab.groupColor || "",
            tabs: [],
          });
        }
        groups.get(tab.groupId).tabs.push(tab);
      }
    }

    const seenGroups = new Set();
    const tree = [];

    for (const tab of sorted) {
      if (tab.groupId) {
        if (seenGroups.has(tab.groupId)) continue;
        seenGroups.add(tab.groupId);

        const g = groups.get(tab.groupId);
        tree.push({
          type: "group",
          groupId: g.groupId,
          title:
            g.title ||
            g.tabs[0]?.fixedTitle ||
            g.tabs[0]?.title ||
            g.tabs[0]?.url ||
            "",
          color: g.color,
          pinned: !!g.tabs[0]?.pinned,
          windowId: g.tabs[0]?.windowId,
          children: g.tabs.map((t) => ({
            type: "tab",
            id: t.id,
            windowId: t.windowId,
            index: t.index,
            title: titleOf(t, t.extra),
            url: t.url,
            active: !!t.active,
            pinned: !!t.pinned,
            discarded: !!t.discarded,
            muted: !!t.mutedInfo?.muted,
            workspaceId: t.workspaceId,
            groupId: t.groupId,
            extId: t.extId,
            parentFollowerTabExtId: t.parentFollowerTabExtId,
            followerTabExtId: t.followerTabExtId,
          })),
        });
      } else {
        tree.push({
          type: "tab",
          id: tab.id,
          windowId: tab.windowId,
          index: tab.index,
          title: titleOf(tab, tab.extra),
          url: tab.url,
          active: !!tab.active,
          pinned: !!tab.pinned,
          discarded: !!tab.discarded,
          muted: !!tab.mutedInfo?.muted,
          workspaceId: tab.workspaceId,
          groupId: "",
          extId: tab.extId,
          parentFollowerTabExtId: tab.parentFollowerTabExtId,
          followerTabExtId: tab.followerTabExtId,
        });
      }
    }

    return tree;
  };

  const result = {
    workspaces: [...byWorkspace.values()].map((ws) => ({
      id: ws.id,
      name: ws.name,
      icon: ws.icon,
      emoji: ws.emoji,
      tree: buildWorkspaceTree(ws.tabs),
    })),
  };

  console.log(result);
  return result;
})();
```

## Expected output shape

The following example omits some properties for brevity.

```js
{
  workspaces: [
    {
      id: 1712345678901,
      name: "Work",
      icon: "briefcase",
      emoji: undefined,
      tree: [
        {
          type: "tab",
          id: 123,
          title: "Example",
          url: "https://example.com/",
          ...
        },
        {
          type: "group",
          groupId: "abcdef",
          title: "Stack Title",
          color: "#ff8800",
          children: [
            {
              type: "tab",
              id: 124,
              title: "Child 1",
              ...
            }
          ]
        }
      ]
    }
  ]
}
```

## Test process

### Step 1. Try the internal stores

The original test attempted to obtain webpack's internal `require` and load modules `53454` and `83065`. Neither the expected chunk array nor another `webpackChunk*` global was present.

### Step 2. Check the console context

The test confirmed that DevTools was attached to the Vivaldi UI. The runtime remained inaccessible in that context, so the script could not depend on the internal stores.

### Step 3. Read live data

The preference query returned the workspace list. `chrome.tabs.query({})` and `vivaldi.tabsPrivate.get(tabId)` supplied tab data, including the `workspaceId` and `group` values in `vivExtData`.

### Step 4. Rebuild the tree

Grouping by `workspaceId` and then by `group` produced the complete workspace tree in the original test.

## Notes

### Group hierarchy

The script reconstructs workspaces and tab stacks. It preserves `parentFollowerTabExtId` and `followerTabExtId` for builds that expose more detailed follower or accordion relationships. The basic tree does not depend on them.

### Unknown workspaces

A tab may have a `workspaceId` with no matching entry in `vivaldi.workspaces.list`. The script keeps those tabs under `(unknown ${workspaceId})`. It skips tabs whose workspace ID is null or undefined. Defined workspaces with no tabs still appear with an empty tree.

## Practical recommendation

Use the console script to inspect all workspaces, list the tabs in a particular workspace, or export a tree for debugging. If a future build exposes the webpack runtime, the internal stores may be useful for comparing this output with Vivaldi's own panel structure.
