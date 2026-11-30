# Restrictions on LLM assisted mods.

## You must not post the mod/datapack on to discord server or mod browser if it has the following features but not limited to:
1. Having the majority\* of your functions implemented by LLM(s). Human tweaking values from an LLM output doesn’t count.
2. AI/Stable Diffusion/Image generation models generated images that are on Doll Viewport, `CharactersArtworkPanel`, `UITextbox`, `SkillsUI`, `PlayerPanel`, and `ContentBoard`.
3. Having the majority\* of your story written by LLM(s). Discounting translation
4. Having bad or unreviewed code \* \*\*\*.

## You may use LLM to help develop mods/datapack under these circumstances:
1. Look up functions/documentation\*\* in the both public git repository (https://github.com/Alexofp/BDCC) and it's wiki (https://github.com/Alexofp/BDCC/wiki/).
2. Follow the AGENTS.md provided next to this document.
3. Translation.
4. If you includes AI generated image; **You must make a `disclosure.txt` text file at the root of mod file (.zip/.pck)** and put all the path of the image relative to the root of zip/PCK and include information like what model you use it to generate, timestamp when it is used to generate, and what is it used for.
5. If your mod contain text that is visible to the end user, you must additionally put up comment either next to or above the text in the source file to indicate that part of the text or whole is LLM generated.
6. Filler conversation between characters are allowed\*.
7. If LLM/any machine learning model that trained on public data touches any file that **can't be commented**, they must also be included in `disclosure.txt` text file at the root of mod file (.zip/.pck) and put all the path of files that machine model touched relative to root of zip/PCK and include information like what model you use it to generate, timestamp when it is used to generate, and what is it used for.

## Additional information to make moderator considers keeping your mod

Mods binary/archive that are posted already are kept as is but you must disclose it.

If you are posting to the discord server, you must follow all the guideline that is enforced on the discord server.  
If you have posted on to the discord server and you have used model(s) to make mods/datapack for you in the past; you must retroatively edit messages in \#mods to reflect that you are using model(s)

If you are submitting a pull request or an issue submitting a mod, you must state that you are using LLM/models to help you develop such mod.
If you have previous mods that you used models to develop such mod/datapack, you must resubmit your mod/datapack with key value pair `"ai": true` in your mod/datapack entry

## Footnotes

<sub>\* These are intentionally vague because it is ultimately decided by a moderator.</sub>  
<sub>\*\* There is feature called Search In All Files in both Godot and VSCode and is activated by CTRL+SHIFT+F. Additionally, you can follow functions by press and hold CTRL and clicking on the function (this also works in VSCode if you have the [official godot extension](https://open-vsx.org/vscode/item?itemName=geequlim.godot-tools) and connect to Godot Language server that comes with just loading the project in Godot Engine.)</sub>  
<sub>\*\*\* If there are weird code like manually creating import files on runtime, I am removing it -G</sub>  
<sub>- AGENTS.md is majority AI generated since it is designed for a machine to read with minimal review conducted.</sub>  
<sub>- Punishments are given based on moderators discretion and do not follow any internal guideline.</sub>