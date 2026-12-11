# Knuffa for AI clients

Find, add, schedule, and complete tasks in your Knuffa workspace. Changes sync to Knuffa for Mac and iPhone.

Add the remote MCP server at `https://mcp.knuffa.com/mcp` using Streamable HTTP. Sign in with the account you use for sync in Knuffa. Grant read access to find tasks and write access to change them.

The marketplace connector uses `https://mcp.knuffa.com/mcp/directory`. You can use this URL when adding a custom connector in Claude or ChatGPT. It supports finding, adding, scheduling, and completing tasks with the same Knuffa account. The directory connection sends no MCP analytics or request measurements to PostHog.

For Gemini CLI, install the extension and authenticate in Gemini.

    gemini extensions install https://github.com/ossianhempel/knuffa-mcp

    /mcp auth knuffa

Try asking what’s on your Knuffa Today list, or asking to add a task to your Inbox.

[Setup and support](https://knuffa.com/support) · [Privacy policy](https://knuffa.com/privacy)
