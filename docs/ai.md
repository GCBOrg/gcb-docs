# Using GCB with AI agents

> On the site: https://gutenbergcontrolblocks.com/docs/ai.html

GCB needs nothing special to work with a coding agent such as Claude Code: a block is a folder of plain files (`block.json`, `block.fields.json`, `render.php`), so an agent writes them like any other code.

- **The docs, for models.** [llms.txt](https://gutenbergcontrolblocks.com/llms.txt) lists every page of these docs, and [llms-full.txt](https://gutenbergcontrolblocks.com/llms-full.txt) is all of them in one plain-text file. Point the agent at either before it writes a block.
- **Scaffolding from a spec.** An agent can pipe a JSON spec to `wp gcb scaffold --stdin` and get the same files as the admin's + New button. See [CLI scaffolding](https://gutenbergcontrolblocks.com/docs/cli.html).
- **Field types of your own.** An agent can write one the same way you would: see [Adding your own field type](https://gutenbergcontrolblocks.com/docs/guide/custom-field-types.html).

The WordPress Abilities for MCP clients and the command palette (`gcb/list-blocks`, `gcb/render-block` and the rest) are not part of GCB: they come with the separate GCB AI add-on.
