<a href="https://ardaozgun.com"><img src="assets/banner.png" width="100%" alt="arda ozgun. Open-source tools for FiveM servers and Windows. Beside the name: screens of fxshot, fxscan and fxprof in front of a glowing orange ring."></a>

<p align="center">
  <a href="https://ardaozgun.com"><b>Website</b></a> &nbsp;/&nbsp;
  <a href="https://ardaozgun.com/docs/"><b>Docs</b></a> &nbsp;/&nbsp;
  <a href="https://www.npmjs.com/~ardazgn"><b>npm</b></a>
</p>

<br>

I'm **Arda Özgün**. I build open-source tools for people who run FiveM servers: they find exploits, broken configs, slow resources and oversized textures before your players do.

I also make iOS apps and games, and script for FiveM and Roblox.

## Tools

<table>
<tr>
<td width="50%" valign="top">

<sub>SECURITY AND SETUP</sub>

### [fxscan](https://github.com/ardazgn/fxscan)

Drop in your server folder and get a health score, with every risky net event and config mistake listed. Nothing is uploaded.

**[Check your server →](https://ardaozgun.com/scan/)**

</td>
<td width="50%" valign="top">

<sub>TEXTURES</sub>

### [fxstream](https://github.com/ardazgn/fxstream)

Find the streamed assets behind FiveM's "oversized" warnings, then shrink their textures and compare before and after.

**[Open fxstream →](https://ardaozgun.com/stream/)**

</td>
</tr>
<tr>
<td width="50%" valign="top">

<sub>PERFORMANCE</sub>

### [fxprof](https://github.com/ardazgn/fxprof)

Drop in a profiler recording and see which resource is eating your server tick. Flame chart and before/after compare included.

**[Open fxprof →](https://ardaozgun.com/fxprof/)**

</td>
<td width="50%" valign="top">

<sub>CAPTURE AND MODERATION</sub>

### [fxshot](https://github.com/ardazgn/fxshot)

Screenshots, clips, instant replay, player reports and live view, with an in-game admin panel. Replaces screenshot-basic. In beta.

**[Read the docs →](https://ardaozgun.com/docs/fxshot/)**

</td>
</tr>
<tr>
<td width="50%" valign="top">

<sub>CODE SCANNER</sub>

### [netguard](https://github.com/ardazgn/netguard)

Finds server events that trust what the client sends, the bug behind most money and item exploits. Runs in the terminal, CI and AI agents.

**[Read the docs →](https://ardaozgun.com/docs/netguard/)**

</td>
<td width="50%" valign="top">

<sub>LINTER</sub>

### [cfx-lint](https://github.com/ardazgn/cfx-lint)

Checks every `fxmanifest.lua` and your `server.cfg` together: missing dependencies, wrong start order, files that do not exist.

**[Read the docs →](https://ardaozgun.com/docs/cfx-lint/)**

</td>
</tr>
<tr>
<td width="50%" valign="top">

<sub>SERVER UPDATES</sub>

### [fxup](https://github.com/ardazgn/fxup)

Updates your FXServer build, boots it as a trial and rolls back by itself if it fails. Skips builds the community marked as broken.

**[Read the docs →](https://ardaozgun.com/docs/fxup/)**

</td>
<td width="50%" valign="top">

<sub>WINDOWS APP</sub>

### [Display Center](https://github.com/ardazgn/display-center)

Control your monitor's brightness, contrast and input from the tray. Profiles, a schedule, hotkeys and extra controls for ASUS monitors.

**[Download →](https://github.com/ardazgn/display-center/releases/latest)**

</td>
</tr>
</table>

## Try one now

```sh
npx fivem-netguard .            # scan a resource for exploitable events
npx cfx-lint path/to/server     # check manifests and server.cfg
npx @ardazgn/fxup status        # see which server build you are on
```

Found a bug or missing something? Open an issue on the tool's repository.
