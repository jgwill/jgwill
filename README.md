# jgwill

## Development

See `Makefile` for common development tasks.
## Hi there 👋

<!--
**jgwill/jgwill** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->


- 🌱 I’m currently learning about LangChain, LangGraph and this whole agentic paradigm....

## What the public jgwill repositories are, and what they provide

This repository is also a hub. [`.miadi/repository-mapping/`](.miadi/repository-mapping/) says what each public jgwill repository is, and [`provided.jsonl`](.miadi/repository-mapping/provided.jsonl) lists what four of them provide: packages, command lines and their commands, skills and plugins, copied from each repository's own committed `.miadi/capabilities.jsonl`. It is plain files in git, with no service and no account between a reader and what is offered. Every row says who wrote it and from what, and stays `pending` until a person has read it.

Read it:

```bash
npm i -g @medicine-wheel/developer-repository-mapping    # the mw-repomap command, 0.27.20 or later
git clone https://github.com/jgwill/jgwill && cd jgwill
mw-repomap list . --local                                # every repository, its lifecycle and its git reading
mw-repomap show jgwill/medicine-wheel . --local          # one repository: what it is, and what it provides
```

Do the same for your own repositories, so that other members of your community know what you offer. The two skills the package ships hold the method:

```bash
mw-repomap skill show capability-mapping                 # a repository writes its own .miadi/capabilities.jsonl
mw-repomap skill show capability-hub                     # the repository named after you becomes your hub

mw-repomap capabilities scan <clone> --write             # in each repository, then commit and push the file
mw-repomap init <you> --owner <you>                      # once, in a clone of <you>/<you>
mw-repomap capabilities index <you> <clone>... --write   # copy what your repositories provide into your hub
mw-repomap validate <you> --local                        # 0 errors, then commit and push
```

A hub indexes only the repositories it lists, and this one lists public repositories only (jgwill/jgwill#3).

# Soon, 🧠 Mia might have something to tell you....


This package is designed to eventually include:
- `coaiapy`
- `storytelling`
