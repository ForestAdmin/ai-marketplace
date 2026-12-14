---
name: semantic-layer
description: >
  Describe a Forest project from its back-end code: write the semantic-layer descriptions
  of collections, fields, actions and workflows, so AI agents pick the right ones. Use when
  the user asks to describe their Forest project, fill or improve the semantic layer,
  document collections, fields, actions or workflows for Forest, or describe only the
  priority elements the Semantic Layer page flags. Drives the
  `forest semantic-layer:pull|status|push` commands of the Forest CLI.
---

# Forest semantic layer: describe a project from its code

Forest keeps a description for each collection, field, action and workflow. AI agents read
them, through the Forest MCP server, to choose what to query and which action to run. You
read the back-end code, write the descriptions that are missing, and show the user the diff.
The user pushes once they agree.

Forest is the only source of truth. The local files are a working copy of it.

## The loop

1. **Signed in.** Run `forest user`. If it shows no session, run `forest login` in the
   background or with a long timeout: it prints a link and a confirmation code, tries to open
   the browser, then waits until the user approves. Give the user the link and the code, since
   the browser may not open. A failed login still exits 0, so run `forest user` again
   afterwards to confirm the session. Never ask for a password, an email or a token, and never
   pass `--email`, `--password` or `--token` yourself. If `forest` is missing, or
   `forest semantic-layer:pull --help` fails, ask the user to run `npm install -g forest-cli`
   (version 5.34.0 or later).

   `forest user` only checks that a session is stored, not that it is still valid. When a
   `semantic-layer` command exits with code 10 ("Please use 'forest login' to sign in"), the
   session expired: sign in again as above, then run the command again.
2. **Pull what is left.** `forest semantic-layer:pull --todo -p <projectId>`. Your shell has
   no terminal, so the CLI cannot ask for the project: find its id with
   `forest projects --format json`, and ask the user when several could match. Add
   `--collection <name>` (repeatable) when the user asked for some collections only. The files land in
   `./forest-semantic-layer/`, one `<collection>.json` per collection. If the pull refuses
   because of local changes not pushed yet, stop and ask the user: never add `--yes` on
   your own.
3. **Choose what to describe.** Run `forest semantic-layer:status --json`. It covers the
   whole project, so keep only the `priority` and `leftToDo` entries whose collection you
   pulled. `priority` holds the elements the Semantic Layer page marks as priority, in the
   page's order: most used first, each followed by the priority elements that look like it.
   Each is `{ collection, type, name, id }`, and only elements still empty are listed. When the
   user asks for the priority elements, describe those, in that order, and leave the others
   empty; if none is left, say so and describe what `leftToDo` lists. Otherwise, describe what
   `leftToDo` lists. When `priority` is `null`, Forest has no priority list yet, because usage
   is not ready or the user cannot write descriptions. Say so, and before writing anything,
   ask the user whether they can write descriptions in production, since step 8's push is
   refused otherwise. Stop if they cannot, and say an Editor must push. Otherwise, describe
   what `leftToDo` lists. When the output has no `priority` key, the CLI is older than 5.34.0: ask the user to
   run `npm install -g forest-cli`, and until then describe what `leftToDo` lists.
4. **Read the code.** For each element step 3 chose, find where the back end
   defines it: the model or table, the Forest agent customizations (`addAction`,
   `addField`, smart actions, hooks), the services the action calls. Read enough to know
   what it means for the business, not only its type.
5. **Write the descriptions** in the files, following the format below.
6. **Check.** `forest semantic-layer:status`. Fix every problem it reports, then run it
   again until there are none. An element left empty on purpose, listed under "Left to do",
   is not a problem: leave it empty.
7. **Show the diff.** `forest semantic-layer:push --dry-run`. Show the user its output, as
   it is. List the elements you left empty and why: the user asked for the priority elements
   only, or the code says nothing (rule 3 below). When descriptions changed
   in Forest since the pull, the dry run lists them under "Changed in Forest since your pull"
   and exits 1. That is expected, not a problem to fix: show that section to the user, who
   decides at push time.
8. **The user pushes.** When the user agrees, ask them to run `forest semantic-layer:push`
   in their own terminal, from the same folder. The CLI shows the diff again and asks them
   to confirm, then asks once, for all of them together, whether to overwrite the
   descriptions changed in Forest since the pull. Never run `push` yourself and never pass
   `--yes`: the push is saved as the signed-in user, so that user confirms it.
9. **After the push**, run `forest semantic-layer:status`. If the user declined to overwrite,
   the skipped elements stay under "Local changes", and the next `pull` refuses without
   `--yes`. Tell the user which elements were skipped, and let them decide whether to pull
   again with `--yes` themselves, which drops your text for those elements.

Never run `forest semantic-layer:patch`: it writes one description without a diff or a
confirmation.

The CLI writes to the production environment of the project. If the user names another
environment, tell them the CLI only writes to production, and ask before going on.

## File format

```json
{
  "collection": "transactions",
  "description": "",
  "fields": {
    "amount": "Amount in cents, in the account currency. Always positive.",
    "hold_reason": ""
  },
  "actions": {
    "Release transfer": ""
  },
  "workflows": {
    "3f2a…": { "name": "Refund review", "description": "" }
  }
}
```

- An empty string is an element left to describe. Change only the strings you describe.
- Never rename, add or remove a key: elements are matched by name, and workflows by
  their id.
- Never empty a description that has text: the CLI refuses it. A description is cleared
  in Forest, not from here.
- At most 2,000 characters per description.

## How to write a description

**Collections and actions: 50 to 120 words**, in this order:

1. What it is: the real-world thing or operation, in one sentence.
2. The words people use for it, when they differ from its name.
3. Two or three questions or requests it answers.
4. What not to confuse it with, naming the look-alike collection or action.
5. For a collection only: its 3 to 5 key fields.

**Fields and workflows: one or two sentences.** Say what the value means, its unit or
format, and what its values stand for when the code says so.

Good, for a `customers` collection:

> Paying end-customers of the product: the company that holds a subscription and a billing
> relationship. Also called subscribers, account holders. Answers "list active customers",
> "cancel John's subscription", "find a customer by billing email". Not to be confused with
> `members` (the people inside a customer, one customer has many) or `users` (staff who
> operate the back office). Key fields: email, plan, subscription_status, billing_email,
> trial_ends_at.

Bad, for the same collection:

> Customer information including name, email, plan, and billing details. Used to manage
> customer accounts.

It is true, but any customer-like collection could carry it: an agent gains nothing to
tell `customers` from `members`.

## Rules

1. **No conditions.** Never write a rule such as "above €1,000, a supervisor approves" or
   "only managers can run it", even when the code holds it. Workflows and roles carry
   those, and they change without the description following.
2. **Never invent.** Write only what the code, or the user, says. Do not guess a meaning
   from a name.
3. **When the code says nothing**, leave the element empty, and name it to the user at
   the diff step with what you would need to describe it.
4. **Keep existing descriptions.** Change one only when the code says more or says
   otherwise, and tell the user why, element by element.
5. **Describe, do not document the code.** No file paths, function names or implementation
   details: an agent reading the description does not see the code.
