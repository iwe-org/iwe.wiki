## Purpose

This page intends to teach you how to trigger IWE's features from inside your text editor.

## Background

IWE's features are implemented as Language Server Protocol (**LSP**) capabilities. This makes IWE _editor-agnostic_; it's intended to work the same across all text editors that support the LSP standard.

What this means for you is that to interact with IWE from inside your editor, you need to use _LSP requests_. These may be accessed differently across editors, and it's up to each editor to implement them properly. **If you've ever used something like "Find References" or "Go To Definition" before, then you're already familiar with LSP requests.**

## Cheat Sheet

Here's a cheat sheet connecting each LSP request with the IWE [[LSP features]] it triggers.

| IWE Feature          | LSP Request                  |
| -------------------- | ---------------------------- |
| Extract/Inline Notes | Code Action                  |
| Go To Definition     | Follow Link                  |
| Go To References     | List/Follow Backlinks        |
| Document Symbols     | View Table of Contents       |
| Workspace Symbols    | Global Search                |
| Format               | Text Structure Normalization |
| Rename note          | Rename Symbol                |

## Usage Example

> Most editors have keybindings for LSP requests. Consult their documentation to learn what they are.

Suppose that you have the following in a Markdown file:

```markdown
# My First Note

There's some content here.

## Another section

With a list inside it:

- list item
- another item
```

Try moving your cursor to the `## Another section` line, and then invoking the "Code Action" command (`space` + `a` in Helix). Some options from IWE will appear. Select "Extract section". Now, your file will look like this:

```markdown
# My First Note

There's some content here.

[Another section](2sbdlvhe)
```

The `2sbdlvhe` refers to the name of a new file IWE just generated for you. Now, move your cursor anywhere on this link, and use the "Go To Definition" (`gd` in Helix) command. Your editor will open the new file, where you'll find the following:

```markdown
# Another section

With a list inside it:

- list item
- another item
```

Now, if you move your cursor to the `# Another section` line and use the "Go To References" command (`gr` in Helix), you'll be returned to your _original_ file, the one that **links** to this one.

## Saving Changes
In Helix, after creating new notes via `extraction` these new notes can be written to disk by using the command `:write-all`. Until this is done they exist only in the helix buffer.

## Inlining a Previously Extracted Section
Sections that have been extracted (see above usage example) can have this action reversed, returning the previously-separated note content to the original note. For example, in the given note:

```markdown
# My First Note

There's some content here.

[Another section](2sbdlvhe)
```
Move your cursor anywhere on the `[Another section](2sbdlvhe)` line, invoke the "Code Action" command (`space` + `a` in Helix). Some options from IWE will appear. Select "Inline section". The content will return to the document:
```markdown
# My First Note

There's some content here.

## Another section

With a list inside it:

- list item
- another item
```
## Delete Previously Extracted Notes
Inlining a section returns the content to the original note, but it does not delete the extracted note file created during the initial extraction. These automatically created extracted note files must be deleted manually after inlining.