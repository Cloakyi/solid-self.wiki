# <img src="https://cdn.modrinth.com/data/cached_images/53844cb821e41d11ea76599fe8387e815ba885ee.png" width="32" alt="Pixel book icon"> FAQ

Short answers to common questions.

<details>
<summary><b>Do I need Solid Self without shaders?</b></summary>
<br>
No. Without shaders players already look correct.
</details>

<details>
<summary><b>Does it work on servers?</b></summary>
<br>
Yes. It runs only on your client, works on any server, and the server doesn't need it.
</details>

<details>
<summary><b>Do other players need it?</b></summary>
<br>
Solid Self changes how your game draws all players, so you see everyone solid and outlined. Others need it in their own game to see the same.
</details>

<details>
<summary><b>Does it cost performance?</b></summary>
<br>
Next to nothing. Solid Self only swaps one render type for another. Since 1.4.1 it works the swap out once per skin and remembers it, so in each frame it adds about 2 to 5 nanoseconds per player or piglin, measured in game. Even with 100 players on screen that is a few microseconds per frame, which no FPS counter shows.
</details>

<details>
<summary><b>Why does it need Fabric API?</b></summary>
<br>
For the toggle key.
</details>

<details>
<summary><b>Is there a Forge or NeoForge version?</b></summary>
<br>
Not at the moment.
</details>

<details>
<summary><b>Will it be needed forever?</b></summary>
<br>
Hopefully not. Once Iris fixes the problem itself, you can remove Solid Self.
</details>

<details>
<summary><b>Can I use it in my modpack?</b></summary>
<br>
Yes. Solid Self is released under the <a href="https://github.com/Cloakyi/solid-self/blob/main/LICENSE">Cloaki License</a>. A modpack on Modrinth or CurseForge that loads Solid Self from the platform is fine; keep the link to the <a href="https://github.com/Cloakyi/solid-self">repository</a>. Paid modpacks, and modpacks by someone with a donation link or creator rewards, count as commercial use and need an email to info@cloaki.de first. Details: <a href="https://github.com/Cloakyi/solid-self/blob/main/FORKING.md">Forks and reuse</a>. Older versions keep their license: up to 1.2.1 MIT, 1.3.0 to 1.4.0 Solid Self License.
</details>

<br>

| | |
|:---|---:|
| [‹ Troubleshooting](Troubleshooting) | [Building from source ›](Building-from-source) |
