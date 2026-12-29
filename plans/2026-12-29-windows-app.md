# Play198x for Windows — plan

**Issue:** [play198x#140](https://github.com/play198x/play198x/issues/140)

**Status:** Approved on 29 December 2026. Step 1 decides whether the rest goes ahead as written.

**Follows:** [Each desktop gets its own native app](https://github.com/play198x/play198x/blob/main/decisions/native-apps-per-platform.md),
which chose WinUI for Windows, one file to a window, and read-only.

## What we'd make

A WinUI app that does what the Mac and Linux apps do, in the way Windows
expects. It opens the same files, plays and shows them, and never changes them.

## Choices

| Choice | Proposal | Why |
|---|---|---|
| Language | Rust, with Microsoft's `windows-reactor` | It uses the real WinUI controls and calls `play198x-app` directly, as the Linux app does. |
| New libraries | `windows-reactor` and `windows` 0.101, `wasapi` 0.29 | All three are under the MIT licence. The first two are Microsoft's. The third plays sound. |
| Windows versions | Windows 11, on x64 and Arm64 | Microsoft ended general support for Windows 10 in October 2025. |
| How people get it | The Microsoft Store | It signs the app, installs WinUI's runtime and handles updates, all for free. |

### Rust or C#

Most WinUI apps are written in C#. Ours could be too: it would call the C
interface the Mac app already uses.

`windows-reactor` is new. Its first working release was in September 2026, and
[Microsoft calls it a preview](https://github.com/microsoft/windows-rs/tree/master/crates/libs/reactor)
whose interface may change. We turned GPUI down partly for that. The difference is
that the controls here are Windows' own, and the code we'd save is the whole
layer between two languages. Pinning one version limits the churn.

It has the list, menu, slider, dialog and drag-and-drop parts we need, and a
surface to draw the channels and pictures on. Its built-in keyboard shortcuts cover
only a few keys, so <kbd>Ctrl</kbd>+<kbd>O</kbd> may need handling ourselves.

**If step 1 finds it isn't ready, we use C#.** That costs a second language and a
.NET runtime, and changes nothing in the shared code.

### Getting it to people

An unsigned download makes Windows warn people off. These are the ways round that:

| Route | Cost | Catch |
|---|---|---|
| **Microsoft Store** | [Free for individuals](https://blogs.windows.com/windowsdeveloper/2025/09/10/free-developer-registration-for-individual-developers-on-microsoft-store/) | Someone has to register and prove who they are. Microsoft reviews each version. |
| [SignPath Foundation](https://signpath.org/terms) | Free for open source | The app must already be released, and the publisher shown is SignPath, not us. |
| [Azure Artifact Signing](https://learn.microsoft.com/en-us/azure/artifact-signing/quickstart) | A monthly fee | Individuals must be in the United States or Canada. |
| No signature | Free | Windows warns people before the first run. |

I found nothing in the [Store's policies](https://learn.microsoft.com/en-us/windows/apps/publish/store-policies)
against apps written with AI help. I haven't yet read the developer agreement that
comes with registering, so that comes before anyone signs up.

**Licences matter here.** WinUI's runtime is Microsoft's own, under
[terms](https://www.nuget.org/packages/Microsoft.WindowsAppSDK.WinUI/2.7.2/License) that don't
sit well with the GPL if we ship it inside our download. The Store installs it
separately, which avoids that. A download from our own site would have to ask
people to install the runtime first, unless Play198x moves to a licence that
allows bundling.

## Steps

Each is its own pull request.

1. **Prove the window and the sound.** A window that plays one MOD and draws its
   channels. Measure the delay between the app and the speaker. *This settles Rust
   or C#.*
2. **Tunes.** Title, details, channel strips with mute and solo, the pattern view,
   seeking and the song menu.
3. **Pictures and animations.** Sharp scaling, the palette, colour cycling, FLASH
   and the animation controls.
4. **Archives.** The file list for ZIPs, LHA archives and Amiga disk images.
5. **Fitting in.** Opening from File Explorer, drag and drop, file types, the icon,
   keyboard shortcuts, media keys and help. Windows runs `.scr` files as screen
   savers, so we leave that file type alone.
6. **Package it.** The Store package, its licence page and a release workflow. I'd
   ask before publishing anything or changing the website.

## How we'd check it

- CI builds and tests on GitHub's x64 and Arm64 Windows machines, and takes
  pictures of the real window.
- I can run the Arm64 version in a Windows 11 virtual machine on the Mac, for the
  look, the keyboard and the file dialogs.
- **A virtual machine can't settle sound.** Before release, someone needs to try it
  on a real Windows 11 computer with speakers and Bluetooth. An x64 one matters
  most.

## Left out of the first version

- Explorer thumbnails. The [prototype](https://github.com/play198x/play198x/tree/main/windows/thumbnail)
  stays as it is.
- Windows 10.
- An update check in the app. The Store does that, so the app needn't use the
  network at all.
