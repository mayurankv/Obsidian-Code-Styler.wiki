# Roadmap

Take a look at the [CHANGELOG](CHANGELOG.md) to see what has changed in past versions.

## Future Work

### Features to Add
 - [ ] #24
 - [ ] #25
 - [ ] #26
 - [ ] #9

### Compatibility
- [ ] #10
- [ ] Check there is no conflict with [RunJS](https://github.com/eoureo/obsidian-runjs) plugin (similar parameters after language structure)

### Check Feasibility for
- [ ] #11
- [ ] #12
- [ ] #13

### Other
- [ ] Add more themes (see #6)
  - [ ] Nord
  - [ ] Dracula
  - [ ] Gruvbox
  - [ ] Catpuccin
- [ ] #14
- [ ] #15

---

##Bugs to Fix

### General

- [ ] #7

### Editing Mode

- [ ] #29
- [ ] If a language is excluded or ignored, it currently needs to be unfolded before it can be removed or it disappears
- [ ] Moving the cursor next to a collapsed codeblock and typing can cause it to disappear
- [ ] #21 

### Reading Mode

- [ ] #22
- [ ] #23
- [ ] #28

### PDF Exporting

- [ ] #19

### Mobile

- [ ] #20

---

## Upstream Issues

- [ ] #16 
- [ ] #27
- [ ] #17
- [ ] #18

---

## Future Expansion

This section is really just brainstorming ideas to add to this plugin or for creation of an adjacent plugin.

 - [ ] IDE like capabilities ([see this plugin](https://github.com/lukasbach/obsidian-code-files))
   - [ ] Auto-suggestion
   - [ ] Parenthesis match highlighting as in [Latex Suite](https://github.com/artisticat1/obsidian-latex-suite)
   - [ ] Automatic indenting
   - [ ] Contextual language commenting as in [this plugin](https://github.com/1C0D/Obsidian-Contextual-Comments)
   - [ ] Minimap like vscode ([see this](https://forum.obsidian.md/t/minimap-where-am-i-in-this-way-too-long-document/1460/5) and [also this](https://css-tricks.com/using-the-little-known-css-element-function-to-create-a-minimap-navigator/))
 - [ ] Consistent syntax highlighting between reading mode and live preview mode
 - [ ] Better compatibility with the [execute code plugin](https://github.com/twibiral/obsidian-execute-code)
   - [ ] Separate settings section for styling `stdin`, `stdout`, `stderr` and `input`
   - [ ] Mark up output with line numbers
 - [ ] Style templater inline code (i.e. `.cm-s-obsidian .templater-inline .cm-templater-command{padding: var(--code-styler-inline-padding-vertical) 0px;}` etc)
- [ ] Run inline code (try and integrate with the [execute code plugin](https://github.com/twibiral/obsidian-execute-code) - for context (i.e. variabled) link to a codeblock elsewhere in the file or another file or use the notebook mode context)
