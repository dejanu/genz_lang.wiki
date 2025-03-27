Welcome to the tolk wiki!

## Don't let Copilot fly the plane, you're the pilot (shortcuts [here](https://code.visualstudio.com/docs/copilot/copilot-vscode-features#_chat-with-github-copilot))

* Don't prompt using comments, use **INLINE CHAT**
* For conversational stuff use the **SIDE PANEL CHAT** chat view
* Some suggestions are **GHOST TEXT**, right after you hit enter, a greyed out suggestion appears
* Don't recreate existing prompts, use **SLASH** `/` commands for `/doc`,`/explain`, `/fix`
* [CHAT](https://code.visualstudio.com/docs/copilot/getting-started-chat) - more general-purpose chat interface vs EDITS  -  code review flow where you can easily review generated edits and decide to accept or discard them. [Copilot Edits](https://code.visualstudio.com/docs/copilot/copilot-edits) brings the conversational flow of Copilot Chat and fast feedback from Inline
* Add **participants** in CHAT `@workspace`, `@terminal`, which provide Copilot with access to tools.
* Configure your testing framework setup


## Testing

* check unit testing with [pilot](https://learn.microsoft.com/en-us/training/modules/develop-unit-tests-using-github-copilot-tools/7-knowledge-check)
* if you specify a method **signature and body**, GitHub Copilot Chat can suggest test cases that cover input parameters and expected output values.
* in **CHAT** view, you can use `@workspace /test` to generate unit tests or **inline chat** `Create unit tests for the IsPrime method using the xUnit framework.`